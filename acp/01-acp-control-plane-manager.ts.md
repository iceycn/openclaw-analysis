# ACP控制平面管理器详细分析

## 🏗️ 系统架构概述

ACP（Agent Control Plane）控制平面管理器是**会话生命周期和Turn执行的核心引擎**，通过**Actor队列模型**、**双重尝试机制**、**身份协调**、**运行时缓存**等设计，实现高效、可靠的ACP会话管理。

---

## 1. 核心状态结构

```typescript
private readonly actorQueue = new SessionActorQueue();        // Session级FIFO队列
private readonly runtimeCache = new RuntimeCache();              // 运行时句柄缓存
private readonly activeTurnBySession = new Map<string, ActiveTurnState>(); // 活跃Turn
private readonly turnLatencyStats: TurnLatencyStats = { completed, failed, totalMs, maxMs };
private readonly errorCountsByCode = new Map<string, number>(); // 错误码统计
private evictedRuntimeCount = 0;
private lastEvictedAt: number | undefined;
```

---

## 2. 会话解析 - resolveSession()

### 2.1 方法签名

```typescript
async resolveSession(input: AcpResolveSessionInput): Promise<AcpSessionResolution>
```

### 2.2 三种解析结果

```typescript
export type AcpSessionResolution =
  | { kind: "none"; sessionKey: string }        // 无效
  | { kind: "stale"; sessionKey: string; error: AcpRuntimeError }  // 会话过期
  | { kind: "ready"; sessionKey: string; meta: SessionAcpMeta };     // 就绪
```

### 2.3 核心逻辑

- **只读操作**：不创建也不写入任何状态
- **规范化sessionKey**：通过canonicalizeAcpSessionKey标准化
- **可辨识联合**：调用方通过kind字段精确匹配处理分支

---

## 3. 会话初始化 - initializeSession()

### 3.1 方法签名

```typescript
async initializeSession(input: AcpInitializeSessionInput): Promise<{
  runtime: AcpRuntime;
  handle: AcpRuntimeHandle;
  meta: SessionAcpMeta;
}>
```

### 3.2 输入类型

```typescript
export type AcpInitializeSessionInput = {
  cfg: OpenClawConfig;
  sessionKey: string;
  agent: string;
  mode: AcpRuntimeSessionMode;
  resumeSessionId?: string;
  cwd?: string;
  backendId?: string;
};
```

### 3.3 核心算法流程

```
1. 规范化sessionKey → 合法性校验
2. 清理空闲runtime句柄（evictIdleRuntimeHandles）
3. 获取后端runtime（requireRuntimeBackend）
4. 验证并发会话数限制（enforceConcurrentSessionLimit）
5. 通过withSessionActor串行化执行：
   a. 调用runtime.ensureSession()创建/恢复会话
   b. 创建初始身份mergeSessionIdentity
   c. 写入SessionAcpMeta持久化
   d. 设置运行时缓存setCachedRuntimeState
6. 错误时：关闭runtime并清理
```

### 3.4 双写保护机制

```typescript
// 先尝试持久化meta，如果失败则同步关闭runtime
try {
  await writeSessionMeta({ sessionKey, meta: persisted });
} catch {
  await runtime.close({ reason: "session-meta-persist-failed" });
  throw;
}
```

---

## 4. Turn执行 - runTurn()

### 4.1 方法签名

```typescript
async runTurn(input: AcpRunTurnInput): Promise<void>
```

### 4.2 输入类型

```typescript
export type AcpRunTurnInput = {
  cfg: OpenClawConfig;
  sessionKey: string;
  text: string;
  attachments?: AcpTurnAttachment[];
  mode: AcpRuntimePromptMode;      // "prompt" | "continue" | "oneshot"
  requestId: string;
  signal?: AbortSignal;
  onEvent?: (event: AcpRuntimeEvent) => Promise<void> | void;
};
```

### 4.3 双重尝试机制

```typescript
for (let attempt = 0; attempt < 2; attempt += 1) {
  try {
    // ...执行turn...
  } catch (error) {
    if (retryFreshHandle) continue;  // 重试
  }
}
```

### 4.4 Turn执行循环

```typescript
const turnPromise = (async () => {
  for await (const event of runtime.runTurn({ handle, text, attachments, mode, requestId, signal: combinedSignal })) {
    if (!eventGate.open) continue;  // 超时后不再处理事件
    if (event.type === "error") {
      streamError = new AcpRuntimeError(normalizeAcpErrorCode(event.code), ...);
    } else if (event.type === "text_delta" || event.type === "tool_call") {
      sawTurnOutput = true;  // 标记"已有输出"
    }
    if (input.onEvent) await input.onEvent(event);
  }
  if (eventGate.open && streamError) throw streamError;
})();
```

### 4.5 超时控制

```typescript
const turnTimeoutMs = this.resolveTurnTimeoutMs({ cfg, meta });
await this.awaitTurnWithTimeout({
  turnPromise,
  timeoutMs: turnTimeoutMs + ACP_TURN_TIMEOUT_GRACE_MS,  // 宽限期1000ms
  onTimeout: async () => {
    eventGate.open = false;
    skipPostTurnCleanup = true;
    await this.cleanupTimedOutTurn({ sessionKey, activeTurn, mode: sessionMode });
  },
});
```

---

## 5. 状态机管理

### 5.1 getSessionStatus()

