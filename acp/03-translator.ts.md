# src/acp/translator.ts - ACP翻译器详细分析

## 🏗️ 系统架构概述

ACP翻译器是OpenClaw ACP协议与Gateway之间的翻译桥梁，核心类是AcpGatewayAgent，实现@agentclientprotocol/sdk的Agent接口。

---

## 1. 辅助工具函数

### 1.1 isAdminScopeProvenanceRejection

```typescript
function isAdminScopeProvenanceRejection(err: unknown): boolean
// 检测错误是否为"系统来源字段需要管理员权限"的拒绝
```

### 1.2 isGatewayCloseError

```typescript
function isGatewayCloseError(err: unknown): boolean
// 检测错误是否为Gateway关闭错误
```

### 1.3 formatThinkingLevelName

```typescript
function formatThinkingLevelName(level: string): string
// 格式思考级别值
// xhigh → Extra High, adaptive → Adaptive, 其他首字母大写
```

### 1.4 buildThinkingModeDescription

```typescript
function buildThinkingModeDescription(level: string): string | undefined
// 为思考模式生成描述
```

### 1.5 buildSelectConfigOption

```typescript
function buildSelectConfigOption(params: {...}): SessionConfigOption
// 构建单个选择类型的会话配置选项
```

### 1.6 buildSessionPresentation

```typescript
function buildSessionPresentation(params: {...}): SessionPresentation
// 构建完整会话呈现对象
// 包含7个配置选项：thought_level/fast_mode/verbose_level等
```

### 1.7 extractReplayChunks

```typescript
function extractReplayChunks(message: GatewayTranscriptMessage): ReplayChunk[]
// 从Gateway消息中提取回放块
// type="text" → user_message_chunk/agent_message_chunk
// type="thinking" → agent_thought_chunk
```

### 1.8 buildSessionMetadata

```typescript
function buildSessionMetadata(params: {...}): SessionMetadata
// 构建会话元数据
// 标题优先级：derivedTitle > displayName > label > sessionKey
```

### 1.9 buildSessionUsageSnapshot

```typescript
function buildSessionUsageSnapshot(row?): SessionUsageSnapshot | undefined
// 构建会话使用量快照
```

### 1.10 buildSystemInputProvenance

```typescript
function buildSystemInputProvenance(originSessionId: string)
// 构建系统输入来源信息
```

---

## 2. 主类AcpGatewayAgent方法

### 2.1 start

```typescript
start(): void
// 启动代理
```

### 2.2 handleGatewayReconnect

```typescript
handleGatewayReconnect(): void
// 处理Gateway重连
// 1. 获取activeDisconnectContext
// 2. 清除
// 3. 协调待处理的提示
```

### 2.3 handleGatewayDisconnect

```typescript
handleGatewayDisconnect(reason: string): void
// 处理Gateway断开连接
// 1. 创建断开上下文（generation递增）
// 2. 附加到待处理提示
// 3. 启动断开定时器（5秒宽限期）
```

### 2.4 handleGatewayEvent

```typescript
async handleGatewayEvent(evt: EventFrame): Promise<void>
// 分发Gateway事件
// evt.event === "chat" → handleChatEvent
// evt.event === "agent" → handleAgentEvent
```

### 2.5 initialize

```typescript
async initialize(_params: InitializeRequest): Promise<InitializeResponse>
// 初始化ACP代理
```

### 2.6 newSession - 创建新会话

```typescript
async newSession(params: NewSessionRequest): Promise<NewSessionResponse>
// 核心算法：
// 1. 验证不支持每会话MCP服务器
// 2. 强制执行会话创建限流
// 3. 生成sessionId (UUID)
// 4. 创建会话并存储
// 5. 回放会话历史
// 6. 返回配置选项和模式
```

### 2.7 loadSession - 加载会话

```typescript
async loadSession(params: LoadSessionRequest): Promise<LoadSessionResponse>
// 类似newSession，但：
// - 已有会话时不执行限流
// - 获取历史消息记录
// - 回放会话历史
```

### 2.8 setSessionMode

```typescript
async setSessionMode(params: SetSessionModeRequest): Promise<SetSessionModeResponse>
// 设置会话思考模式
// thinkingLevel → modeId
```

### 2.9 setSessionConfigOption

```typescript
async setSessionConfigOption(params: SetSessionConfigOptionRequest): Promise<SetSessionConfigOptionResponse>
// 设置会话配置选项
// 支持：thought_level/fast_mode/verbose_level/trace_level等
```

### 2.10 prompt - 核心方法

```typescript
async prompt(params: PromptRequest): Promise<PromptResponse>
// 发送提示到Gateway并等待响应
// 防御措施：限制提示最大2MB (MAX_PROMPT_BYTES)
// 双重检查：extractTextFromPrompt逐块拒绝+最终组装检查
// 来源回退：首次带来源，被拒绝则重试不带
```

### 2.11 cancel

```typescript
async cancel(params: CancelNotification): Promise<void>
// 取消正在进行的提示
// 调用gateway.request("chat.abort", { runId })
```

---

## 3. 私有方法

### 3.1 handleAgentEvent

```typescript
private async handleAgentEvent(evt: EventFrame): Promise<void>
// 处理Agent工具事件
// start/update/result三个生命周期
```

### 3.2 handleChatEvent

```typescript
private async handleChatEvent(evt: EventFrame): Promise<void>
// 处理聊天事件
// delta/final/aborted/error四种状态
```

### 3.3 finishPrompt

```typescript
private async finishPrompt(sessionId, pending, stopReason): Promise<void>
// 完成提示处理
// 1. 删除待处理项
// 2. 清除活跃运行
// 3. 发送会话快照
// 4. 解析Promise
```

### 3.4 reconcilePendingPrompts

```typescript
private async reconcilePendingPrompts(observedGeneration, deadlineExpired): Promise<void>
// 协调所有待处理提示
// 遍历判断是否保留或拒绝
```

### 3.5 sendSessionSnapshotUpdate

```typescript
private async sendSessionSnapshotUpdate(sessionId, sessionSnapshot, options): Promise<void>
// 发送会话快照更新
// includeControls时发送current_mode_update和config_option_update
```

---

## 4. 安全特性

| 威胁 | 防护措施 |
|------|----------|
| DoS (内存耗尽) | MAX_PROMPT_BYTES=2MB限制 |
| 限流 | 固定窗口限流器(120请求/10秒) |
| Gateway断开 | 5秒宽限期+智能重连协调 |
| Admin scope拒绝 | 自动回退不带provenance发送 |

---

## 5. 总结

| 能力 | 说明 |
|------|------|
| **协议翻译** | ACP ↔ Gateway消息转换 |
| **会话管理** | newSession/loadSession |
| **模式控制** | setSessionMode/setSessionConfigOption |
| **提示处理** | prompt/cancel |
| **事件分发** | handleGatewayEvent |
| **安全防护** | 限流/DoS防护/来源回退 |