# OpenClaw Agent 代理核心模块深度分析

## 一、Agent 核心模块概述

### 1.1 模块位置

```
src/agents/              # AI 代理核心 (802 文件)
├── pi/                  # Pi Agent 实现
│   ├── run.ts          # Agent 主运行循环
│   ├── attempt.ts      # 尝试执行
│   ├── compact.ts      # 上下文压缩
│   ├── tool-catalog.ts # 工具目录
│   ├── providers/      # Provider 接口
│   ├── tools/          # 内置工具
│   └── hooks/          # Agent hooks
├── auto-reply/         # 自动回复
├── tasks/              # 任务系统
└── ...
```

---

### 1.2 Agent 类型定义

**核心类型** (`src/agents/pi/types.ts`):

```typescript
// Pi Agent 入口点
export type PiAgentEntry = {
  id: AgentId;                 // "main" | "pi" | 自定义ID
  name?: string;
  description?: string;
  config: PiAgentConfig;       // Agent 配置
  tools: PiToolCatalog;       // 可用工具
  provider: AiProviderRuntime; // AI Provider
  runtime: AgentRuntimeServices; // 运行时服务
};

// Agent 运行时服务
export type AgentRuntimeServices = {
  sessions: SessionStoreApi;     // 会话存储
  channels: ChannelOutboundRuntime;  // 通道出站
  config: ConfigApi;             // 配置 API
  logger: Logger;               // 日志
  attachments: MediaAttachmentCache;  // 附件缓存
  secrets: RuntimeSecretsApi;   // 密钥 API
  // ... 更多服务
};

// Provider 运行时接口
export type AiProviderRuntime = {
  complete(params: AiCompleteParams): Promise<AiCompleteResult>;
  stream?(params: AiStreamParams): Promise<AiStreamResult>;
  // 模型相关方法
};
```

---

## 二、Agent 主运行循环 (`run.ts`)

### 2.1 入口函数

```typescript
// src/agents/pi/run.ts
export async function runEmbeddedPiAgent(
  entry: PiAgentEntry,
  params: RunEmbeddedPiAgentParams,
): Promise<void> {
  // 1. 初始化
  const { agentId, config, tools, provider, runtime } = entry;

  // 2. 加载会话
  const session = await loadSession({ sessionKey, runtime });

  // 3. 主循环
  while (true) {
    // 4. 获取下一条消息
    const message = await runtime.messages.next(session.id);

    // 5. 检查终止条件
    if (shouldTerminate(message, config)) break;

    // 6. 执行推理
    const result = await runEmbeddedAttempt({
      agentId,
      session,
      message,
      config,
      tools,
      provider,
      runtime,
    });

    // 7. 处理结果
    await processResult(result, session, runtime);
  }
}
```

---

### 2.2 核心参数类型

```typescript
// src/agents/pi/run.ts
export type RunEmbeddedPiAgentParams = {
  agentId: string;
  sessionKey: string;
  config: PiAgentConfig;
  tools: PiToolCatalog;
  provider: AiProviderRuntime;
  runtime: AgentRuntimeServices;
  message?: AgentMessage;  // 可选初始消息
};
```

---

## 三、推理执行 (`attempt.ts`)

### 3.1 核心函数 `runEmbeddedAttempt`

这是 Agent 推理的核心执行函数:

```typescript
// src/agents/pi/attempt.ts
export async function runEmbeddedAttempt(params: {
  agentId: string;
  session: Session;
  message: AgentMessage;
  config: PiAgentConfig;
  tools: PiToolCatalog;
  provider: AiProviderRuntime;
  runtime: AgentRuntimeServices;
  attemptContext?: AttemptContext;  // 重试上下文
}): Promise<AttemptResult> {

  // 1. 构建消息历史
  const history = await buildMessageHistory({
    session,
    message,
    config,
    runtime,
  });

  // 2. 选择模型
  const model = resolveModel({
    config,
    message,
    provider,
  });

  // 3. 构建提示
  const prompt = buildPrompt({
    model,
    history,
    config,
    tools,
    runtime,
  });

  // 4. 执行推理
  if (config.streaming) {
    return await streamAttempt({...});
  } else {
    return await completeAttempt({...});
  }
}
```

---

### 3.2 流式推理 vs 完整推理