```typescript
async getSessionStatus(params): Promise<AcpSessionStatus>
// 返回完整会话状态快照
```

### 5.2 setSessionRuntimeMode()

```typescript
async setSessionRuntimeMode(params): Promise<AcpSessionRuntimeOptions>
// 验证backend支持 → 调用runtime.setMode() → 持久化runtimeOptions
```

### 5.3 closeSession()

```typescript
async closeSession(input: AcpCloseSessionInput): Promise<AcpCloseSessionResult>
// 关闭决策树处理discardPersistentState和错误
```

---

## 6. 身份协调 - reconcileRuntimeSessionIdentifiers()

### 6.1 核心算法

```
1. 获取当前运行时状态
2. 从meta解析currentIdentity
3. 从handle事件创建eventIdentity
4. 从runtimeStatus创建statusIdentity
5. 三者合并 → nextIdentity
6. 检查handle标识符是否变化
7. 如有变化 → 更新缓存句柄
8. 如identity变化 → 持久化meta
```

### 6.2 合并策略 - mergeSessionIdentity()

- 合并当前身份+新身份
- 处理pending→resolved转换
- 保留acpxRecordId（稳定持久化ID）
- 处理身份冲突和状态跃迁

---

## 7. 运行时缓存 - RuntimeCache

### 7.1 缓存条目

```typescript
export type CachedRuntimeState = {
  runtime: AcpRuntime;
  handle: AcpRuntimeHandle;
  backend: string;
  agent: string;
  mode: AcpRuntimeSessionMode;
  cwd?: string;
  appliedControlSignature?: string;
};
```

### 7.2 缓存复用条件

```typescript
// 必须所有字段完全匹配才复用
if (backendMatches && agentMatches && modeMatches && cwdMatches && handleMatchesMeta && isCachedRuntimeHandleReusable({...})) {
  return cached;
}
```

### 7.3 空闲驱逐 - evictIdleRuntimeHandles()

```typescript
// 基于idleTtlMs配置进行空闲驱逐
while (hasIdleCandidates) {
  const candidates = collectIdleCandidates(idleTtlMs);
  await actorQueue.run(sessionKey, async () => {
    await runtime.close({ reason: "idle-evicted" });
  });
}
```

---

## 8. Session Actor队列 - SessionActorQueue

### 8.1 设计目的

保证**同一session的操作串行执行**，不同session之间可并行。

### 8.2 核心实现

```typescript
async run<T>(actorKey: string, op: () => Promise<T>): Promise<T> {
  return this.queue.enqueue(actorKey, op, {
    onEnqueue: () => { pending++ },
    onSettle: () => { pending-- },
  });
}
```

---

## 9. 错误处理

### 9.1 错误转换边界

```typescript
await withAcpRuntimeErrorBoundary({
  run: async () => await runtime.ensureSession({ ... }),
  fallbackCode: "ACP_SESSION_INIT_FAILED",
  fallbackMessage: "Could not initialize ACP session runtime.",
});
```

### 9.2 可恢复错误检测

```typescript
// 可重试条件（必须同时满足）
// 1. attempt === 0（第一次尝试）
// 2. !sawTurnOutput（模型尚未产生输出）
// 3. isRecoverableAcpxExitError || isRecoverableMissingPersistentSessionError
```

### 9.3 Turn完成记录

```typescript
private recordTurnCompletion(params: { startedAt: number; errorCode?: string }) {
  const durationMs = Math.max(0, Date.now() - params.startedAt);
  this.turnLatencyStats.totalMs += durationMs;
  this.turnLatencyStats.maxMs = Math.max(this.turnLatencyStats.maxMs, durationMs);
  if (params.errorCode) {
    this.turnLatencyStats.failed += 1;
    this.recordErrorCode(params.errorCode);
    return;
  }
  this.turnLatencyStats.completed += 1;
}
```

---

## 10. 核心设计模式

| 模式 | 说明 |
|------|------|
| **单例模式** | getAcpSessionManager() + ACP_SESSION_MANAGER_SINGLETON |
| **Actor模型** | SessionActorQueue — session级串行化 |
| **双重尝试** | runTurn — 最多重试2次 |
| **缓存复用** | RuntimeCache + ensureRuntimeHandle全字段匹配 |
| **身份状态机** | pending → resolved三路合并 |
| **错误边界** | withAcpRuntimeErrorBoundary统一错误转换 |
| **优雅超时** | awaitTurnWithTimeout + grace period |
| **可辨识联合** | AcpSessionResolution / AcpRuntimeError |
| **后台任务集成** | createBackgroundTaskRecord追踪进度 |

---

## 11. 总结

| 能力 | 说明 |
|------|------|
| **会话解析** | resolveSession()三种结果 |
| **会话初始化** | initializeSession()双写保护 |
| **Turn执行** | runTurn()双重尝试+超时控制 |
| **状态机** | getSessionStatus/setSessionRuntimeMode |
| **身份协调** | reconcileRuntimeSessionIdentifiers三路合并 |
| **运行时缓存** | RuntimeCache全字段匹配复用 |
| **空闲驱逐** | evictIdleRuntimeHandles idleTtlMs控制 |
| **Actor队列** | SessionActorQueue串行化保证 |
| **错误处理** | withAcpRuntimeErrorBoundary统一转换 |
| **可观测性** | getObservabilitySnapshot完整快照 |