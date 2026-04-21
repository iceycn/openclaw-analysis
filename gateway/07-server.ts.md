# src/gateway/server.ts - Gateway服务器详细分析

## 🏗️ 系统架构概述

Gateway服务器是OpenClaw的**核心通信Hub**，采用模块化设计，支持多宿主、认证、WebSocket、限速等企业级功能。

---

## 1. 核心组件

### 1.1 文件结构

```
server.ts (入口/导出)
    └── server.impl.ts (主实现)
            ├── server-runtime-state.ts (运行时状态)
            ├── server-live-state.ts (可变状态)
            ├── server-methods.ts (方法处理器)
            ├── server-ws-runtime.ts (WebSocket处理)
            ├── server-close.ts (关闭处理)
            └── server-*.ts (各类辅助)
```

---

## 2. 主入口：startGatewayServer()

### 2.1 方法签名

```typescript
export async function startGatewayServer(
  port = 18789,
  opts: GatewayServerOptions = {}
): Promise<GatewayServer>
```

### 2.2 GatewayServerOptions配置

```typescript
type GatewayServerOptions = {
  bind?: GatewayBindMode;           // loopback | lan | tailnet | auto
  host?: string;                      // 直接指定绑定主机
  controlUiEnabled?: boolean;         // 控制UI
  openAiChatCompletionsEnabled?: boolean; // Chat Completions API
  openResponsesEnabled?: boolean;     // Responses API
  auth?: GatewayAuthConfig;           // 认证配置
  tailscale?: GatewayTailscaleConfig; // Tailscale配置
  allowCanvasHostInTests?: boolean;  // 测试用
  wizardRunner?: ...;                 // 测试用
  startupStartedAt?: number;         // 启动时间戳
};
```

### 2.3 核心算法流程

```
1. 环境准备
   - 设置环境变量
   - 记录日志

2. 配置加载
   - loadGatewayStartupConfigSnapshot()
   - createRuntimeSecretsActivator()
   - prepareGatewayStartupConfig()
   - prepareGatewayPluginBootstrap()

3. 运行时配置解析
   - resolveGatewayRuntimeConfig()
   - createGatewayAuthRateLimiters()

4. 运行时状态创建
   - createGatewayRuntimeState()
   - createChannelManager()
   - createReadinessChecker()

5. 早期运行时启动
   - startGatewayEarlyRuntime()

6. 事件订阅和运行时服务
   - startGatewayEventSubscriptions()
   - startGatewayRuntimeServices()

7. 请求上下文和WebSocket处理
   - createGatewayAuxHandlers()
   - createGatewayRequestContext()
   - attachGatewayWsHandlers()
   - startGatewayPostAttachRuntime()

8. 定时服务激活
   - activateGatewayScheduledServices()
```

---

## 3. 运行时状态：createGatewayRuntimeState()

### 3.1 方法签名

```typescript
export async function createGatewayRuntimeState(params: {...}): Promise<{
  canvasHost: CanvasHostHandler | null;
  httpServer: HttpServer;
  wss: WebSocketServer;
  clients: Set<GatewayWsClient>;
  broadcast: GatewayBroadcastFn;
  // ... 更多状态
}>
```

### 3.2 核心流程

```
1. 插件注册表锁定
   - pinActivePluginHttpRouteRegistry()
   - pinActivePluginChannelRegistry()

2. Canvas主机初始化
   - createCanvasHostHandler()

3. 客户端集合和广播器创建

4. 请求处理器创建
   - createGatewayHooksRequestHandler()
   - createGatewayPluginRequestHandler()

5. 多宿主HTTP服务器创建
   - resolveGatewayListenHosts()
   - createGatewayHttpServer()

6. WebSocket服务器创建
   - noServer: true模式

7. 连接升级处理挂载
   - attachGatewayUpgradeHandler()

8. 运行时状态初始化
```

---

## 4. 消息路由：handleGatewayRequest()

### 4.1 方法签名

```typescript
export async function handleGatewayRequest(
  opts: GatewayRequestOptions & { extraHandlers?: GatewayRequestHandlers }
): Promise<void>
```

### 4.2 核心算法流程

```
1. 认证授权检查
   - authorizeGatewayMethod()

2. 启动时不可用方法检查
   - 检查unavailableGatewayMethods

3. 控制平面写速率限制
   - consumeControlPlaneWriteBudget()

4. 处理器查找
   - 优先extraHandlers
   - 次选coreGatewayHandlers

5. 处理器调用
   - withPluginRuntimeGatewayRequestScope()
```

---

## 5. 关闭处理：createGatewayCloseHandler()

### 5.1 方法签名

```typescript
export function createGatewayCloseHandler(params: {...}) {
  return async (opts?: { reason?: string; restartExpectedMs?: number | null }) => {...}
}
```

