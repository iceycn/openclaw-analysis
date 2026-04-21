# src/agents/cli.ts - Agent CLI详细分析

## 🏗️ 系统架构概述

Agent CLI是OpenClaw的核心命令接口，负责注册和执行agent相关的CLI命令，支持本地和Gateway两种运行模式。

---

## 1. CLI命令注册

### 1.1 registerAgentCommands

```typescript
export function registerAgentCommands(program: Command, args: {...})
```

**注册的子命令**：

| 命令 | 方法 | 描述 |
|------|------|------|
| agent | agentCliCommand | 通过Gateway运行单个agent回合 |
| agents list | agentsListCommand | 列出已配置的agents |
| agents bindings | agentsBindingsCommand | 列出路由绑定 |
| agents bind | agentsBindCommand | 添加路由绑定 |
| agents unbind | agentsUnbindCommand | 移除路由绑定 |
| agents add | agentsAddCommand | 添加新的隔离agent |
| agents set-identity | agentsSetIdentityCommand | 更新agent身份信息 |
| agents delete | agentsDeleteCommand | 删除agent并清理工作区 |

---

## 2. Gateway代理层

### 2.1 agentCliCommand - 主入口

```typescript
export async function agentCliCommand(
  opts: AgentCliOpts,
  runtime: RuntimeEnv,
  deps?: CliDeps
): Promise<GatewayAgentResponse>
```

**核心逻辑**：
```
opts.local === true?
  ├── YES → 直接调用agentCommand()本地执行
  └── NO  → 调用agentViaGatewayCommand()
            失败则降级到本地执行
```

### 2.2 agentViaGatewayCommand

```typescript
export async function agentViaGatewayCommand(
  opts: AgentCliOpts,
  runtime: RuntimeEnv
): Promise<GatewayAgentResponse>
```

**核心流程**：
1. 参数校验
2. 会话解析（resolveSessionKeyForRequest）
3. Gateway RPC调用
4. 结果格式化

### 2.3 parseTimeoutSeconds

```typescript
function parseTimeoutSeconds(opts: {...}): number
// 显式--timeout → 解析整数 → 配置默认值 → 验证非负
```

---

## 3. Agent命令执行核心层

### 3.1 agentCommand - CLI入口（信任模式）

```typescript
export async function agentCommand(
  opts: AgentCommandOpts,
  runtime: RuntimeEnv = defaultRuntime,
  deps: CliDeps = createDefaultDeps()
): Promise<unknown>
```

**信任模型**：
- senderIsOwner: 默认true
- allowModelOverride: 默认true

### 3.2 agentCommandFromIngress - HTTP/WS入口（严格校验）

```typescript
export async function agentCommandFromIngress(
  opts: AgentCommandIngressOpts,
  runtime: RuntimeEnv = defaultRuntime,
  deps: CliDeps = createDefaultDeps()
): Promise<unknown>
```

**安全约束**：
- senderIsOwner必须显式声明
- allowModelOverride必须显式声明

### 3.3 agentCommandInternal - 核心执行

```typescript
async function agentCommandInternal(
  opts: AgentCommandOpts & { senderIsOwner: boolean },
  runtime: RuntimeEnv,
  deps: CliDeps
): Promise<unknown>
```

**核心执行流程**：
```
prepareAgentCommandExecution()
  ├── 消息校验
  ├── 目标会话校验
  ├── 运行时配置解析
  ├── Agent ID验证
  ├── 思考级别规范化
  ├── 超时计算
  ├── 会话解析
  └── 工作区解析
        │
        ▼
   [ACP模式]              [标准模式]
   acpManager.runTurn    runWithModelFallback()
         │                     │
         ▼                     ▼
   ACP生命周期          模型降级循环
         │                     │
         ▼                     ▼
   persistAcpTurnTranscript  deliverAgent...
         │
         ▼
   buildAcpResult()
```

---

## 4. 配置解析

### 4.1 resolveAgentRuntimeConfig

```typescript
async function resolveAgentRuntimeConfig(
  runtime: RuntimeEnv,
  params?: {...}
): Promise<{ loadedRaw, sourceConfig, cfg }>
```

**配置加载策略**：
```
读取配置文件快照
    ↓（快照有效）
使用snapshot.resolved
    ↓（快照无效/读取失败）
回退到loadedRaw
    ↓
检查是否需要SecretRef解析
    ↓（需要）
调用resolveCommandConfigWithSecrets
```

### 4.2 hasAgentRuntimeSecretRefs

```typescript
function hasAgentRuntimeSecretRefs(params: {...}): boolean
// 检查models.providers/agents.list等中的SecretRef
```

---

## 5. 错误处理机制

### 5.1 参数校验错误
- 消息为空
- 未指定目标会话
- Agent ID未知

### 5.2 发送策略错误
```typescript
const sendPolicy = resolveSendPolicy({ cfg, entry, sessionKey, channel, chatType });
if (sendPolicy === "deny") {
  throw new Error("send blocked by session policy");
}
```

### 5.3 ACP生命周期错误
```typescript
if (acpResolution?.kind === "stale") {
  throw acpResolution.error;
}
```

### 5.4 模型切换错误
```typescript
if (liveSwitchRetries > MAX_LIVE_SWITCH_RETRIES) {
  throw new Error(`Exceeded maximum live model switch retries`);
}
```

---

## 6. 懒加载函数

| 函数 | 动态导入模块 |
|------|-------------|
| loadAttemptExecutionRuntime | ./command/attempt-execution.runtime.js |
| loadDeliveryRuntime | ./command/delivery.runtime.js |
| loadSessionStoreRuntime | ./command/session-store.runtime.js |
| loadTranscriptResolveRuntime | ../config/sessions/transcript-resolve.runtime.js |

---

## 7. 核心技术亮点

### 🏆 **架构设计亮点**

1. **入口分层**：
   - agentCommand() CLI信任模式
   - agentCommandFromIngress() HTTP/WS严格模式

2. **降级机制**：
   - Gateway失败自动降级到本地执行

3. **ACP/标准双模式**：
   - ACPManager.runTurn
   - runWithModelFallback循环

### ⚡ **性能优化亮点**

1. **懒加载**：
   - 运行时动态import

2. **模型降级**：
   - 最多5次重试

### 🛡️ **安全设计亮点**

1. **信任模型**：
   - CLI模式默认信任
   - Ingress模式显式声明

2. **发送策略**：
   - resolveSendPolicy控制发送

---

## 8. 总结

| 能力 | 说明 |
|------|------|
| **命令注册** | 8个agent子命令 |
| **双入口** | CLI信任/HTTP严格 |
| **双运行模式** | 本地/Gateway |
| **ACP支持** | acpManager.runTurn |
| **模型降级** | 最多5次重试 |
| **安全校验** | 发送策略/senderIsOwner |