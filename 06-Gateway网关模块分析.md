# OpenClaw Gateway 网关模块深度分析

## 一、网关核心实现 (`src/gateway/`)

### 1.1 核心服务器 (`server.impl.ts`)

Gateway 是 OpenClaw 的核心通信枢纽，负责管理客户端连接、处理 RPC 请求、广播事件等。

**主要功能：**

- **启动流程** (`startGatewayServer`):
  1. 加载配置快照 (`loadGatewayStartupConfigSnapshot`)
  2. 初始化运行时密钥 (`createRuntimeSecretsActivator`)
  3. 准备插件引导 (`prepareGatewayPluginBootstrap`)
  4. 创建 HTTP/WebSocket 服务器 (`createGatewayRuntimeState`)
  5. 初始化节点会话运行时 (`createGatewayNodeSessionRuntime`)
  6. 附加 WebSocket 处理器 (`attachGatewayWsHandlers`)
  7. 启动后期运行时服务 (`startGatewayPostAttachRuntime`)

**关键组件：**

```typescript
// 运行时状态管理
runtimeState = createGatewayServerLiveState({
  hooksConfig: initialHooksConfig,
  cronState: buildGatewayCronService({...}),
  gatewayMethods: listActiveGatewayMethods(baseGatewayMethods),
})
```

---

### 1.2 运行时状态 (`server-runtime-state.ts`)

**创建的状态：**

- `clients: Set<GatewayWsClient>` - 所有连接的 WebSocket 客户端
- `broadcast: GatewayBroadcastFn` - 广播函数
- `chatRunState` - Chat 运行状态追踪
- `dedupe: Map<string, DedupeEntry>` - 去重表（防止重复处理）
- `chatAbortControllers` - 中止控制器

---

### 1.3 会话工具 (`session-utils.ts`)

**核心功能：**

- `loadSessionEntry()` - 加载会话条目
- `resolveGatewaySessionStoreTarget()` - 解析会话存储目标
- `loadCombinedSessionStoreForGateway()` - 加载组合会话存储
- `listSessionsFromStore()` - 列出所有会话
- `buildGatewaySessionRow()` - 构建会话行数据

---

## 二、协议定义 (`src/gateway/protocol/`)

### 2.1 协议框架 (`schema/frames.ts`)

**三种帧类型：**

```typescript
// 1. 请求帧 (RequestFrame)
RequestFrameSchema = Type.Object({
  type: Type.Literal("req"),
  id: NonEmptyString,        // 请求唯一 ID
  method: NonEmptyString,    // 方法名如 "chat.send"
  params: Type.Optional(Type.Unknown()),
})

// 2. 响应帧 (ResponseFrame)
ResponseFrameSchema = Type.Object({
  type: Type.Literal("res"),
  id: NonEmptyString,
  ok: Boolean,
  payload: Type.Optional(Type.Unknown()),
  error: Type.Optional(ErrorShapeSchema),
})

// 3. 事件帧 (EventFrame)
EventFrameSchema = Type.Object({
  type: Type.Literal("event"),
  event: NonEmptyString,      // 事件名如 "sessions.changed"
  payload: Type.Optional(Type.Unknown()),
  seq: Type.Optional(Type.Integer()),  // 事件序列号
  stateVersion: Type.Optional(StateVersionSchema),
})
```

---

### 2.2 连接握手协议 (`schema/frames.ts`)

**ConnectParams 包含：**

```typescript
ConnectParamsSchema = Type.Object({
  minProtocol: Integer,
  maxProtocol: Integer,
  client: {
    id: GatewayClientIdSchema,
    displayName: Optional(NonEmptyString),
    version: NonEmptyString,
    platform: NonEmptyString,
    mode: GatewayClientModeSchema,  // "cli" | "app" | "web" | "mobile"
  },
  caps: Optional(Array(NonEmptyString)),      // 客户端能力
  commands: Optional(Array(NonEmptyString)),  // 支持的命令
  permissions: Optional(Record(...)),        // 权限映射
  device: Optional({                          // 设备认证
    id, publicKey, signature, signedAt, nonce
  }),
  auth: Optional({                            // 认证信息
    token, bootstrapToken, deviceToken, password
  }),
})
```

---

### 2.3 会话相关协议 (`schema/sessions.ts`)

**主要操作：**

- `sessions.list` - 列出会话
- `sessions.create` - 创建会话
- `sessions.send` - 发送消息
- `sessions.subscribe` - 订阅消息
- `sessions.patch` - 更新会话配置
- `sessions.reset` - 重置会话
- `sessions.delete` - 删除会话
- `sessions.compact` - 压缩会话

---

### 2.4 节点协议 (`schema/nodes.ts`)

**Node 配对与通信：**

- `node.pair.request` - 请求配对
- `node.pair.approve` - 批准配对
- `node.pair.reject` - 拒绝配对
- `node.pair.verify` - 验证配对
- `node.list` - 列出节点
- `node.invoke` - 调用节点命令
- `node.pending.`* - 节点待处理工作

---

## 三、WebSocket 连接管理

### 3.1 连接处理器 (`server/ws-connection.ts`)

