---
updated: 2026-09-21 20:40
title: PI - 轻量 Agent 架构与核心机制
---

# PI：轻量 Agent 架构与核心机制

PI 是一个分层的 Agent 开发栈：底层统一不同 LLM Provider，中间层实现 Agent Loop 与终端 UI，上层提供可直接使用的 Coding Agent。它的核心设计可以概括为：

> **用事件驱动 Agent Loop，以 Turn 快照隔离在途请求，以 append-only Session 保存状态，并通过确定性的 Hooks 与 Save Point 支撑扩展、恢复和运行时变更。**

## 1. 整体架构

PI 按依赖方向分为四层，上层只依赖下层：

### Layer 4：`@earendil-works/pi-coding-agent`

面向用户的 CLI 与应用层。

- **运行模式**：Interactive（TUI 对话）、Print（`-p` 单次执行）、RPC（进程间通信）、SDK（嵌入式调用）
- **核心服务**：session manager、event bus、settings、model registry、compaction、extensions、skills
- **内置工具**：`read`、`write`、`edit`、`bash`、`grep`、`find`、`ls`
- **扩展能力**：YAML/JavaScript 自定义工具、MCP/HTTP 外部工具
- **会话能力**：上下文压缩、HTML 导出、诊断、输出保护

### Layer 3：`@earendil-works/pi-tui`

终端 UI 库，负责差量 ANSI 渲染、编辑器、聊天组件、代码块、加载状态、自动补全与主题系统。

### Layer 2：`@earendil-works/pi-agent-core`

有状态 Agent 运行时。

- ReAct 风格的 Agent Loop：observe → think → act → repeat
- 消息历史、工具注册与分发、流式工具调用
- 基于 `AsyncIterable` 的事件流和 context transforms
- Agent Harness、子 Agent、进程隔离与 RPC 桥接

### Layer 1：`@earendil-works/pi-ai`

无内部依赖的统一 LLM API。

- **统一 API**：SSE 流处理、公共类型、脚本生成的模型注册表
- **Providers**：OpenAI、Anthropic、Google Gemini/Vertex、Azure、Amazon Bedrock、Mistral、Cloudflare、GitHub Copilot，以及测试用 Faux Provider

整体数据流：

```text
User prompt
  → coding-agent（session / tools / extensions）
  → agent-core（Agent Loop / Harness）
  → pi-ai（统一 Provider）
  → LLM API
  → streaming event loop
```

![PI 从输入到输出的完整流程](PI-输入到输出的全流程.svg)

## 2. Agent Loop 与生命周期

### 2.1 Trace、Turn 与 Message

- **Trace**：一次 Agent 的完整运行，从 `agent_start` 到 `agent_end`
- **Turn**：一次模型调用，以及这次调用触发的全部工具执行
- **Message**：用户消息、Assistant 消息或工具结果；流式 Assistant 消息会产生多次 update

![PI Trace 与 Turn 的嵌套关系](PI-trace-turn-nesting.svg)

`Turn` 是控制循环最重要的边界。没有工具调用时，一次 Trace 通常只有一个 Turn；存在工具调用时，工具结果会进入上下文，再触发下一个 Turn。

```text
prompt("Hello")
├─ agent_start
├─ turn_start
├─ message_start/end  { userMessage }
├─ message_start      { assistantMessage }
├─ message_update...
├─ message_end        { assistantMessage }
├─ turn_end           { toolResults: [] }
└─ agent_end
```

```text
prompt("Read config.json")
├─ agent_start
├─ turn_start
├─ message_start/end  { userMessage }
├─ message_start/update/end { assistantMessage with toolCall }
├─ tool_execution_start/update/end
├─ message_start/end  { toolResultMessage }
├─ turn_end           { toolResults: [toolResult] }
│
├─ turn_start
├─ message_start/update/end { assistantMessage }
├─ turn_end
└─ agent_end
```

工具执行策略可配置为串行或并行，但事件顺序仍需保证消息、工具调用和工具结果之间的因果关系。

### 2.2 `AgentEvent`

PI 用统一事件类型描述 Agent、Turn、Message 和 Tool 四层生命周期：

