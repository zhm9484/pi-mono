# pi-mono Agent 框架设计分析

## 1. 整体架构：三层分离

```
┌─────────────────────────────────────────────────────┐
│  coding-agent (应用层)                                │
│  Interactive TUI / RPC / Print 模式                   │
│  Extension System / Resource Loader / Session Mgmt    │
├─────────────────────────────────────────────────────┤
│  agent-core (运行时层)                                │
│  Agent 类 / Agent Loop / 事件流 / 工具执行             │
├─────────────────────────────────────────────────────┤
│  pi-ai (LLM 抽象层)                                  │
│  统一 stream/complete API / Provider Registry          │
│  20+ Provider / OAuth / Token 计费                    │
└─────────────────────────────────────────────────────┘
```

整个框架按 **LLM 抽象 → Agent 运行时 → 应用层** 三层组织，每一层职责清晰、依赖单向向下。

---

## 2. Agent 核心循环 (`packages/agent`)

### 2.1 双层循环设计

`agent-loop.ts` 实现了一个精巧的双层循环：

```
外层循环: 处理 follow-up 消息（agent 本应停止时，检查是否有后续任务）
  └─ 内层循环: 处理 tool calls + steering 消息
       ├─ 调用 LLM → 获得 assistant response
       ├─ 执行 tool calls（串行，每个之后检查 steering）
       ├─ 若有 steering → 跳过剩余 tool calls，注入新消息
       └─ 若无更多 tool calls 且无 steering → 退出内层循环
```

**Steering 机制** 是最核心的设计亮点之一：

- `steer()` 可在 agent 运行期间注入消息，打断当前工具执行流
- 被打断的 tool calls 会被标记为 "Skipped due to queued user message"
- 支持 `"all"` 和 `"one-at-a-time"` 两种出队策略

**Follow-up 机制** 与 steering 互补：

- `followUp()` 在 agent 完成所有工作后才投递
- 用于"等 agent 忙完再追问"的场景

这两种队列的分离设计使得用户既可以紧急打断（steer），也可以排队等候（followUp），覆盖了交互式 agent 的两种核心需求。

### 2.2 上下文转换管道

LLM 调用前有一条可插拔的消息转换管道：

```
AgentMessage[]
  → transformContext()    // 剪枝、注入外部上下文（AgentMessage 层面）
  → convertToLlm()       // 过滤自定义消息，转为 LLM Message[]
  → LLM Context
```

`convertToLlm` 是关键边界——它允许会话中混入任意自定义消息类型，同时保证只有 LLM 能理解的 `user/assistant/toolResult` 被发送到模型。这个设计通过 TypeScript **declaration merging** 实现扩展：

```typescript
declare module "@mariozechner/agent" {
   interface CustomAgentMessages {
      artifact: ArtifactMessage;
      notification: NotificationMessage;
   }
}
```

### 2.3 事件流设计

Agent loop 输出一个 `EventStream<AgentEvent>`，这是一个自定义的异步可迭代对象，UI 通过 `for await...of` 消费。事件粒度细致：

| 事件 | 用途 |
|------|------|
| `message_start/update/end` | 流式渲染 assistant 回复 |
| `tool_execution_start/update/end` | 工具执行进度 |
| `turn_start/end` | 一轮对话边界 |
| `agent_start/end` | 完整 agent 生命周期 |

`tool_execution_update` 配合 `onUpdate` 回调实现了**工具执行过程中的流式输出**——例如 bash 命令的实时输出。

---

## 3. 工具系统 (`packages/coding-agent/src/core/tools`)

### 3.1 工厂函数 + 操作接口模式

每个内置工具都遵循同一模式：

```typescript
// 对外暴露工厂函数
export function createBashTool(cwd: string, options?: BashToolOptions): AgentTool

// 可插拔操作接口
export interface BashOperations {
   exec: (command, cwd, options) => Promise<{ exitCode: number | null }>
}
```

`BashOperations`、`ReadOperations`、`EditOperations` 等接口将 **IO 操作抽象化**，允许将工具的执行委托给远程系统（SSH、沙箱、容器），而工具本身的参数解析、输出格式化逻辑不变。`packages/mom`（Slack 机器人）正是利用了这一设计。

### 3.2 Bash 工具的流式输出

`bash.ts` 中的实现细节值得注意：

- 使用**滚动缓冲区**（rolling buffer）保留最近输出
- 超出阈值后自动写入临时文件
- 通过 `onUpdate` 回调实时推送截断后的输出
- `truncateTail` 策略：保留最后 N 行或 30KB，提供完整输出路径

### 3.3 工具组合