**连接生命周期：**

```
1. 客户端连接 → "connection" 事件触发
2. 发送 connect.challenge (nonce) 进行握手挑战
3. 客户端响应 nonce 完成认证
4. 客户端发送 connect RPC 请求
5. 服务器返回 hello-ok 确认
6. 进入正常运行状态
```

**关键参数：**

```typescript
attachGatewayWsConnectionHandler({
  wss,                    // WebSocket Server
  clients,               // 客户端集合
  preauthConnectionBudget, // 预认证连接预算
  rateLimiter,           // 限流器
  gatewayMethods,        // 可用方法列表
  events,                // 可订阅事件列表
  broadcast,            // 广播函数
})
```

---

### 3.2 消息处理器 (`server/ws-connection/message-handler.ts`)

**消息处理流程：**

```typescript
// 接收消息
socket.on("message", (data) => {
  const frame = JSON.parse(data.toString());

  // 根据帧类型处理
  switch (frame.type) {
    case "req":
      // 调用 handleGatewayRequest 处理 RPC
      await handleGatewayRequest({...});
      break;
    case "res":
      // 处理响应（通常用于 node.invoke 结果）
      break;
  }
})
```

---

### 3.3 广播系统 (`server-broadcast.ts`)

```typescript
// 创建广播器
const { broadcast, broadcastToConnIds } = createGatewayBroadcaster({ clients });

// 全局广播
broadcast("sessions.changed", payload, {
  dropIfSlow: true,           // 慢时丢弃
  stateVersion: { presence, health }
});

// 定向广播
broadcastToConnIds(connIds, "session.message", payload);
```

**事件范围守卫：**

```typescript
const EVENT_SCOPE_GUARDS = {
  "exec.approval.requested": [APPROVALS_SCOPE],
  "sessions.changed": [READ_SCOPE],
  "session.message": [READ_SCOPE],
}
```

---

## 四、RPC 机制

### 4.1 处理器注册 (`server-methods.ts`)

**核心网关方法处理器：**

```typescript
export const coreGatewayHandlers: GatewayRequestHandlers = {
  ...connectHandlers,     // 连接
  ...logsHandlers,       // 日志
  ...healthHandlers,     // 健康检查
  ...channelsHandlers,   // 通道管理
  ...chatHandlers,       // 聊天
  ...commandsHandlers,   // 命令
  ...cronHandlers,       // 定时任务
  ...deviceHandlers,     // 设备
  ...execApprovalsHandlers, // 执行审批
  ...configHandlers,     // 配置
  ...sessionsHandlers,   // 会话
  ...nodeHandlers,      // 节点
  ...pushHandlers,      // 推送
  ...sendHandlers,      // 发送
  ...agentHandlers,     // Agent
  ...agentsHandlers,    // 多 Agent
  // ... 更多
}
```

---

### 4.2 请求处理 (`handleGatewayRequest`)

```typescript
async function handleGatewayRequest(opts) {
  const { req, respond, client, context } = opts;

  // 1. 授权检查
  const authError = authorizeGatewayMethod(req.method, client);
  if (authError) {
    respond(false, undefined, authError);
    return;
  }

  // 2. 检查方法可用性
  if (context.unavailableGatewayMethods?.has(req.method)) {
    respond(false, undefined, errorShape(UNAVAILABLE, ...));
    return;
  }

  // 3. 控制平面写速率限制
  if (CONTROL_PLANE_WRITE_METHODS.has(req.method)) {
    const budget = consumeControlPlaneWriteBudget({ client });
    if (!budget.allowed) {
      respond(false, undefined, errorShape(RATE_LIMITED, ...));
      return;
    }
  }

  // 4. 查找并执行处理器
  const handler = opts.extraHandlers?.[req.method] ?? coreGatewayHandlers[req.method];
  if (!handler) {
    respond(false, undefined, errorShape(INVALID_REQUEST, "unknown method"));
    return;
  }

  // 5. 在插件运行时作用域内执行
  await withPluginRuntimeGatewayRequestScope({ context, client }, invokeHandler);
}
```

---

### 4.3 Chat 处理 (`server-methods/chat.ts`)

**chat.send 流程：**

```typescript
// 1. 参数验证
validateChatSendParams(params)

// 2. 解析会话
const { cfg, storePath, store, entry, canonicalKey } = loadSessionEntry(sessionKey);

// 3. 处理附件（图片等媒体）
const { savedMedia, attachments } = await saveMediaBuffer({...});

// 4. 创建回复调度器
const dispatcher = createReplyDispatcher({...});

// 5. 派发消息
await dispatchInboundMessage({
  msgContext,
  replyOptions,
  dispatcher,
});

// 6. 发送事件帧
respond(true, { messageId, runId });
broadcast("agent", agentEvent, { stateVersion: {...} });
```

---

## 五、Gateway 与 Agent、Channel 的交互

### 5.1 通道管理器 (`server-channels.ts`)

**通道生命周期管理：**