```ts
export type AgentEvent =
  | { type: "agent_start" }
  | { type: "agent_end"; messages: AgentMessage[] }
  | { type: "turn_start" }
  | { type: "turn_end"; message: AgentMessage; toolResults: ToolResultMessage[] }
  | { type: "message_start"; message: AgentMessage }
  | {
      type: "message_update";
      message: AgentMessage;
      assistantMessageEvent: AssistantMessageEvent;
    }
  | { type: "message_end"; message: AgentMessage }
  | { type: "tool_execution_start"; toolCallId: string; toolName: string; args: any }
  | {
      type: "tool_execution_update";
      toolCallId: string;
      toolName: string;
      args: any;
      partialResult: any;
    }
  | {
      type: "tool_execution_end";
      toolCallId: string;
      toolName: string;
      result: any;
      isError: boolean;
    };
```

![PI 生命周期事件](PI-十种事件定义.svg)

`message_end` 不是一次 prompt 的可靠结束信号：一次 ReAct 运行可能产生多条 Assistant 消息。需要做最终写库、统计或 SSE 收尾时，应使用整个 Agent 已结算的事件，而不是把单条消息结束误当作运行结束。

### 2.3 `agentLoop()` 与 `Agent`

| 层级 | 事件语义 | 适用场景 |
| --- | --- | --- |
| 底层 `agentLoop()` | 事件偏观察性，不等待异步监听器全部结算再进入下一阶段 | 需要完全控制执行循环 |
| `Agent` 类 | `message_end` 是 barrier；工具预检能读取已经写入状态的 Assistant 消息 | 需要稳定的状态与执行顺序 |

`shouldStopAfterTurn` 位于 `turn_end` 之后、读取 steering/follow-up 队列之前、下一次模型调用之前。它返回 `true` 时会正常结束 Agent，但不会中止已经发生的 Provider 流、取消已运行工具或改写 stop reason。这提供了一个适合预算检查和上下文压缩的“优雅刹车点”。

## 3. AgentHarness：Agent Loop 之上的编排层

`AgentHarness` 独占五类职责：**会话持久化、运行时配置、资源解析、操作锁（phase）以及面向扩展的安全变更语义**。它让事件回调能够调用公共 API，同时不破坏在途请求、不打乱持久化顺序、不丢失挂起写入，也不造成重入死锁。

### 3.1 四类状态

| 状态 | 含义 | 读写语义 |
| --- | --- | --- |
| Harness config | 最新的 model、thinking、tools、resources、system prompt 等配置 | getter 返回最新配置；setter 立即更新，但只影响下一轮 |
| Turn snapshot | `createTurnState()` 为单轮 LLM 调用冻结的状态 | 整个 Turn 共用同一快照，数组使用浅拷贝 |
| Session | 已持久化的 append-only 条目 | 读取结果不包含尚未落盘的挂起写入 |
| Pending writes | busy 期间请求写入的会话变更 | 在 Save Point、结算或失败清理时按序刷盘，不能丢弃 |

### 3.2 Phase 锁与 Save Point

Phase 包括：

```text
idle | turn | compaction | branch_summary | retry
```

- `prompt`、`skill`、`promptFromTemplate`、`compact`、`navigateTree` 等结构性操作要求处于 `idle`，否则返回 `busy`
- `steer`、`followUp`、`nextTurn`、`abort` 和运行时 setter 可以在 Turn 内调用

一轮 Assistant 响应和工具结果完成后进入 Save Point：

1. 刷新 pending writes
2. 如果循环继续，为下一轮创建新快照
3. 将新的 context、model 和 thinking 配置应用到下一轮

因此，Turn 中途的配置变更可以影响下一轮，却不会改变正在执行的 Provider 请求。`AssistantMessageStream` 将 Provider 传输与下游消费解耦，使 Save Point 可以被确定性地 `await`。

### 3.3 错误与中止

- 底层能力使用 `Result<T, E>` 表达失败
- Session 与 AgentHarness 等高层编排 API 直接抛错，并统一归一化为 `AgentHarnessError`
- 已提交变更之后发生的 Hook 错误不会回滚，调用方收到 `code: "hook"`
- `abort` 会中止底层运行并清空 steer/follow-up 队列，但保留 nextTurn 消息和 pending writes

## 4. Hooks、工具与扩展

### 4.1 Hooks 的类型与归约

事件自身携带结果类型，不再维护独立的“事件到结果”映射：