```typescript
codingTools  = [read, bash, edit, write]       // 完整编码能力
readOnlyTools = [read, grep, find, ls]          // 只读探索
allTools     = { read, bash, edit, write, grep, find, ls }
```

工具集通过简单数组组合，通过 `createCodingTools(cwd)` 工厂绑定工作目录。

---

## 4. 热加载与扩展系统

### 4.1 扩展加载器 (`extensions/loader.ts`)

使用 `jiti`（一个 TypeScript 运行时转译器的 fork 版本）实现**无需预编译的 TypeScript 扩展加载**。

关键设计：**双模式运行**

```typescript
isBunBinary
  ? { virtualModules: VIRTUAL_MODULES, tryNative: false }  // 编译二进制：虚拟模块
  : { alias: getAliases() }                                 // Node.js 开发：路径别名
```

- **Bun 编译二进制模式**：将 `@sinclair/typebox`、`@mariozechner/pi-ai` 等依赖作为 `virtualModules` 注入，使扩展可以 import 这些包，即使它们不在文件系统上
- **Node.js 开发模式**：使用 `alias` 映射包名到 `node_modules` 路径

扩展发现路径：
```
~/.pi/agent/extensions/*.ts           // 全局扩展
.pi/extensions/*.ts                    // 项目扩展
.pi/extensions/*/index.ts             // 目录扩展
.pi/extensions/*/package.json → pi.extensions  // 包扩展
```

### 4.2 资源加载器 (`resource-loader.ts`)

`DefaultResourceLoader` 统一管理四类资源：扩展、技能（Skills）、提示模板（Prompts）、主题（Themes）。

```typescript
interface ResourceLoader {
   getExtensions(): LoadExtensionsResult;
   getSkills(): { skills: Skill[]; diagnostics: ResourceDiagnostic[] };
   getPrompts(): { prompts: PromptTemplate[]; diagnostics: ResourceDiagnostic[] };
   getThemes(): { themes: Theme[]; diagnostics: ResourceDiagnostic[] };
   extendResources(paths: ResourceExtensionPaths): void;
   reload(): Promise<void>;   // ← 热加载入口
}
```

`/reload` 斜杠命令直接调用 `reload()`，整个链条：

1. `PackageManager.resolve()` 重新扫描所有资源路径
2. `loadExtensions()` 重新加载所有扩展模块
3. 重新加载 skills、prompts、themes
4. 重新加载 `AGENTS.md`/`CLAUDE.md` 上下文文件
5. 触发 `resources_discover` 事件，让扩展提供额外资源路径

每类资源都有 **override 钩子**（如 `extensionsOverride`、`skillsOverride`），允许上层完全替换加载结果。

### 4.3 扩展 API 的分层设计

扩展的 API 分两阶段初始化：

**阶段一（加载时）**：ExtensionAPI 中的注册方法立即可用

```typescript
pi.on("tool_call", handler)      // 注册事件处理器
pi.registerTool(definition)       // 注册工具
pi.registerCommand("name", opts)  // 注册斜杠命令
pi.registerShortcut("ctrl+k", {}) // 注册快捷键
pi.registerProvider("name", cfg)  // 注册 LLM 提供商
```

**阶段二（运行时绑定）**：`runner.bindCore()` 将真实实现注入 shared runtime

```typescript
pi.sendMessage(msg)              // 发送自定义消息
pi.sendUserMessage(content)      // 模拟用户输入
pi.setModel(model)               // 切换模型
pi.setActiveTools(toolNames)     // 动态切换工具集
```

加载阶段调用 action 方法会抛出 `"Extension runtime not initialized"` 错误。这个设计避免了扩展在初始化期间产生副作用。

---

## 5. 工具拦截中间件 (`extensions/wrapper.ts`)

```typescript
function wrapToolWithExtensions(tool, runner): AgentTool {
   return {
      ...tool,
      execute: async (id, params, signal, onUpdate) => {
         // 1. 发出 tool_call 事件 → 扩展可 block
         const callResult = await runner.emitToolCall({...});
         if (callResult?.block) throw new Error(reason);

         // 2. 执行原工具
         const result = await tool.execute(...);

         // 3. 发出 tool_result 事件 → 扩展可修改结果
         const modified = await runner.emitToolResult({...});
         return modified ?? result;
      }
   };
}
```

这实现了一个**前置拦截 + 后置修改**的中间件模式：

- **前置**：`tool_call` 事件可返回 `{ block: true, reason }` 阻止执行（用于权限控制、审批流）
- **后置**：`tool_result` 事件可修改 `content`、`details`、`isError`（用于后处理、日志注入）