```typescript
// 流式推理
async function streamAttempt(params): Promise<AttemptResult> {
  const stream = await provider.stream({
    model,
    messages,
    tools,
    system,
  });

  // 流式处理
  for await (const chunk of stream) {
    yield chunk;  // 实时 yield
  }
}

// 完整推理
async function completeAttempt(params): Promise<AttemptResult> {
  const result = await provider.complete({
    model,
    messages,
    tools,
    system,
  });

  return {
    message: result.message,
    finishReason: result.finishReason,
    usage: result.usage,
  };
}
```

---

### 3.3 工具执行

```typescript
// 工具调用循环
async function executeTools(params: {
  tools: PiToolCatalog;
  runtime: AgentRuntimeServices;
}): Promise<ToolResult[]> {
  const results: ToolResult[] = [];

  for (const toolCall of pendingToolCalls) {
    // 1. 查找工具
    const tool = tools.find(toolCall.name);
    if (!tool) {
      results.push({ error: `Tool not found: ${toolCall.name}` });
      continue;
    }

    // 2. 执行工具
    const result = await tool.execute({
      input: toolCall.input,
      runtime,
    });

    // 3. 添加结果
    results.push(result);
  }

  return results;
}
```

---

## 四、上下文压缩 (`compact.ts`)

### 4.1 压缩触发条件

```typescript
// src/agents/pi/compact.ts
export function shouldCompact(params: {
  session: Session;
  config: PiAgentConfig;
}): boolean {
  const { messageCount, tokenCount, lastCompact } = session.stats;

  // 1. 消息数量限制
  if (messageCount > config.maxMessages) return true;

  // 2. Token 数量限制
  if (tokenCount > config.maxTokens) return true;

  // 3. 时间间隔
  if (lastCompact && Date.now() - lastCompact > config.compactAfterMs) return true;

  return false;
}
```

---

### 4.2 压缩策略

```typescript
// src/agents/pi/compact.ts
export async function compactSession(params: {
  session: Session;
  config: PiAgentConfig;
  runtime: AgentRuntimeServices;
}): Promise<void> {

  // 1. 分析消息历史
  const messages = await session.getMessages();

  // 2. 识别重要消息（用户明确指令、系统消息）
  const importantMessages = messages.filter(isImportantMessage);

  // 3. 压缩旧消息
  const compactedHistory = await compressMessages({
    messages,
    strategy: config.compactStrategy,  // "summary" | "prune" | "sparse"
    targetTokenCount: config.compactToTokens,
  });

  // 4. 保留摘要
  const summary = await buildSummary(messages);

  // 5. 替换会话历史
  await session.replaceHistory([summary, ...compactedHistory]);
}
```

---

### 4.3 压缩策略类型

```typescript
// src/agents/pi/compact.ts
export type CompactStrategy =
  | { type: "summary"; model: string }      // 使用模型生成摘要
  | { type: "prune"; keepLast: number }      // 保留最后 N 条消息
  | { type: "sparse"; interval: number }     // 保留间隔消息
  | { type: "full"; }                         // 保留所有消息
```

---

## 五、工具目录 (`tool-catalog.ts`)

### 5.1 工具注册

```typescript
// src/agents/pi/tool-catalog.ts
export interface PiToolCatalog {
  // 列出所有工具
  listTools(): PiTool[];

  // 查找工具
  findTool(name: string): PiTool | undefined;

  // 查找多个工具
  findTools(names: string[]): PiTool[];

  // 添加工具（运行时）
  registerTool(tool: PiTool): void;

  // 移除工具
  unregisterTool(name: string): void;
}
```

---

### 5.2 工具定义

```typescript
// src/agents/pi/tool-catalog.ts
export interface PiTool {
  name: string;
  description: string;
  inputSchema: JsonSchema;  // Zod schema
  outputSchema?: JsonSchema;

  // 执行函数
  execute(params: {
    input: unknown;
    runtime: AgentRuntimeServices;
    context: ToolExecutionContext;
  }): Promise<ToolResult>;

  // 可选钩子
  beforeExecute?: (params) => Promise<void>;
  afterExecute?: (params) => Promise<void>;
}
```

---

### 5.3 内置工具

OpenClaw 内置了多个工具 (`src/agents/pi/tools/`):


| 工具                 | 功能       |
| ------------------ | -------- |
| `code-execution`   | 执行代码     |
| `web-search`       | 网页搜索     |
| `web-fetch`        | 获取网页内容   |
| `file-read`        | 读取文件     |
| `file-write`       | 写入文件     |
| `image-generation` | 生成图像     |
| `browser`          | 浏览器控制    |
| `mcp`              | MCP 协议工具 |


