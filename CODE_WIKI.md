# Pi Agent Harness - Code Wiki

> 项目仓库: [pi-mono](https://github.com/earendil-works/pi-mono)
> 版本: 0.79.0 | 许可证: MIT | Node.js: >=22.19.0

---

## 目录

1. [项目概述](#1-项目概述)
2. [整体架构](#2-整体架构)
3. [包依赖关系](#3-包依赖关系)
4. [packages/ai - 统一 LLM API](#4-packagesai---统一-llm-api)
5. [packages/agent - Agent 运行时核心](#5-packagesagent---agent-运行时核心)
6. [packages/coding-agent - 编码代理 CLI](#6-packagescoding-agent---编码代理-cli)
7. [packages/tui - 终端 UI 库](#7-packagestui---终端-ui-库)
8. [项目运行方式](#8-项目运行方式)
9. [构建与发布](#9-构建与发布)
10. [测试体系](#10-测试体系)
11. [供应链安全](#11-供应链安全)

---

## 1. 项目概述

Pi Agent Harness 是一个自扩展的 AI 编码代理系统，采用 TypeScript 编写，以 monorepo 形式组织。项目核心目标是为 AI Agent 提供完整的运行时基础设施，包括多 LLM 提供商的统一 API、Agent 状态管理与工具调用、交互式终端 UI 以及可扩展的插件系统。

**核心能力:**
- 统一的多提供商 LLM API（OpenAI、Anthropic、Google、Mistral、Bedrock 等）
- Agent 运行时，支持工具调用、状态管理、消息队列和会话持久化
- 交互式编码代理 CLI，内置 Bash/Read/Write/Edit/Find/Grep 工具
- 可扩展的插件（Extension）和技能（Skill）系统
- 会话压缩（Compaction）与分支摘要（Branch Summarization）
- 终端 UI 差异渲染引擎

---

## 2. 整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                   pi-coding-agent (CLI)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │Interactive│  │  Print   │  │   RPC    │  │   SDK      │  │
│  │   Mode   │  │   Mode   │  │   Mode   │  │ (Program.) │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬──────┘  │
│       │              │              │               │         │
│  ┌────┴──────────────┴──────────────┴───────────────┴──────┐ │
│  │              AgentSession (核心会话抽象)                  │ │
│  │  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐  │ │
│  │  │  Tools  │ │Extensions│ │  Skills   │ │  Session   │  │ │
│  │  │ System  │ │  System  │ │  System   │ │  Manager   │  │ │
│  │  └─────────┘ └──────────┘ └──────────┘ └────────────┘  │ │
│  └─────────────────────────────────────────────────────────┘ │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────┴─────────────────────────────────┐
│               pi-agent-core (Agent 运行时)                    │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────────┐  │
│  │  Agent   │  │ AgentHarness │  │   Compaction Engine   │  │
│  │  Class   │  │  (高级封装)   │  │  (上下文压缩/分支摘要) │  │
│  └────┬─────┘  └──────┬───────┘  └───────────────────────┘  │
│       │               │                                      │
│  ┌────┴───────────────┴──────────────────────────────────┐   │
│  │              Agent Loop (消息循环)                      │   │
│  └───────────────────────────────────────────────────────┘   │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────┴─────────────────────────────────┐
│                  pi-ai (统一 LLM API)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ API Reg. │  │  Model   │  │  Stream  │  │   OAuth    │  │
│  │  (注册)   │  │ Registry │  │ (流式)    │  │  (认证)    │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────────┘  │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌──────────────────┐  │
│  │OpenAI   │ │Anthropic│ │ Google  │ │ Bedrock/Azure/   │  │
│  │Provider │ │Provider │ │Provider │ │ Mistral/CF/etc.  │  │
│  └─────────┘ └─────────┘ └─────────┘ └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
┌───────────────────────────┴─────────────────────────────────┐
│                   pi-tui (终端 UI 库)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ Terminal │  │  Editor  │  │Components│  │  Diff      │  │
│  │ (渲染)    │  │ Component│  │ (组件)    │  │ Rendering  │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 包依赖关系

```
pi-tui ────────────────────────────────────────── (无内部依赖)
   │
   ▼
pi-ai ─────────────────────────────────────────── (无内部依赖)
   │
   ▼
pi-agent-core ──── 依赖 pi-ai
   │
   ▼
pi-coding-agent ── 依赖 pi-ai + pi-agent-core + pi-tui
```

| 包名 | npm 包名 | 版本 | 职责 |
|------|----------|------|------|
| `packages/ai` | `@earendil-works/pi-ai` | 0.79.0 | 统一多提供商 LLM API |
| `packages/agent` | `@earendil-works/pi-agent-core` | 0.79.0 | Agent 运行时与状态管理 |
| `packages/coding-agent` | `@earendil-works/pi-coding-agent` | 0.79.0 | 编码代理 CLI |
| `packages/tui` | `@earendil-works/pi-tui` | 0.79.0 | 终端 UI 库 |

**外部关键依赖:**

| 包 | 依赖方 | 用途 |
|----|--------|------|
| `openai` | pi-ai | OpenAI API SDK |
| `@anthropic-ai/sdk` | pi-ai | Anthropic API SDK |
| `@google/genai` | pi-ai | Google Generative AI SDK |
| `@mistralai/mistralai` | pi-ai | Mistral API SDK |
| `@aws-sdk/client-bedrock-runtime` | pi-ai | AWS Bedrock SDK |
| `typebox` | pi-ai, pi-agent-core, pi-coding-agent | JSON Schema 类型构建 |
| `chalk` | pi-coding-agent | 终端颜色输出 |
| `diff` | pi-coding-agent | 文本差异计算 |
| `glob` | pi-coding-agent | 文件模式匹配 |
| `highlight.js` | pi-coding-agent | 代码语法高亮 |
| `marked` | pi-tui | Markdown 渲染 |
| `yaml` | pi-agent-core, pi-coding-agent | YAML 解析 |

---

## 4. packages/ai - 统一 LLM API

### 4.1 模块概述

`@earendil-works/pi-ai` 是整个系统的 LLM 交互层，提供统一的流式/非流式 API，屏蔽不同提供商的协议差异。支持 9 种 API 协议和 30+ 个提供商。

### 4.2 目录结构

```
packages/ai/src/
├── index.ts                    # 公共 API 导出
├── types.ts                    # 核心类型定义
├── stream.ts                   # 流式调用入口
├── models.ts                   # 模型注册与查找
├── models.generated.ts         # 自动生成的模型元数据
├── api-registry.ts             # API 提供商注册中心
├── images.ts                   # 图像生成接口
├── images-api-registry.ts      # 图像 API 注册中心
├── image-models.ts             # 图像模型定义
├── image-models.generated.ts   # 自动生成的图像模型元数据
├── oauth.ts                    # OAuth 入口
├── env-api-keys.ts             # 环境变量 API 密钥管理
├── session-resources.ts        # 会话资源管理
├── cli.ts                      # CLI 工具
├── bedrock-provider.ts         # Bedrock 提供商类型导出
├── providers/
│   ├── register-builtins.ts    # 内置提供商注册（延迟加载）
│   ├── anthropic.ts            # Anthropic 提供商
│   ├── openai-completions.ts   # OpenAI Completions 提供商
│   ├── openai-responses.ts     # OpenAI Responses 提供商
│   ├── openai-responses-shared.ts  # OpenAI Responses 共享逻辑
│   ├── openai-codex-responses.ts   # OpenAI Codex Responses 提供商
│   ├── openai-prompt-cache.ts      # OpenAI Prompt Cache
│   ├── google.ts               # Google 提供商
│   ├── google-shared.ts        # Google 共享逻辑
│   ├── google-vertex.ts        # Google Vertex 提供商
│   ├── amazon-bedrock.ts       # AWS Bedrock 提供商
│   ├── azure-openai-responses.ts   # Azure OpenAI 提供商
│   ├── mistral.ts              # Mistral 提供商
│   ├── cloudflare.ts           # Cloudflare 提供商
│   ├── faux.ts                 # 测试用伪提供商
│   ├── simple-options.ts       # 简化选项处理
│   ├── transform-messages.ts   # 消息格式转换
│   ├── github-copilot-headers.ts   # GitHub Copilot 请求头
│   └── images/
│       ├── register-builtins.ts    # 图像提供商注册
│       └── openrouter.ts           # OpenRouter 图像提供商
└── utils/
    ├── event-stream.ts         # 事件流 (AssistantMessageEventStream)
    ├── diagnostics.ts          # 诊断信息
    ├── validation.ts           # 参数校验
    ├── overflow.ts             # 上下文溢出处理
    ├── json-parse.ts           # JSON 解析
    ├── hash.ts                 # 哈希工具
    ├── headers.ts              # 请求头工具
    ├── abort-signals.ts        # 中断信号工具
    ├── sanitize-unicode.ts     # Unicode 清理
    ├── typebox-helpers.ts      # TypeBox 辅助
    ├── node-http-proxy.ts      # HTTP 代理
    └── oauth/
        ├── index.ts            # OAuth 入口
        ├── types.ts            # OAuth 类型
        ├── anthropic.ts        # Anthropic OAuth
        ├── github-copilot.ts   # GitHub Copilot OAuth
        ├── openai-codex.ts     # OpenAI Codex OAuth
        ├── device-code.ts      # 设备码流程
        ├── pkce.ts             # PKCE 流程
        └── oauth-page.ts       # OAuth 页面
```

### 4.3 核心类型

```typescript
// 支持的 API 协议类型
type KnownApi =
  | "openai-completions" | "mistral-conversations"
  | "openai-responses" | "azure-openai-responses"
  | "openai-codex-responses" | "anthropic-messages"
  | "bedrock-converse-stream" | "google-generative-ai"
  | "google-vertex";

// 提供商标识（30+ 个已知提供商）
type KnownProvider =
  | "anthropic" | "openai" | "google" | "google-vertex"
  | "amazon-bedrock" | "azure-openai-responses" | "openai-codex"
  | "mistral" | "deepseek" | "github-copilot" | "xai"
  | "groq" | "cerebras" | "openrouter" | "fireworks"
  | "together" | "cloudflare-workers-ai" | "xiaomi" | ...;

// 思考级别
type ThinkingLevel = "minimal" | "low" | "medium" | "high" | "xhigh";
type ModelThinkingLevel = "off" | ThinkingLevel;

// 流式传输方式
type Transport = "sse" | "websocket" | "websocket-cached" | "auto";

// 缓存保留策略
type CacheRetention = "none" | "short" | "long";

// 模型定义
interface Model<TApi extends Api> {
  id: string;           // 模型 ID（如 "claude-sonnet-4-20250514"）
  name: string;         // 显示名称
  api: TApi;            // 对应的 API 协议
  provider: string;     // 提供商名称
  baseUrl: string;      // API 基础 URL
  reasoning: boolean;   // 是否支持推理/思考
  input: string[];      // 支持的输入类型
  cost: { input: number; output: number; cacheRead: number; cacheWrite: number };
  contextWindow: number;  // 上下文窗口大小
  maxTokens: number;      // 最大输出 token 数
  thinkingLevelMap?: ThinkingLevelMap;
}

// 上下文（发送给 LLM 的消息列表）
interface Context {
  systemPrompt?: string;
  messages: Message[];
  tools?: Tool[];
  thinkingLevel?: ModelThinkingLevel;
}

// 流式选项
interface StreamOptions {
  temperature?: number;
  maxTokens?: number;
  signal?: AbortSignal;
  apiKey?: string;
  transport?: Transport;
  cacheRetention?: CacheRetention;
  sessionId?: string;
  onPayload?: (payload: unknown, model: Model<Api>) => unknown | undefined;
  onResponse?: (response: ProviderResponse, model: Model<Api>) => void;
  headers?: Record<string, string>;
}
```

### 4.4 关键函数与类

#### API 注册中心 (`api-registry.ts`)

```typescript
// API 提供商接口
interface ApiProvider<TApi, TOptions> {
  api: TApi;
  stream: StreamFunction<TApi, TOptions>;
  streamSimple: StreamFunction<TApi, SimpleStreamOptions>;
}

// 注册 API 提供商
function registerApiProvider<TApi, TOptions>(provider: ApiProvider<TApi, TOptions>, sourceId?: string): void

// 获取 API 提供商
function getApiProvider(api: Api): ApiProviderInternal | undefined

// 获取所有 API 提供商
function getApiProviders(): ApiProviderInternal[]

// 按 sourceId 注销提供商
function unregisterApiProviders(sourceId: string): void

// 清除所有提供商
function clearApiProviders(): void
```

#### 流式调用 (`stream.ts`)

```typescript
// 标准流式调用（使用提供商特定选项）
function stream<TApi extends Api>(
  model: Model<TApi>, context: Context, options?: ProviderStreamOptions
): AssistantMessageEventStream

// 简化流式调用（使用通用选项）
function streamSimple<TApi extends Api>(
  model: Model<TApi>, context: Context, options?: SimpleStreamOptions
): AssistantMessageEventStream

// 标准完成调用（等待完整响应）
async function complete<TApi extends Api>(
  model: Model<TApi>, context: Context, options?: ProviderStreamOptions
): Promise<AssistantMessage>

// 简化完成调用
async function completeSimple<TApi extends Api>(
  model: Model<TApi>, context: Context, options?: SimpleStreamOptions
): Promise<AssistantMessage>
```

#### 模型管理 (`models.ts`)

```typescript
// 获取特定模型
function getModel<TProvider, TModelId>(provider: TProvider, modelId: TModelId): Model<...>

// 获取所有提供商
function getProviders(): KnownProvider[]

// 获取某提供商的所有模型
function getModels<TProvider>(provider: TProvider): Model<...>[]

// 计算 token 使用成本
function calculateCost<TApi>(model: Model<TApi>, usage: Usage): Usage["cost"]

// 获取模型支持的思考级别
function getSupportedThinkingLevels<TApi>(model: Model<TApi>): ModelThinkingLevel[]

// 将思考级别钳制到模型支持的范围
function clampThinkingLevel<TApi>(model: Model<TApi>, level: ModelThinkingLevel): ModelThinkingLevel

// 比较两个模型是否相同
function modelsAreEqual<TApi>(a: Model<TApi> | null, b: Model<TApi> | null): boolean
```

#### 内置提供商注册 (`providers/register-builtins.ts`)

模块加载时自动注册所有内置提供商，采用延迟加载（`loadModule` + `createLazyStream`）策略，仅在首次使用时才加载对应的 SDK 模块：

| API 协议 | 提供商模块 | 说明 |
|----------|-----------|------|
| `anthropic-messages` | `anthropic.ts` | Anthropic Claude 系列 |
| `openai-completions` | `openai-completions.ts` | OpenAI Chat Completions |
| `openai-responses` | `openai-responses.ts` | OpenAI Responses API |
| `openai-codex-responses` | `openai-codex-responses.ts` | OpenAI Codex |
| `azure-openai-responses` | `azure-openai-responses.ts` | Azure OpenAI |
| `google-generative-ai` | `google.ts` | Google Gemini |
| `google-vertex` | `google-vertex.ts` | Google Vertex AI |
| `bedrock-converse-stream` | `amazon-bedrock.ts` | AWS Bedrock |
| `mistral-conversations` | `mistral.ts` | Mistral AI |

#### 事件流 (`utils/event-stream.ts`)

```typescript
// 助手消息事件流 - 核心流式响应抽象
class AssistantMessageEventStream {
  // 消费事件迭代器
  [Symbol.asyncIterator](): AsyncIterableIterator<AssistantMessageEvent>
  // 等待最终结果
  result(): Promise<AssistantMessage>
  // 中止流
  abort(): void
}
```

---

## 5. packages/agent - Agent 运行时核心

### 5.1 模块概述

`@earendil-works/pi-agent-core` 提供 Agent 的核心运行时，包括状态管理、消息循环、工具调用、会话持久化和上下文压缩。它是 `pi-ai` 之上的抽象层，为上层应用提供完整的 Agent 生命周期管理。

### 5.2 目录结构

```
packages/agent/src/
├── index.ts                    # 公共 API 导出
├── agent.ts                    # Agent 类（状态机 + 事件系统）
├── agent-loop.ts               # Agent 循环逻辑
├── types.ts                    # 核心类型定义
├── proxy.ts                    # 代理工具
├── node.ts                     # Node.js 入口
└── harness/
    ├── agent-harness.ts        # Agent Harness（高级封装）
    ├── types.ts                # Harness 类型（会话树、文件系统、执行环境等）
    ├── messages.ts             # 消息转换
    ├── prompt-templates.ts     # 提示模板
    ├── skills.ts               # 技能系统
    ├── system-prompt.ts        # 系统提示生成
    ├── compaction/
    │   ├── compaction.ts       # 上下文压缩引擎
    │   ├── branch-summarization.ts  # 分支摘要
    │   └── utils.ts            # 压缩工具
    ├── session/
    │   ├── session.ts          # 会话抽象
    │   ├── jsonl-repo.ts       # JSONL 会话仓库
    │   ├── jsonl-storage.ts    # JSONL 会话存储
    │   ├── memory-repo.ts      # 内存会话仓库
    │   ├── memory-storage.ts   # 内存会话存储
    │   ├── repo-utils.ts       # 仓库工具
    │   └── uuid.ts             # UUID v7 生成
    ├── env/
    │   └── nodejs.ts           # Node.js 执行环境
    └── utils/
        ├── shell-output.ts     # Shell 输出处理
        └── truncate.ts         # 截断工具
```

### 5.3 核心类型

```typescript
// Agent 消息（扩展自 LLM 消息，增加自定义角色）
type AgentMessage = UserMessage | AssistantMessage | ToolResultMessage | CustomMessage;

// Agent 状态
interface AgentState {
  systemPrompt: string;
  model: Model<any>;
  thinkingLevel: ModelThinkingLevel;
  tools: AgentTool[];
  messages: AgentMessage[];
  isStreaming: boolean;
  streamingMessage?: AgentMessage;
  pendingToolCalls: Set<string>;
  errorMessage?: string;
}

// Agent 工具定义
interface AgentTool<TInput = any> {
  name: string;
  description: string;
  inputSchema: TSchema;
  run: (input: Static<TInput>, context: AgentContext, signal?: AbortSignal) => Promise<AgentToolResult<TInput>>;
}

// Agent 事件
type AgentEvent =
  | { type: "agent_start" }
  | { type: "agent_end" }
  | { type: "turn_start"; message: AssistantMessage }
  | { type: "turn_end"; message: AssistantMessage; toolResults: ToolResultMessage[] }
  | { type: "tool_call_start"; toolCallId: string; toolName: string; input: Record<string, unknown> }
  | { type: "tool_call_end"; toolCallId: string; toolName: string; result: AgentToolResult }
  | { type: "message"; message: AgentMessage }
  | { type: "error"; error: Error };

// 工具执行模式
type ToolExecutionMode = "sequential" | "parallel";

// 消息队列模式
type QueueMode = "all" | "one-at-a-time";

// 流函数类型
type StreamFn = (...args: Parameters<typeof streamSimple>) => ReturnType<typeof streamSimple>;
```

### 5.4 关键类与函数

#### Agent 类 (`agent.ts`)

Agent 是对底层 Agent Loop 的有状态封装，管理消息队列、事件订阅和运行生命周期。

```typescript
class Agent {
  // 构造
  constructor(options?: AgentOptions)

  // 状态访问
  get state(): AgentState

  // 事件订阅
  subscribe(listener: (event: AgentEvent, signal: AbortSignal) => void): () => void

  // 消息队列操作
  steer(message: AgentMessage): void       // 在当前 turn 后注入消息
  followUp(message: AgentMessage): void     // 在 agent 停止后注入消息
  clearSteeringQueue(): void
  clearFollowUpQueue(): void

  // 运行控制
  prompt(text: string, images?: ImageContent[]): Promise<AgentMessage[]>
  continue(): Promise<AgentMessage[]>
  abort(): Promise<void>

  // 配置
  steeringMode: QueueMode
  followUpMode: QueueMode
  toolExecution: ToolExecutionMode
  sessionId?: string
  thinkingBudgets?: ThinkingBudgets
  transport: Transport
}
```

**AgentOptions:**
```typescript
interface AgentOptions {
  initialState?: Partial<AgentState>;
  convertToLlm?: (messages: AgentMessage[]) => Message[];
  transformContext?: (messages: AgentMessage[], signal?: AbortSignal) => Promise<AgentMessage[]>;
  streamFn?: StreamFn;
  getApiKey?: (provider: string) => Promise<string | undefined>;
  onPayload?: SimpleStreamOptions["onPayload"];
  onResponse?: SimpleStreamOptions["onResponse"];
  beforeToolCall?: (context: BeforeToolCallContext, signal?: AbortSignal) => Promise<BeforeToolCallResult | undefined>;
  afterToolCall?: (context: AfterToolCallContext, signal?: AbortSignal) => Promise<AfterToolCallResult | undefined>;
  prepareNextTurn?: (signal?: AbortSignal) => Promise<AgentLoopTurnUpdate | undefined>;
  steeringMode?: QueueMode;
  followUpMode?: QueueMode;
  sessionId?: string;
  thinkingBudgets?: ThinkingBudgets;
  transport?: Transport;
  maxRetryDelayMs?: number;
  toolExecution?: ToolExecutionMode;
}
```

#### Agent Loop (`agent-loop.ts`)

底层无状态循环，处理消息流和工具调用执行。

```typescript
// 启动新的 agent 循环
function agentLoop(
  prompts: AgentMessage[],
  context: AgentContext,
  config: AgentLoopConfig,
  signal?: AbortSignal,
  streamFn?: StreamFn,
): EventStream<AgentEvent, AgentMessage[]>

// 继续现有循环（用于重试）
function agentLoopContinue(
  context: AgentContext,
  config: AgentLoopConfig,
  signal?: AbortSignal,
  streamFn?: StreamFn,
): EventStream<AgentEvent, AgentMessage[]>
```

#### AgentHarness (`harness/agent-harness.ts`)

AgentHarness 是 Agent 之上的高级封装，增加了会话管理、压缩、分支摘要和资源管理。

```typescript
class AgentHarness {
  constructor(options: AgentHarnessOptions)

  // 发送提示
  prompt(text: string, options?: AgentHarnessPromptOptions): Promise<AgentMessage[]>

  // 继续运行
  continue(): Promise<AgentMessage[]>

  // 中止
  abort(): Promise<AbortResult>

  // 会话操作
  compact(options?: CompactOptions): Promise<CompactionResult>
  navigateTree(targetId: string, options?: NavigateTreeOptions): Promise<NavigateTreeResult>
  setModel(model: Model<any>): void
  setThinkingLevel(level: ThinkingLevel): void
  setResources(resources: AgentHarnessResources): void
  setActiveToolNames(names: string[]): void
  setStreamOptions(options: AgentHarnessStreamOptions): void

  // 事件订阅
  on<K extends keyof AgentHarnessEventResultMap>(
    event: K,
    handler: (payload: AgentHarnessEvent, signal: AbortSignal) => Promise<AgentHarnessEventResultMap[K] | undefined>,
  ): () => void
}
```

#### 会话系统 (`harness/session/`)

```typescript
// 会话接口
interface Session<TMetadata = SessionMetadata> {
  metadata: TMetadata;
  appendEntry(entry: SessionTreeEntry): Promise<void>;
  getEntry(id: string): Promise<SessionTreeEntry | undefined>;
  getPathToRoot(leafId: string | null): Promise<SessionTreeEntry[]>;
  getEntries(): Promise<SessionTreeEntry[]>;
  // ...
}

// 会话仓库接口
interface SessionRepo<TMetadata, TCreateOptions, TListOptions> {
  create(options: TCreateOptions): Promise<Session<TMetadata>>;
  open(metadata: TMetadata): Promise<Session<TMetadata>>;
  list(options?: TListOptions): Promise<TMetadata[]>;
  delete(metadata: TMetadata): Promise<void>;
  fork(source: TMetadata, options: SessionForkOptions): Promise<Session<TMetadata>>;
}

// JSONL 持久化仓库（默认实现）
class JsonlSessionRepo implements JsonlSessionRepoApi { ... }

// 内存仓库（测试用）
class MemorySessionRepo implements SessionRepo { ... }
```

#### 压缩引擎 (`harness/compaction/`)

```typescript
// 判断是否需要压缩
function shouldCompact(context: AgentContext, settings: CompactionSettings): boolean

// 准备压缩
function prepareCompaction(context: AgentContext, settings: CompactionSettings): CompactionPreparation

// 执行压缩
function compact(
  preparation: CompactionPreparation,
  model: Model<any>,
  apiKey: string,
  options?: { signal?: AbortSignal; headers?: Record<string, string> },
): Promise<CompactionResult>

// 生成摘要
function generateSummary(
  messages: AgentMessage[],
  model: Model<any>,
  apiKey: string,
  options?: { signal?: AbortSignal; previousSummary?: string; fileOps?: FileOperations },
): Promise<string>

// 估算 token 数
function estimateTokens(messages: AgentMessage[]): number
function estimateContextTokens(messages: AgentMessage[]): number
function calculateContextTokens(messages: AgentMessage[]): number

// 分支摘要
function generateBranchSummary(
  entries: SessionTreeEntry[],
  model: Model<any>,
  apiKey: string,
  options?: GenerateBranchSummaryOptions,
): Promise<BranchSummaryResult>
```

#### 文件系统与执行环境 (`harness/types.ts`)

```typescript
// 文件系统接口（后端无关）
interface FileSystem {
  cwd: string;
  absolutePath(path: string, signal?: AbortSignal): Promise<Result<string, FileError>>;
  readTextFile(path: string, signal?: AbortSignal): Promise<Result<string, FileError>>;
  writeFile(path: string, content: string | Uint8Array, signal?: AbortSignal): Promise<Result<void, FileError>>;
  listDir(path: string, signal?: AbortSignal): Promise<Result<FileInfo[], FileError>>;
  exists(path: string, signal?: AbortSignal): Promise<Result<boolean, FileError>>;
  // ...
}

// Shell 执行接口
interface Shell {
  exec(command: string, options?: ExecutionEnvExecOptions): Promise<Result<{stdout,stderr,exitCode}, ExecutionError>>;
  cleanup(): Promise<void>;
}

// 组合接口
interface ExecutionEnv extends FileSystem, Shell {}
```

---

## 6. packages/coding-agent - 编码代理 CLI

### 6.1 模块概述

`@earendil-works/pi-coding-agent` 是面向终端用户的编码代理 CLI 工具。它组合了 `pi-ai`、`pi-agent-core` 和 `pi-tui`，提供交互式 TUI、打印模式和 RPC 模式三种运行方式，内置 7 个编码工具和完整的扩展/技能系统。

### 6.2 目录结构

```
packages/coding-agent/src/
├── index.ts                    # 公共 API 导出
├── main.ts                     # 主入口（CLI 参数解析 + 模式调度）
├── cli.ts                      # CLI 入口
├── config.ts                   # 配置路径管理
├── migrations.ts               # 版本迁移
├── package-manager-cli.ts      # 包管理器 CLI
├── cli/
│   ├── args.ts                 # 命令行参数解析
│   ├── config-selector.ts      # 配置选择器
│   ├── file-processor.ts       # 文件参数处理
│   ├── initial-message.ts      # 初始消息构建
│   ├── list-models.ts          # 模型列表
│   └── session-picker.ts       # 会话选择器
├── core/
│   ├── index.ts                # 核心模块导出
│   ├── agent-session.ts        # Agent 会话（核心抽象）
│   ├── agent-session-runtime.ts # 会话运行时
│   ├── agent-session-services.ts # 会话服务工厂
│   ├── system-prompt.ts        # 系统提示生成
│   ├── auth-storage.ts         # 认证存储
│   ├── auth-guidance.ts        # 认证引导
│   ├── bash-executor.ts        # Bash 命令执行器
│   ├── defaults.ts             # 默认配置
│   ├── diagnostics.ts          # 诊断工具
│   ├── event-bus.ts            # 事件总线
│   ├── exec.ts                 # 进程执行
│   ├── http-dispatcher.ts      # HTTP 调度器
│   ├── keybindings.ts          # 快捷键管理
│   ├── messages.ts             # 消息格式化
│   ├── model-registry.ts       # 模型注册表
│   ├── model-resolver.ts       # 模型解析器
│   ├── output-guard.ts         # 输出守卫
│   ├── package-manager.ts      # 包管理器
│   ├── prompt-templates.ts     # 提示模板
│   ├── provider-attribution.ts # 提供商归属
│   ├── provider-display-names.ts # 提供商显示名
│   ├── resolve-config-value.ts # 配置值解析
│   ├── resource-loader.ts      # 资源加载器
│   ├── sdk.ts                  # SDK 接口
│   ├── session-cwd.ts          # 会话工作目录
│   ├── session-manager.ts      # 会话管理器
│   ├── settings-manager.ts     # 设置管理器
│   ├── skills.ts               # 技能系统
│   ├── slash-commands.ts       # 斜杠命令
│   ├── source-info.ts          # 来源信息
│   ├── telemetry.ts            # 遥测
│   ├── timings.ts              # 计时
│   ├── trust-manager.ts        # 信任管理器
│   ├── footer-data-provider.ts # 底栏数据提供者
│   ├── compaction/
│   │   ├── index.ts            # 压缩模块导出
│   │   ├── compaction.ts       # 压缩逻辑
│   │   ├── branch-summarization.ts  # 分支摘要
│   │   └── utils.ts            # 压缩工具
│   ├── extensions/
│   │   ├── index.ts            # 扩展系统导出
│   │   ├── loader.ts           # 扩展加载器
│   │   ├── runner.ts           # 扩展运行器
│   │   ├── types.ts            # 扩展类型定义
│   │   └── wrapper.ts          # 扩展包装器
│   ├── tools/
│   │   ├── index.ts            # 工具系统导出
│   │   ├── bash.ts             # Bash 工具
│   │   ├── read.ts             # Read 工具
│   │   ├── write.ts            # Write 工具
│   │   ├── edit.ts             # Edit 工具
│   │   ├── edit-diff.ts        # Edit Diff 模式
│   │   ├── find.ts             # Find 工具
│   │   ├── grep.ts             # Grep 工具
│   │   ├── ls.ts               # Ls 工具
│   │   ├── truncate.ts         # 截断工具
│   │   ├── path-utils.ts       # 路径工具
│   │   ├── render-utils.ts     # 渲染工具
│   │   ├── output-accumulator.ts # 输出累加器
│   │   ├── file-mutation-queue.ts # 文件变更队列
│   │   └── tool-definition-wrapper.ts # 工具定义包装器
│   └── export-html/
│       ├── index.ts            # HTML 导出
│       ├── ansi-to-html.ts     # ANSI 转 HTML
│       ├── tool-renderer.ts    # 工具渲染器
│       ├── template.html       # HTML 模板
│       ├── template.css        # CSS 模板
│       ├── template.js         # JS 模板
│       └── vendor/             # 第三方库
├── modes/
│   ├── index.ts                # 模式导出
│   ├── print-mode.ts           # 打印模式
│   ├── interactive/
│   │   ├── interactive-mode.ts # 交互模式
│   │   ├── components/         # UI 组件（30+ 个）
│   │   ├── theme/              # 主题系统
│   │   └── assets/             # 静态资源
│   └── rpc/
│       ├── rpc-mode.ts         # RPC 模式
│       ├── rpc-client.ts       # RPC 客户端
│       ├── rpc-types.ts        # RPC 类型
│       └── jsonl.ts            # JSONL 协议
├── bun/
│   ├── cli.ts                  # Bun 入口
│   ├── register-bedrock.ts     # Bedrock 注册
│   └── restore-sandbox-env.ts  # 沙箱环境恢复
└── utils/
    ├── ansi.ts                 # ANSI 工具
    ├── changelog.ts            # 变更日志工具
    ├── clipboard.ts            # 剪贴板
    ├── clipboard-native.ts     # 原生剪贴板
    ├── clipboard-image.ts      # 图像剪贴板
    ├── frontmatter.ts          # Frontmatter 解析
    ├── git.ts                  # Git 工具
    ├── html.ts                 # HTML 工具
    ├── image-convert.ts        # 图像转换
    ├── image-resize.ts         # 图像缩放
    ├── json.ts                 # JSON 工具
    ├── mime.ts                 # MIME 类型
    ├── paths.ts                # 路径工具
    ├── shell.ts                # Shell 配置
    ├── sleep.ts                # 睡眠工具
    ├── syntax-highlight.ts     # 语法高亮
    ├── version-check.ts        # 版本检查
    └── windows-self-update.ts  # Windows 自更新
```

### 6.3 核心类与函数

#### AgentSession (`core/agent-session.ts`)

AgentSession 是所有运行模式共享的核心抽象，封装了 Agent 状态访问、事件订阅、模型管理、压缩、Bash 执行、会话切换和分支功能。

```typescript
class AgentSession {
  // 发送提示
  prompt(text: string, options?: PromptOptions): Promise<AgentMessage[]>

  // 继续运行
  continue(): Promise<AgentMessage[]>

  // 中止
  abort(): Promise<void>

  // 模型与思考级别
  setModel(model: Model<any>): void
  setThinkingLevel(level: ThinkingLevel): void

  // 压缩
  compact(options?: CompactOptions): Promise<CompactionResult>

  // 会话树导航
  navigateTree(targetId: string): Promise<NavigateTreeResult>

  // 事件订阅
  onSessionStart(handler: (event: SessionStartEvent) => void): () => void
  onMessageStart(handler: (event: MessageStartEvent) => void): () => void
  onMessageUpdate(handler: (event: MessageUpdateEvent) => void): () => void
  onMessageEnd(handler: (event: MessageEndEvent) => void): () => void
  onToolExecutionStart(handler: (event: ToolExecutionStartEvent) => void): () => void
  onToolExecutionUpdate(handler: (event: ToolExecutionUpdateEvent) => void): () => void
  onToolExecutionEnd(handler: (event: ToolExecutionEndEvent) => void): () => void
  onTurnStart(handler: (event: TurnStartEvent) => void): () => void
  onTurnEnd(handler: (event: TurnEndEvent) => void): () => void
}
```

#### SDK (`core/sdk.ts`)

提供编程式创建和管理 Agent 会话的 API。

```typescript
// 创建 Agent 会话
function createAgentSession(options?: CreateAgentSessionOptions): Promise<CreateAgentSessionResult>

// 从服务创建会话
function createAgentSessionFromServices(options: CreateAgentSessionFromServicesOptions): Promise<CreateAgentSessionResult>

// 创建会话服务
function createAgentSessionServices(options: CreateAgentSessionServicesOptions): AgentSessionServices

// 创建会话运行时
function createAgentSessionRuntime(options): CreateAgentSessionRuntimeResult

// 工具工厂函数
function createBashTool(options?: BashToolOptions): AgentTool
function createReadTool(options?: ReadToolOptions): AgentTool
function createWriteTool(options?: WriteToolOptions): AgentTool
function createEditTool(options?: EditToolOptions): AgentTool
function createFindTool(options?: FindToolOptions): AgentTool
function createGrepTool(options?: GrepToolOptions): AgentTool
function createLsTool(options?: LsToolOptions): AgentTool
function createCodingTools(options?: ToolsOptions): AgentTool[]
function createReadOnlyTools(options?: ToolsOptions): AgentTool[]
```

#### 工具系统 (`core/tools/`)

内置 7 个编码工具，每个工具都提供 `createXxxTool`（AgentTool 实例）和 `createXxxToolDefinition`（扩展系统 ToolDefinition）两种创建方式：

| 工具 | 文件 | 功能 | Operations 接口 |
|------|------|------|----------------|
| **Bash** | `bash.ts` | 执行 Shell 命令 | `BashOperations` (spawn, exec) |
| **Read** | `read.ts` | 读取文件内容 | `ReadOperations` (readFile, readLines) |
| **Write** | `write.ts` | 写入文件内容 | `WriteOperations` (writeFile, appendFile) |
| **Edit** | `edit.ts` | 编辑文件（搜索替换） | `EditOperations` (readFile, writeFile) |
| **Find** | `find.ts` | 查找文件和目录 | `FindOperations` (listDir, fileInfo, exists) |
| **Grep** | `grep.ts` | 搜索文件内容 | `GrepOperations` (grep) |
| **Ls** | `ls.ts` | 列出目录内容 | `LsOperations` (listDir) |

工具通过 Operations 接口实现解耦，支持注入自定义实现（如沙箱环境）。

```typescript
// 文件变更队列 - 确保并发文件操作串行化
function withFileMutationQueue(tools: AgentTool[]): AgentTool[]

// 截断工具
function truncateHead(text: string, maxBytes: number): TruncationResult
function truncateTail(text: string, maxBytes: number): TruncationResult
function truncateLine(text: string, maxBytes: number): TruncationResult
```

#### 扩展系统 (`core/extensions/`)

扩展是 TypeScript 模块，可以订阅 Agent 生命周期事件、注册工具、注册命令和快捷键、与用户交互。

```typescript
// 扩展工厂
type ExtensionFactory = (api: ExtensionAPI) => Promise<Extension> | Extension;

// 扩展接口
interface Extension {
  name: string;
  // 生命周期钩子
  onSessionStart?(event: SessionStartEvent): Promise<void> | void;
  onSessionShutdown?(): Promise<void> | void;
  onBeforeAgentStart?(event: BeforeAgentStartEvent): Promise<BeforeAgentStartEventResult | undefined>;
  onBeforeProviderRequest?(event: BeforeProviderRequestEvent): Promise<BeforeProviderRequestEventResult | undefined>;
  onToolCall?(event: ToolCallEvent): Promise<ToolCallEventResult | undefined>;
  onToolResult?(event: ToolResultEvent): Promise<ToolResultPatch | undefined>;
  onInput?(event: InputEvent): Promise<InputEventResult | undefined>;
  onTurnStart?(event: TurnStartEvent): Promise<void> | void;
  onTurnEnd?(event: TurnEndEvent): Promise<void> | void;
  // ...
}

// 扩展 API（提供给扩展使用）
interface ExtensionAPI {
  // 工具注册
  registerTool(tool: ToolDefinition): void;
  // 命令注册
  registerCommand(command: RegisteredCommand): void;
  // 快捷键注册
  registerShortcut(shortcut: ExtensionShortcut): void;
  // 事件订阅
  onSessionStart(handler): () => void;
  onMessageStart(handler): () => void;
  // UI 交互
  showDialog(options: ExtensionUIDialogOptions): Promise<string | undefined>;
  showWidget(options: ExtensionWidgetOptions): void;
  // 状态访问
  getModel(): Model<any>;
  getThinkingLevel(): ThinkingLevel;
  getCwd(): string;
  // ...
}

// 扩展加载器
function discoverAndLoadExtensions(options): Promise<LoadExtensionsResult>

// 扩展运行器
class ExtensionRunner {
  dispatchEvent<TEvent>(event: TEvent): Promise<result>;
  // ...
}

// 工具定义辅助
function defineTool(options: ToolDefinition): ToolDefinition;
function wrapRegisteredTool(tool: RegisteredTool): AgentTool;
function wrapRegisteredTools(tools: RegisteredTool[]): AgentTool[];
```

#### 会话管理器 (`core/session-manager.ts`)

```typescript
class SessionManager {
  // 创建新会话
  create(options?: NewSessionOptions): Promise<SessionInfo>

  // 打开已有会话
  open(sessionId: string): Promise<SessionInfo>

  // 列出会话
  list(): Promise<SessionInfo[]>

  // 删除会话
  delete(sessionId: string): Promise<void>

  // 分叉会话
  fork(sessionId: string, options?): Promise<SessionInfo>

  // 构建会话上下文
  buildSessionContext(sessionId: string): Promise<SessionContext>

  // 迁移会话条目
  migrateSessionEntries(entries): SessionEntry[]

  // 当前会话版本
  static CURRENT_SESSION_VERSION: number
}
```

#### 设置管理器 (`core/settings-manager.ts`)

```typescript
class SettingsManager {
  // 获取设置
  get<T>(key: string): T | undefined
  get<T>(key: string, defaultValue: T): T

  // 设置值
  set(key: string, value: unknown): void

  // 作用域: session | project | global
  // 支持的设置项包括: model, thinkingLevel, compaction, retry, image, packages 等
}
```

#### 模型注册表 (`core/model-registry.ts`)

```typescript
class ModelRegistry {
  // 创建实例
  static create(authStorage: AuthStorage, cachePath?: string): Promise<ModelRegistry>

  // 获取模型
  getModel(provider: string, modelId: string): Model<any> | undefined

  // 获取提供商的所有模型
  getModels(provider: string): Model<any>[]

  // 获取所有提供商
  getProviders(): string[]

  // 注册自定义提供商
  registerProvider(provider: string, config: ProviderConfig): void

  // 刷新模型列表
  refresh(): Promise<void>
}
```

#### 事件总线 (`core/event-bus.ts`)

```typescript
interface EventBus {
  emit(event: string, data?: unknown): void
  on(event: string, handler: Function): () => void
  once(event: string, handler: Function): () => void
  off(event: string, handler: Function): void
}

function createEventBus(): EventBus
```

#### 运行模式

**交互模式 (`modes/interactive/interactive-mode.ts`):**
```typescript
class InteractiveMode {
  constructor(options: InteractiveModeOptions)
  run(): Promise<void>
  // TUI 界面，支持快捷键、会话切换、模型选择、扩展管理
}
```

**打印模式 (`modes/print-mode.ts`):**
```typescript
function runPrintMode(options: PrintModeOptions): Promise<void>
// 非交互式，将结果输出到终端或文件
```

**RPC 模式 (`modes/rpc/rpc-mode.ts`):**
```typescript
function runRpcMode(options): Promise<void>
// JSON-RPC 协议，支持远程控制和程序化调用

class RpcClient {
  constructor(options: RpcClientOptions)
  connect(): Promise<void>
  sendCommand(command: RpcCommand): Promise<RpcResponse>
  onEvent(listener: RpcEventListener): () => void
  close(): Promise<void>
}
```

---

## 7. packages/tui - 终端 UI 库

### 7.1 模块概述

`@earendil-works/pi-tui` 是一个终端用户界面库，提供差异渲染引擎，用于高效地构建基于文本的终端应用程序。它是 coding-agent 交互模式的 UI 基础。

### 7.2 目录结构

```
packages/tui/src/
├── index.ts                # 公共 API 导出
├── terminal.ts             # Terminal 核心类
├── editor-component.ts     # 编辑器组件
├── keys.ts                 # 键盘按键定义
├── undo-stack.ts           # 撤销/重做栈
├── autocomplete.ts         # 自动补全
├── native-modifiers.ts     # 原生修饰键
├── stdin-buffer.ts         # 标准输入缓冲
├── fuzzy.ts                # 模糊搜索
├── terminal-image.ts       # 终端图像渲染
└── components/             # UI 组件集合
    ├── box.ts              # 容器组件
    ├── input.ts            # 输入框组件
    ├── text.ts             # 文本显示组件
    ├── select-list.ts      # 选择列表组件
    ├── markdown.ts         # Markdown 渲染组件
    └── ...
```

### 7.3 关键类与函数

```typescript
// 终端核心类 - 差异渲染引擎
class Terminal {
  constructor(options?)
  render(component: Component): void    // 渲染组件（差异更新）
  readKey(): Promise<KeyEvent>          // 读取键盘输入
  clear(): void                         // 清屏
  // ...
}

// TUI 入口
class TUI {
  constructor(terminal: Terminal)
  run(component: Component): Promise<void>
  // ...
}

// 进程终端
class ProcessTerminal extends Terminal { ... }

// 编辑器组件
class EditorComponent {
  constructor(options?)
  getValue(): string
  setValue(value: string): void
  onInput(handler): void
  // ...
}

// 撤销栈
class UndoStack<T> {
  push(state: T): void
  undo(): T | undefined
  redo(): T | undefined
  canUndo(): boolean
  canRedo(): boolean
}

// 快捷键绑定
function setKeybindings(bindings: Keybinding[]): void

// 自动补全
interface AutocompleteProvider {
  getCompletions(input: string): AutocompleteItem[]
}

// 模糊搜索
function fuzzyMatch(pattern: string, text: string): FuzzyResult | null
```

### 7.4 依赖

| 依赖 | 用途 |
|------|------|
| `get-east-asian-width` | 东亚字符宽度计算 |
| `marked` | Markdown 渲染 |

---

## 8. 项目运行方式

### 8.1 环境要求

- **Node.js**: >= 22.19.0
- **npm**: 随 Node.js 安装
- **操作系统**: Linux / macOS / Windows (WSL)

### 8.2 安装与构建

```bash
# 安装依赖（跳过生命周期脚本，安全实践）
npm install --ignore-scripts

# 构建所有包（按依赖顺序）
npm run build
# 等价于: tui → ai → agent → coding-agent

# 代码检查（lint + format + type check）
npm run check

# 从源码运行 pi
./pi-test.sh
```

### 8.3 使用 CLI

```bash
# 交互模式（默认）
pi

# 打印模式（单次提示）
pi -p "解释这段代码"

# 指定模型
pi -m anthropic:claude-sonnet-4-20250514

# 恢复会话
pi --resume

# 列出可用模型
pi --list-models

# RPC 模式
pi --rpc

# 从文件输入
pi -f input.txt

# 查看帮助
pi --help
```

### 8.4 SDK 编程式使用

```typescript
import { createAgentSession, createCodingTools } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession({
  cwd: process.cwd(),
  model: myModel,
  tools: ["bash", "read", "write", "edit"],
});

const messages = await session.prompt("帮我重构这个函数");
```

### 8.5 扩展开发

扩展是 TypeScript 模块，放置在 `.pi/extensions/` 目录下：

```typescript
// .pi/extensions/my-extension.ts
import type { ExtensionFactory } from "@earendil-works/pi-coding-agent";

export default {
  name: "my-extension",
  async onSessionStart(event) {
    console.log("Session started!");
  },
  async onToolCall(event) {
    if (event.toolName === "bash") {
      return { block: true, reason: "Bash is not allowed" };
    }
  },
} satisfies ExtensionFactory;
```

### 8.6 技能文件

技能是 `SKILL.md` 文件，放置在 `.pi/skills/` 目录下：

```markdown
---
name: my-skill
description: 描述何时使用此技能
---

技能的详细指令内容...
```

---

## 9. 构建与发布

### 9.1 构建流程

构建按依赖拓扑顺序执行：

```
tui → ai → agent → coding-agent
```

每个包的构建命令：
```bash
tsgo -p tsconfig.build.json    # 使用 TypeScript native compiler
```

`pi-ai` 在构建前会自动生成模型元数据：
```bash
npm run generate-models         # 生成 models.generated.ts
npm run generate-image-models   # 生成 image-models.generated.ts
```

### 9.2 版本管理

所有包采用**锁步版本**（lockstep versioning），每次发布所有包一起更新：
- `patch`: 修复 + 新增功能
- `minor`: 破坏性变更
- 不使用 `major` 版本

```bash
# 发布补丁版本
PI_ALLOW_LOCKFILE_CHANGE=1 npm_config_min_release_age=0 npm run release:patch

# 发布次要版本
PI_ALLOW_LOCKFILE_CHANGE=1 npm_config_min_release_age=0 npm run release:minor
```

### 9.3 发布流程

1. 更新各包 CHANGELOG.md
2. 本地冒烟测试 (`npm run release:local`)
3. 运行发布脚本（版本号递增 + changelog 更新 + check + commit + tag + push）
4. CI 通过 `build-binaries.yml` 工作流自动发布到 npm（使用 OIDC 可信发布）

### 9.4 二进制构建

支持通过 Bun 编译为独立二进制：
```bash
npm run build:binary
# 生成 dist/pi 可执行文件
```

---

## 10. 测试体系

### 10.1 测试框架

- **Vitest**: 所有包的单元测试和集成测试
- **Node.js 内置测试**: pi-tui 包使用 `node --test`

### 10.2 运行测试

```bash
# 运行所有测试（跳过需要 API 密钥的 e2e 测试）
./test.sh

# 运行特定包的测试
npm run test --workspace=packages/ai

# 运行特定测试文件
node ../../node_modules/vitest/dist/cli.js --run test/specific.test.ts

# 运行 harness 测试
npm run test:harness --workspace=packages/agent
```

### 10.3 测试策略

- **Faux Provider**: 测试中使用 `faux.ts` 伪提供商，不依赖真实 API
- **E2E 测试**: 仅在设置了对应环境变量时运行
- **Suite 测试**: `packages/coding-agent/test/suite/` 使用 harness + faux provider
- **回归测试**: `packages/coding-agent/test/suite/regressions/` 按 issue 编号组织

---

## 11. 供应链安全

项目采取严格的供应链安全措施：

| 措施 | 说明 |
|------|------|
| 精确版本锁定 | 所有直接外部依赖精确到版本号 |
| `.npmrc` 配置 | `save-exact=true` + `min-release-age=2`（2天冷却期） |
| Lockfile 守护 | Pre-commit 阻止意外 lockfile 提交（需 `PI_ALLOW_LOCKFILE_CHANGE=1`） |
| Shrinkwrap | `coding-agent` 包含 `npm-shrinkwrap.json`，锁定传递依赖 |
| CI 安装 | `npm ci --ignore-scripts` |
| 定期审计 | GitHub Actions 定时运行 `npm audit` |
| 生命周期脚本白名单 | Shrinkwrap 生成脚本有显式允许列表 |
| 冒烟测试 | 发布前在仓库外独立安装验证 |

---

## 附录: 关键配置文件

| 文件 | 用途 |
|------|------|
| `package.json` | Monorepo 根配置，workspaces 定义 |
| `tsconfig.json` | TypeScript 项目引用和路径映射 |
| `tsconfig.base.json` | TypeScript 基础编译选项（ES2022, Node16, strict） |
| `biome.json` | Biome 代码检查和格式化配置 |
| `.npmrc` | npm 行为配置（精确版本、冷却期） |
| `.husky/pre-commit` | Git pre-commit 钩子 |
| `packages/*/package.json` | 各包独立配置 |
| `packages/*/tsconfig.build.json` | 各包构建配置 |
| `packages/*/vitest.config.ts` | 各包测试配置 |