```ts
interface HookEvent<TType, TResult = void> {
  type: TType;
  readonly [HookResult]?: TResult;
}
```

三类 API 分工明确：

- `observe()`：观察所有事件，返回值被忽略
- `on(type, handler)`：参与指定事件的控制语义，可以返回结果
- `emit(event)`：Harness 的唯一派发入口

不同事件采用不同 reducer：

| 事件 | 归约语义 |
| --- | --- |
| context / provider_request / payload | 顺序 transform，后一个处理器读取前一个的输出 |
| before_agent_start | 收集注入消息，并链式拼接 system prompt |
| tool_call | 顺序执行，遇到 `block` 立即停止 |
| tool_result | 顺序累计 patch，后一个处理器读取前面的修改 |
| session_before_* | 顺序执行，遇到 `cancel` 立即停止 |

控制型 Hooks 与观察型事件必须分开：前者可以影响执行，后者只能采集数据。工具、命令和快捷键属于注册表，不属于 Hooks。

### 4.2 工具调用

LLM 生成的 Tool Call 不能直接执行，因为参数可能缺失、类型不匹配或包含危险操作。标准流程是：

1. 参数预处理：补默认值、规范格式
2. Schema 校验：检查类型、必填项和取值范围
3. `beforeToolCall`：权限判断、参数修改或阻止执行
4. `tool.execute()`：执行工具
5. `afterToolCall`：脱敏、审计或修改结果

![PI Tool Call 执行与拦截流程](PI-ToolCallDesign.svg)

工具结果还可以携带 `terminate` 提示，表示本批工具执行后无需继续请求模型。只有满足整批终止条件时，Agent 才跳过多余的收尾调用。

### 4.3 扩展机制

PI 的扩展不是继承 `Agent` 或改写主循环，而是通过**两阶段绑定 + 事件中间件**挂载到 `AgentSession` 周围：

1. `ResourceLoader` 从全局、项目、CLI 和 SDK inline 来源发现扩展；项目扩展先经过 trust gate
2. 扩展 factory 接收 `ExtensionAPI`，声明 Hooks、Tools、Commands 等注册项
3. Core 准备好 Session、Model、Tool 和 UI 后绑定运行时，并刷新 Provider 注册队列
4. `ExtensionRunner` 按加载顺序执行 handler，使扩展可以变换上下文、阻断工具或改写结果
5. 扩展通过 `appendEntry()` 把自定义状态写入 Session
6. reload 时先触发 shutdown，再使旧 runtime 失效并重建，避免旧引用操作新 Session

![PI 扩展的声明、绑定与运行时拦截](PI-ExtensionMechanism.svg)

Extension 与 PI 运行在同一进程并拥有完整系统权限，它是插件机制，不是安全沙箱，因此只能加载可信代码。

## 5. 可观测性

PI Core 只发稳定、结构化的生命周期事件，外部 Adapter 再将其转换为 OpenTelemetry Span、Sentry Event 或日志，避免核心层绑定具体平台或 Node API。

- Trace 表示一棵因果树，Span 表示一次计时操作
- `traceOperation(name, payload, fn)` 自动创建 Span、关联父子关系并发出 start/end/error
- `AsyncLocalStorage` 属于运行时 Adapter，不进入核心抽象，以兼容 Bun、浏览器和 Worker
- Provider、Model、Token、Cost、Status 可以默认采集
- Prompt、Completion、Tool Args、文件内容、密钥和 Headers 默认不采集
- 可观测订阅者必须是被动的，其错误不能影响 PI 执行

典型事件名包括 `pi.agent.prompt`、`pi.agent.turn`、`pi.ai.provider.request` 和 `pi.session.append_entry`。

## 6. Session、Compaction 与崩溃恢复

### 6.1 Append-only Session Tree

Session 是全部可持久化状态的单一事实来源，而不只是 Transcript。每条记录带有父节点关系；切换分支只需移动 leaf，再从新 leaf 追加节点，不删除旧历史。

![PI append-only Session Tree](PI-SessionTree.svg)

这种“认父不认子”的结构可以同时支持回退、分支、重试、审计与重放。

### 6.2 上下文压缩