### 5.2 关闭算法流程

```
1. 停止Bonjour/Tailscale/Canvas
2. 停止所有频道
3. 释放代理工具和Gmail监控
4. 停止定时任务
5. 广播关闭事件
6. 清理间隔定时器
7. 订阅取消
8. 关闭所有WebSocket客户端
9. 优雅关闭WebSocket服务器
10. 优雅关闭HTTP服务器
```

**超时配置**：
- WebSocket关闭宽限期：1秒
- HTTP关闭等待：5秒

---

## 6. 核心方法处理器

### 6.1 coreGatewayHandlers

```typescript
export const coreGatewayHandlers: GatewayRequestHandlers = {
  ...connectHandlers,     // 连接管理
  ...logsHandlers,        // 日志
  ...voicewakeHandlers,    // 语音唤醒
  ...healthHandlers,       // 健康检查
  ...channelsHandlers,    // 频道管理
  ...chatHandlers,        // 聊天
  ...commandsHandlers,    // 命令
  ...cronHandlers,        // 定时任务
  ...deviceHandlers,      // 设备
  ...doctorHandlers,      // 诊断
  ...execApprovalsHandlers, // 执行批准
  ...webHandlers,         // Web处理
  ...modelsHandlers,     // 模型
  ...configHandlers,      // 配置
  ...wizardHandlers,      // 向导
  ...talkHandlers,        // 对话
  ...toolsCatalogHandlers,  // 工具目录
  ...toolsEffectiveHandlers, // 工具生效
  ...ttsHandlers,         // TTS
  ...skillsHandlers,      // 技能
  ...sessionsHandlers,    // 会话
  ...systemHandlers,      // 系统
  ...updateHandlers,      // 更新
  ...nodeHandlers,        // 节点
  ...nodePendingHandlers, // 待处理节点
  ...pushHandlers,        // 推送
  ...sendHandlers,        // 发送
  ...usageHandlers,       // 使用统计
  ...agentHandlers,       // 代理
  ...agentsHandlers,      // 多代理
};
```

**方法类别统计**：

| 类别 | 方法数 |
|------|--------|
| connect | 4 |
| health | 3 |
| channels | 5 |
| chat | 8 |
| config | 5 |
| node/nodePending | 6 |
| agent/agents | 6 |
| sessions | 4 |
| skills | 3 |
| tools | 4 |
| system | 4 |
| update | 2 |
| send/push | 4 |
| cron | 2 |
| doctor | 2 |
| execApprovals | 2 |
| usage | 2 |
| logs | 2 |
| device | 2 |
| talk/tts/voicewake | 4 |
| web | 2 |
| wizard | 2 |

---

## 7. 连接管理机制

### 7.1 客户端状态

```typescript
clients: Set<GatewayWsClient>
```

### 7.2 广播机制

```typescript
broadcast: (event: string, payload: unknown, opts?: {...}) => void
broadcastToConnIds: (connIds: string[], event: string, payload: unknown) => void
```

### 7.3 限速机制

```typescript
rateLimiter: AuthRateLimiter;
browserRateLimiter: AuthRateLimiter;
```

---

## 8. 控制平面写速率限制

```typescript
const CONTROL_PLANE_WRITE_METHODS = new Set([
  "config.apply",
  "config.patch",
  "update.run"
]);
// 限制: 3次/60秒
```

---

## 9. 核心技术亮点

### 🏆 **架构设计亮点**

1. **模块化设计**：
   - server-impl.ts主实现
   - 多个辅助模块

2. **懒加载**：
   - server.ts动态import

3. **工厂模式**：
   - createGatewayRuntimeState()
   - createGatewayCloseHandler()

4. **依赖注入**：
   - deps参数注入CLI依赖

### ⚡ **性能优化亮点**

1. **多宿主支持**：
   - resolveGatewayListenHosts()

2. **WebSocket noServer模式**：
   - 手动处理upgrade

3. **连接预算**：
   - preauthConnectionBudget

### 🛡️ **安全设计亮点**

1. **认证授权**：
   - authorizeGatewayMethod()

2. **速率限制**：
   - AuthRateLimiter

3. **控制平面写限制**：
   - CONTROL_PLANE_WRITE_METHODS

---

## 10. 总结

| 能力 | 说明 |
|------|------|
| **多宿主** | 同时监听多个IP地址 |
| **认证** | 角色+范围授权 |
| **WebSocket** | 消息路由和广播 |
| **速率限制** | Auth和Browser限速器 |
| **控制平面** | 写方法速率限制 |
| **优雅关闭** | 分阶段关闭所有资源 |
| **插件扩展** | 40+核心方法处理器 |