```typescript
export function createChannelManager(opts): ChannelManager {
  return {
    getRuntimeSnapshot,  // 获取运行时快照
    startChannels,       // 启动所有通道
    startChannel,         // 启动单个通道
    stopChannel,          // 停止通道
    markChannelLoggedOut, // 标记登出
    isManuallyStopped,    // 检查手动停止
    resetRestartAttempts, // 重置重试计数
  }
}
```

**通道重启策略：**

```typescript
const CHANNEL_RESTART_POLICY: BackoffPolicy = {
  initialMs: 5_000,
  maxMs: 5 * 60_000,    // 最多 5 分钟
  factor: 2,             // 指数退避
  jitter: 0.1,
};
const MAX_RESTART_ATTEMPTS = 10;
```

---

### 5.2 节点会话运行时 (`server-node-session-runtime.ts`)

**节点事件处理：**

```typescript
createGatewayNodeSessionRuntime({ broadcast }) => {
  nodeRegistry,              // 节点注册表
  nodePresenceTimers,      // 节点存在计时器
  sessionEventSubscribers,   // 会话事件订阅
  sessionMessageSubscribers, // 会话消息订阅
  nodeSendToSession,        // 发送至会话
  nodeSendToAllSubscribed,  // 发送至所有订阅者
  nodeSubscribe,            // 节点订阅
  nodeUnsubscribe,         // 取消订阅
  broadcastVoiceWakeChanged, // 语音唤醒变化
}
```

---

### 5.3 请求上下文 (`server-methods/shared-types.ts`)

**GatewayRequestContext 关键字段：**

```typescript
{
  deps: CliDeps,                    // CLI 依赖
  cron: CronServiceContract,        // 定时服务
  broadcast: GatewayBroadcastFn,    // 广播函数
  nodeSendToSession,                // 节点发送
  nodeSendToAllSubscribed,          // 节点广播
  subscribeSessionEvents,           // 订阅会话事件
  registerToolEventRecipient,       // 注册工具事件接收者
  startChannel,                     // 启动通道
  stopChannel,                     // 停止通道
}
```

---

## 六、认证与授权

### 6.1 认证模式 (`auth.ts`)

**支持的认证模式：**

- `none` - 无认证
- `token` - Token 认证
- `password` - 密码认证
- `trusted-proxy` - 信任代理认证
- `tailscale` - Tailscale 认证

**认证流程：**

```typescript
authorizeGatewayConnect({
  auth: resolvedAuth,
  connectAuth: params.auth,
  req,
  rateLimiter,
  clientIp,
}) => {
  // 1. 速率限制检查
  // 2. Tailscale 头部验证
  // 3. Token/Password 验证
  // 4. 返回认证结果
}
```

---

### 6.2 方法授权 (`method-scopes.ts`)

**作用域定义：**

- `ADMIN_SCOPE` - 管理员
- `READ_SCOPE` - 读取
- `WRITE_SCOPE` - 写入
- `PAIRING_SCOPE` - 配对
- `APPROVALS_SCOPE` - 审批

---

## 七、处理流程总览

### 7.1 客户端连接流程

```
TCP 连接 → WebSocket 握手 → connect.challenge → 客户端响应 nonce
→ connect RPC (带 auth) → authorizeGatewayConnect()
→ hello-ok → 客户端进入正常运行状态
```

---

### 7.2 RPC 请求流程

```
客户端发送 RequestFrame → validateRequestFrame()
→ authorizeGatewayMethod() [授权] → 检查方法可用性
→ 限流检查 (写方法) → 查找处理器
→ withPluginRuntimeGatewayRequestScope() 执行
→ respond() 返回 ResponseFrame
```

---

### 7.3 事件广播流程

```
内部事件 → broadcast("event.name", payload, opts)
→ 检查事件作用域 → 序列化帧
→ 遍历客户端集合 → WebSocket.send()
```

---

### 7.4 消息发送流程

```
chat.send RPC → loadSessionEntry() → 保存媒体
→ createReplyDispatcher() → dispatchInboundMessage()
→ Agent 处理 → 回复派发 → broadcast("agent", event)
→ respond(true, result)
```

---

## 八、关键文件速查表


| 文件                               | 功能              |
| -------------------------------- | --------------- |
| `server.impl.ts`                 | Gateway 服务器主入口  |
| `server.ts`                      | 服务器导出（延迟加载实现）   |
| `server-ws-runtime.ts`           | WebSocket 处理器附加 |
| `server-runtime-state.ts`        | 运行时状态创建         |
| `server-methods.ts`              | RPC 处理器注册与路由    |
| `server-broadcast.ts`            | 广播系统实现          |
| `auth.ts`                        | 认证与授权逻辑         |
| `session-utils.ts`               | 会话管理工具          |
| `server-channels.ts`             | 通道生命周期管理        |
| `server-node-session-runtime.ts` | 节点会话运行时         |
| `protocol/index.ts`              | 协议验证器导出         |
| `protocol/schema/frames.ts`      | 帧类型定义           |
| `protocol/schema/sessions.ts`    | 会话相关协议          |
| `protocol/schema/nodes.ts`       | 节点相关协议          |
| `server/ws-connection.ts`        | WebSocket 连接处理  |