- **触发方式**：Token threshold 自动触发、context overflow 恢复、`/compact` 手动触发
- **切分策略**：优先从完整 Turn 边界切分，避免拆散 Tool Call 与对应 Tool Result
- **保留策略**：保留近期消息，把更早的历史压缩为结构化摘要
- **重复压缩**：新摘要携带 previous summary，并累计重要文件与状态信息
- **持久化**：追加 `CompactionEntry`，不删除原始 Session 节点
- **数据性质**：发送给模型的上下文有损，本地 append-only 历史无损
- **扩展入口**：压缩前可取消或提供自定义摘要，完成与失败分别发出对应事件

### 6.3 半持久化与恢复

PI 不追求序列化整个运行时。Tool 实现、Provider、Extension 和系统提示回调都由宿主注入，无法可靠持久化；Harness 只保存工具名称等可序列化配置。

恢复遵守两条原则：

1. 每个已经接受的变更，必须在公共 API resolve 前落盘
2. 从最后一个持久边界恢复，不尝试续接已经中断的 Provider 流

| 中断点 | 恢复策略 |
| --- | --- |
| 未完成 Turn | 标记 interrupted，保留队列与 pending writes，回到 idle |
| 未完成 Provider 请求 | 标记 interrupted，不自动重试 |
| 未完成 Tool Call | 追加错误结果；仅在工具声明幂等或 retry-safe 时重试 |
| 未完成 Compaction / 树导航 | 没有最终条目时重新执行 |

宿主恢复会话时，需要重新提供 Model Registry、Tool Registry、Extension 集及顺序、Resource Loader、System Prompt、Auth 和应用 Hooks。

## 7. 设计主线

PI 的关键不是某一个 API，而是三项约束共同形成的确定性：

```text
快照隔离
  + append-only 日志
  + 确定性事件顺序
  = 可扩展、可恢复、可重放的 Agent Harness
```

- 在途请求由 Turn Snapshot 保护
- 运行时变更在 Save Point 后生效
- Hooks 可以改变控制流，Observability 只能旁观
- Session 通过追加和归约恢复状态
- 非幂等外部副作用不做盲目自动重试

## 8. 对 dawn-ai 的借鉴

PI 与 Java/Spring AI 技术栈不同，但它的上下文工程、循环控制和容错设计可以映射到 dawn-ai。

| 优先级 | 借鉴点 | 解决的问题 | 改造量 |
| --- | --- | --- | --- |
| P0 | 上下文压缩 | 长对话触及 Token 上限 | 小 |
| P0 | Provider fallback | 单 Provider 限流或故障 | 中 |
| P1 | Turn 预算 Hook | 子 Agent 的 Token 与耗时失控 | 中 |
| P1 | Tool `terminate` | 终态工具后仍发生无效模型调用 | 小 |
| P2 | Session Tree | 会话无法分支、回放与审计 | 大 |
| P2 | AgentMessage / LLM Message 分层 | UI、Trace 与模型上下文耦合 | 中 |
| P3 | 类型化 Hooks | AOP 与 EventListener 难以有序修改执行 | 中 |

### P0：上下文压缩

在 `AgentOrchestrator.buildHistory()` 与 `chatClient.prompt()` 之间加入 `ContextTransformer`。超过阈值时复用已有 `MemorySummarizer` 对旧消息生成摘要，再将“摘要 + 近期完整 Turn”发送给模型。

### P0：Provider fallback

在多个 Spring AI `ChatModel` Bean 之上增加 `ChatClientRouter`，维护 Provider 注册表和降级链。单 Provider 完成有限次数退避后，再切换到下一个 Provider；Chat Model 与 Embedding Model 独立路由。

### P1：Turn 预算与终止

在 ReAct 每轮结束后调用 `TurnPolicy`，依据累计 Token、耗时和调度次数决定继续、停止或降级模型。对明确代表任务完成的工具结果增加 `terminate`，避免额外的 LLM 收尾调用。

### P2：状态模型

- 将 Redis 中的线性消息 List 改为带 `id` 与 `parentId` 的 append-only Entry Log，以 leaf 表示当前分支
- 使用宽松的内部 `AgentMessage` 保存 Trace、子 Agent 进度和技能注入，只在 Provider 边界转换为 LLM Message

### P3：类型化 Hooks

在观察型的 AOP/EventListener 之外增加有序控制 Hook：工具执行前允许 block 或修改参数，执行后允许累积 patch、脱敏和审计标记。所有 Hook 必须明确错误策略和执行顺序。