---

## 六、Provider 接口

### 6.1 Provider 接口定义

```typescript
// src/agents/pi/providers/types.ts
export interface AiProviderRuntime {
  // 完整推理
  complete(params: AiCompleteParams): Promise<AiCompleteResult>;

  // 流式推理
  stream?(params: AiStreamParams): Promise<AiStreamResult>;

  // 模型信息
  getModel(modelId: string): ProviderModel | undefined;

  // 解析模型
  resolveModel(params: ResolveModelParams): ProviderModel;
}
```

---

### 6.2 模型解析

```typescript
// src/agents/pi/providers/resolve.ts
export function resolveModel(params: {
  config: PiAgentConfig;
  message: AgentMessage;
  provider: AiProviderRuntime;
}): ProviderModel {

  // 1. 检查配置中的显式模型
  if (params.config.model) {
    return params.provider.getModel(params.config.model);
  }

  // 2. 检查消息中的模型提示
  if (params.message.modelHint) {
    return params.provider.getModel(params.message.modelHint);
  }

  // 3. 使用默认模型
  return params.provider.resolveModel({ default: true });
}
```

---

## 七、会话管理

### 7.1 会话存储接口

```typescript
// src/agents/pi/sessions.ts
export interface SessionStoreApi {
  // 创建会话
  create(sessionKey: string): Promise<Session>;

  // 加载会话
  load(sessionKey: string): Promise<Session | null>;

  // 保存会话
  save(session: Session): Promise<void>;

  // 获取消息
  getMessages(sessionId: string): Promise<AgentMessage[]>;

  // 添加消息
  addMessage(sessionId: string, message: AgentMessage): Promise<void>;

  // 更新消息
  updateMessage(sessionId: string, messageId: string, updates: Partial<AgentMessage>): Promise<void>;

  // 删除会话
  delete(sessionKey: string): Promise<void>;
}
```

---

### 7.2 会话状态

```typescript
// src/agents/pi/sessions.ts
export interface Session {
  id: string;
  sessionKey: string;
  agentId: string;
  createdAt: Date;
  updatedAt: Date;
  stats: SessionStats;
  metadata: SessionMetadata;
}

export interface SessionStats {
  messageCount: number;
  tokenCount: number;
  lastCompact?: Date;
  lastMessage?: Date;
}

export interface SessionMetadata {
  channel?: string;
  accountId?: string;
  peerId?: string;
  threadId?: string;
}
```

---

## 八、Agent 消息流程

### 8.1 入站消息处理

```
Channel Provider → Monitor → Allowlist/Security
    ↓
dispatchInboundMessage() → recordInboundSession()
    ↓
runEmbeddedPiAgent() → buildMessageHistory()
    ↓
runEmbeddedAttempt() → 模型推理
    ↓
处理 Tool Calls 或生成回复
```

---

### 8.2 出站消息处理

```
Agent 决定发送消息
    ↓
createReplyDispatcher() → reply() 方法
    ↓
Channel Outbound Adapter → format message
    ↓
Channel Provider → send to user
```

---

## 九、关键文件索引


| 文件                                   | 功能          |
| ------------------------------------ | ----------- |
| `src/agents/pi/run.ts`               | Agent 主运行循环 |
| `src/agents/pi/attempt.ts`           | 推理执行逻辑      |
| `src/agents/pi/compact.ts`           | 上下文压缩       |
| `src/agents/pi/tool-catalog.ts`      | 工具目录        |
| `src/agents/pi/types.ts`             | 核心类型定义      |
| `src/agents/pi/providers/types.ts`   | Provider 接口 |
| `src/agents/pi/providers/resolve.ts` | 模型解析        |
| `src/agents/pi/sessions.ts`          | 会话管理        |
| `src/agents/pi/tools/*.ts`           | 内置工具        |


---

## 十、设计要点总结

1. **流式优先**: 支持流式推理，实时 yield 结果
2. **工具优先**: 完整的工具执行循环，支持嵌套工具调用
3. **压缩感知**: 智能上下文压缩，防止 token 溢出
4. **Provider 抽象**: 通过 Provider 接口支持多模型
5. **会话隔离**: 每个会话独立历史和状态
6. **可扩展**: 支持自定义工具和 Provider