每个内置工具的 `tool_call` 事件都是**强类型**的——`BashToolCallEvent` 知道 `input.command` 是 string，`EditToolCallEvent` 知道 `input` 的具体结构。这通过 TypeScript 的 discriminated union + type guard 函数实现：

```typescript
if (isToolCallEventType("bash", event)) {
   event.input.command;  // string，自动窄化
}
```

---

## 6. Provider 注册体系 (`packages/ai`)

### 6.1 双层注册

```
API Provider Registry (api-registry.ts)
  └─ 按 api 类型注册：anthropic-messages, openai-responses, ...
  └─ 每个 provider 实现 stream() + streamSimple()

Model Registry (coding-agent)
  └─ 按 provider 注册模型
  └─ 运行时可通过扩展添加新 provider
```

`streamSimple` 是对 `stream` 的封装，自动处理 reasoning level 到 provider 特定参数的映射。

### 6.2 扩展注册 Provider

```typescript
pi.registerProvider("my-proxy", {
   baseUrl: "https://proxy.example.com",
   api: "anthropic-messages",        // 复用已有 API 实现
   models: [{ id: "...", name: "...", ... }],
   oauth: { login, refreshToken, getApiKey }  // 可选 OAuth
});
```

注册在扩展加载阶段进入 `pendingProviderRegistrations` 队列，在 `runner.bindCore()` 时批量处理。

---

## 7. 其它设计亮点

### 7.1 Session 树形管理

Session 不是线性历史，而是一棵树：

- `fork(entryId)` 从任意历史节点分叉
- `navigateTree(targetId)` 在树中导航
- `session_before_tree` 事件可自定义分支摘要生成
- **Branch Summarization**：切换分支时自动用 LLM 总结被离开的分支

### 7.2 Context Compaction

解决无限对话中上下文窗口溢出问题：

- 检测上下文占用百分比
- 自动触发 LLM 总结，将历史压缩为摘要
- `session_before_compact` 事件允许扩展自定义压缩逻辑或取消
- 压缩结果作为 `CompactionEntry` 持久化

### 7.3 动态 API Key 解析

```typescript
getApiKey?: (provider: string) => Promise<string | undefined>
```

每次 LLM 调用前动态解析 API key，专为 OAuth token 过期场景设计（如 GitHub Copilot 的短时 token 在长时间工具执行后可能过期）。

### 7.4 EventBus 跨扩展通信

```typescript
const bus: EventBus = {
   emit(channel: string, data: unknown): void;
   on(channel: string, handler: (data: unknown) => void): () => void;
}
```

提供一个简单的发布/订阅总线，让不同扩展之间可以通信，不需要知道对方的存在。handler 自动 try/catch 包裹，一个扩展的异常不会影响其他扩展。

### 7.5 多模式架构

`AgentSession` 作为核心抽象，被三种模式共享：

| 模式 | 用途 |
|------|------|
| Interactive | 终端 TUI，完整交互 |
| Print | JSON 输出，适合管道和脚本 |
| RPC | 进程间通信，嵌入到其他应用 |

`ExtensionUIContext` 为每种模式提供不同实现，Interactive 模式有完整的对话框/组件，其他模式使用 `noOpUIContext` 静默降级。

### 7.6 TypeBox 作为 Schema 标准

所有工具参数使用 `@sinclair/typebox` 定义：

```typescript
const bashSchema = Type.Object({
   command: Type.String({ description: "..." }),
   timeout: Type.Optional(Type.Number({ description: "..." })),
});
```

TypeBox 同时生成 TypeScript 类型和 JSON Schema，实现：
- 编译期类型安全（`Static<typeof bashSchema>` 推导类型）
- 运行时参数验证（`validateToolArguments` 用 AJV 校验）
- LLM 工具描述（JSON Schema 直接发给模型）

---

## 8. 总结

这是一个设计精良的 agent 框架，核心亮点：

1. **Steering/Follow-up 双队列**：真正解决了"用户打断"和"用户追问"两个交互痛点
2. **工具操作接口抽象**：`BashOperations` 等接口使同一套工具可运行在本地、远程、沙箱中
3. **jiti + virtualModules 热加载**：不需要编译步骤即可加载 TypeScript 扩展，且兼容编译二进制
4. **中间件式工具拦截**：tool_call 前置 + tool_result 后置，完整的扩展拦截能力
5. **TypeScript declaration merging 扩展消息类型**：既保持类型安全又允许无限扩展
6. **Session 树 + 分支摘要**：会话不是线性的，可以分叉、导航、自动摘要
7. **三层架构**：ai → agent-core → coding-agent，每层可独立使用和扩展
