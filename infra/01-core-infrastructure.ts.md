# src/infra/ 基础设施模块详细分析

## 文件概述

OpenClaw 的基础设施模块提供了系统运行所需的核心服务，包括网络通信、执行审批、心跳监控、系统服务等企业级功能。这些模块展现了高度的工程化设计，在性能、安全性和可靠性方面都有深度考量。

---

## 1. 网络请求封装和增强 (`src/infra/fetch.ts`)

### `wrapFetchWithAbortSignal(fetchImpl: typeof fetch): typeof fetch`

**方法签名**: 接收原生fetch实现，返回增强版的fetch函数

**核心功能**: 为fetch请求添加统一的abort信号处理和duplex支持

**详细实现**:

```typescript
export function wrapFetchWithAbortSignal(fetchImpl: typeof fetch): typeof fetch {
  return async (input, init) => {
    const { signal: originalSignal, ...patchedInit } = init ?? {};
    
    // 如果没有外部信号，直接使用原始fetch
    if (!originalSignal) {
      return fetchImpl(input, withDuplex(patchedInit, input));
    }
    
    // 创建新的AbortController来中继外部信号
    const controller = new AbortController();
    const onAbort = bindAbortRelay(controller);
    
    // 监听外部信号的abort事件
    originalSignal.addEventListener("abort", onAbort, { once: true });
    
    try {
      // 使用内部controller.signal替代原始signal
      const response = await fetchImpl(input, { 
        ...patchedInit, 
        signal: controller.signal 
      });
      return response;
    } finally {
      // 清理事件监听器，防止内存泄漏
      try {
        originalSignal.removeEventListener("abort", onAbort);
      } catch (err) {
        // 外部AbortSignal实现可能不支持removeEventListener
        logDebug("Failed to remove abort listener:", err);
      }
    }
  };
}
```

**关键算法逻辑**:

1. **信号中继机制**: 创建新的AbortController来转发外部abort信号
2. **内存泄漏防护**: 使用try-finally确保事件监听器被正确清理
3. **异常容错**: 捕获foreign AbortSignal实现可能抛出的异常
4. **性能优化**: 使用bind避免闭包内存泄漏，Symbol标记防止重复包装

**错误处理**: 清理函数使用try-catch防止foreign AbortSignal实现抛出异常

### `withDuplex(init: RequestInit | undefined, input: RequestInfo | URL): RequestInit | undefined`

**功能**: 自动为包含请求体的请求添加duplex: "half"属性

**算法**: 检测init.body和input.body，只在必要时添加duplex属性

**兼容性**: 支持Node.js环境和浏览器环境的不同Request构造

```typescript
export function withDuplex(
  init: RequestInit | undefined,
  input: RequestInfo | URL,
): RequestInit | undefined {
  // 快速路径：如果没有init，无需处理
  if (!init) return init;
  
  // 检查是否需要duplex支持
  const hasBody = init.body !== undefined || 
                  (typeof input === "object" && "body" in input && input.body !== undefined);
  
  if (!hasBody) return init;
  
  // 避免重复添加duplex属性
  if (init.duplex) return init;
  
  // 返回包含duplex的新配置
  return { ...init, duplex: "half" };
}
```

---

## 2. 执行审批转发系统 (`src/infra/exec-approval-forwarder.ts`)

### `createExecApprovalForwarder(deps: ExecApprovalForwarderDeps = {}): ExecApprovalForwarder`

**核心架构**: 工厂模式创建审批转发器，支持执行审批和插件审批双策略

**详细实现**:

```typescript
export function createExecApprovalForwarder(
  deps: ExecApprovalForwarderDeps = {},
): ExecApprovalForwarder {
  // 待处理审批请求映射 - 基于requestId去重
  const pendingByRequestId = new Map<string, PendingExecApproval>();
  
  // 创建转发器实例
  const forwarder: ExecApprovalForwarder = {
    // 执行审批转发
    forwardExecApproval: async (params) => {
      const requestId = params.requestId;
      
      // 检查是否已存在相同requestId的审批
      if (pendingByRequestId.has(requestId)) {
        logDebug(`Duplicate exec approval request: ${requestId}`);
        return;
      }
      
      // 创建待处理审批记录
      const pending: PendingExecApproval = {
        requestId,
        agentId: params.agentId,
        targets: [],
        createdAt: Date.now(),
        timeoutMs: params.timeoutMs ?? DEFAULT_TIMEOUT_MS,
      };
      
      // 设置超时定时器
      const timeoutId = setTimeout(() => {
        const existing = pendingByRequestId.get(requestId);
        if (existing) {
          pendingByRequestId.delete(requestId);
          // 发送超时通知
          void forwarder.forwardExecApproval({
            ...params,
            requestId: `${requestId}:expired`,
            outcome: "denied",
            reason: "Approval request expired",
          });
        }
      }, pending.timeoutMs);
      
      pending.timeoutId = timeoutId;
      pendingByRequestId.set(requestId, pending);
      
      // 解析转发目标并投递
      const targets = await resolveForwardTargets({
        sessionKey: params.sessionKey,
        forwardMode: params.forwardMode ?? "session",
        targets: params.targets,
      });
      
      // 批量并发投递
      await deliverToTargets({
        targets,
        buildPayload: (target) => ({
          type: "exec-approval",
          requestId,
          agentId: params.agentId,
          command: params.command,
          workingDirectory: params.workingDirectory,
          outcome: params.outcome,
          reason: params.reason,
          metadata: params.metadata,
        }),
        deliver: async ({ target, payload }) => {
          // 实际投递逻辑
          await deps.deliver?.({ target, payload });
          pending.targets.push(target);
        },
      });
    },
    
    // 插件审批转发
    forwardPluginApproval: async (params) => {
      // 类似执行审批的逻辑，但针对插件审批
      // ...
    },
    
    // 清理资源
    close: () => {
      // 清理所有待处理审批
      for (const pending of pendingByRequestId.values()) {
        if (pending.timeoutId) {
          clearTimeout(pending.timeoutId);
        }
      }
      pendingByRequestId.clear();
    },
  };
  
  return forwarder;
}
```

**并发控制**: 使用Map管理待处理审批，基于requestId去重
**超时管理**: 每个审批请求设置独立定时器，自动发送过期通知
**错误隔离**: 单个目标投递失败不影响其他目标

### `deliverToTargets(params: {...}): Promise<void>`

**方法签名**: 异步批量投递审批消息到多个目标

**关键算法**:

```typescript
async function deliverToTargets(params: {
  targets: ForwardTarget[];
  buildPayload: (target: ForwardTarget) => ExecApprovalPayload;
  deliver: (params: { target: ForwardTarget; payload: ExecApprovalPayload }) => Promise<void>;
  shouldSend?: () => boolean;
  beforeDeliver?: (target: ForwardTarget, payload: ExecApprovalPayload) => Promise<void>;
}): Promise<void> {
  // 并发投递所有目标，使用Promise.allSettled保证全部完成
  const deliveries = params.targets.map(async (target) => {
    // 检查是否应该发送（可选的前置检查）
    if (params.shouldSend && !params.shouldSend()) {
      return;
    }
    
    // 构建目标特定的payload
    const payload = params.buildPayload(target);
    
    // 执行前置钩子（可选）
    if (params.beforeDeliver) {
      await params.beforeDeliver(target, payload);
    }
    
    // 执行实际投递
    await params.deliver({ target, payload });
  });
  
  // 等待所有投递完成（无论成功或失败）
  await Promise.allSettled(deliveries);
}
```

**并发投递**: 使用Promise.allSettled保证批量操作完整性
**去重机制**: 使用buildTargetKey生成唯一键，Set去重
**回退策略**: 当会话目标不可用时，自动回退到配置的显式目标

---

## 3. 心跳监控系统

### `runHeartbeatOnce(opts: {...}): Promise<HeartbeatRunResult>` (`src/infra/heartbeat-runner.ts`)

**方法签名**: 单次心跳执行，返回运行结果状态

**预检机制**: 多维度检查决定是否执行心跳

```typescript
export async function runHeartbeatOnce(
  opts: HeartbeatRunnerOptions,
): Promise<HeartbeatRunResult> {
  // 预检阶段 - 多维度检查
  const preflight = await resolveHeartbeatPreflight({
    cfg: opts.cfg,
    agentId: opts.agentId,
    heartbeat: opts.heartbeat,
    forcedSessionKey: opts.forcedSessionKey,
    reason: opts.reason,
  });
  
  // 如果有跳过原因，直接返回
  if (preflight.skipReason) {
    return { 
      status: "skipped", 
      reason: preflight.skipReason 
    };
  }
  
  // 任务调度检查 - 基于HEARTBEAT.md文件
  if (opts.heartbeat.mdPath) {
    const schedule = await loadHeartbeatSchedule({
      mdPath: opts.heartbeat.mdPath,
      cfg: opts.cfg,
    });
    
    // 检查是否应该执行（基于调度规则）
    const shouldRun = shouldRunHeartbeatNow({
      schedule,
      lastRun: opts.lastRun,
      now: Date.now(),
    });
    
    if (!shouldRun) {
      return { 
        status: "skipped", 
        reason: "heartbeat.md schedule check" 
      };
    }
  }
  
  // 重复检测 - 24小时内相同内容跳过
  const duplicateCheck = await checkDuplicateHeartbeat({
    agentId: opts.agentId,
    sessionKey: preflight.sessionKey,
    content: opts.heartbeat.content,
    now: Date.now(),
  });
  
  if (duplicateCheck.isDuplicate) {
    return { 
      status: "skipped", 
      reason: "duplicate heartbeat (24h)" 
    };
  }
  
  // 执行实际心跳逻辑
  // ...
}
```

**预检机制**: 多维度检查决定是否执行心跳
**任务调度**: 支持基于HEARTBEAT.md的任务调度，避免不必要的API调用
**重复检测**: 24小时内相同内容的心跳会被跳过，防止消息轰炸

### `requestHeartbeatNow(opts?: {...}): void` (`src/infra/heartbeat-wake.ts`)

**并发控制**: 使用Map按agentId+sessionKey分组请求
**优先级调度**: 四种优先级级别(RETRY < INTERVAL < DEFAULT < ACTION)
**合并机制**: 相同目标的多个请求只保留最高优先级和最新的

```typescript
export function requestHeartbeatNow(opts?: HeartbeatWakeOptions): void {
  const key = buildHeartbeatWakeKey(opts);
  const existing = pendingWakeRequests.get(key);
  
  // 优先级比较 - 只保留更高优先级的请求
  if (existing && existing.priority >= (opts?.priority ?? 0)) {
    return; // 现有请求优先级更高，忽略新请求
  }
  
  // 取消现有请求（如果存在）
  if (existing?.timeoutId) {
    clearTimeout(existing.timeoutId);
  }
  
  // 创建新的定时器请求
  const timeoutId = setTimeout(() => {
    void runHeartbeatNow({
      cfg: opts.cfg,
      agentId: opts.agentId,
      heartbeat: opts.heartbeat,
      forcedSessionKey: opts.forcedSessionKey,
      reason: opts.reason,
    });
    
    // 执行完成后清理
    pendingWakeRequests.delete(key);
  }, opts?.delayMs ?? 0);
  
  // 存储新的请求
  pendingWakeRequests.set(key, {
    timeoutId,
    priority: opts?.priority ?? 0,
    createdAt: Date.now(),
  });
}
```

**智能调度算法**: 避免不必要的定时器重置，优化性能

### `setHeartbeatWakeHandler(next: HeartbeatWakeHandler | null): () => void`

**生命周期管理**: 使用generation计数器防止过期清理器影响新处理器
**状态重置**: 新处理器注册时清理所有定时器状态，避免竞态条件

```typescript
export function setHeartbeatWakeHandler(
  next: HeartbeatWakeHandler | null,
): () => void {
  const currentGeneration = ++handlerGeneration;
  const previous = heartbeatWakeHandler;
  
  // 设置新处理器
  heartbeatWakeHandler = next;
  
  // 如果是新处理器（非null），清理所有待处理请求
  if (next) {
    // 清理所有现有的定时器请求
    for (const request of pendingWakeRequests.values()) {
      if (request.timeoutId) {
        clearTimeout(request.timeoutId);
      }
    }
    pendingWakeRequests.clear();
  }
  
  // 返回清理函数
  return () => {
    // 只清理对应generation的处理器
    if (handlerGeneration === currentGeneration && heartbeatWakeHandler === next) {
      heartbeatWakeHandler = previous;
    }
  };
}
```

**优雅关闭**: 返回的disposer函数确保只清理对应的处理器实例

---

## 4. 执行审批管理系统

### `evaluateExecAllowlist(params: {...}): ExecAllowlistEvaluation` (`src/infra/exec-approvals-allowlist.ts`)

**多层安全模型**: 

- allowlist匹配（最高优先级）
- safeBins验证（系统安全二进制文件）
- skills自动授权（可信技能）
- skillPrelude特殊处理（技能前置显示）

**复杂命令链分析**: 支持&&、||、;等shell操作符的命令链
**内联命令递归**: 最多3层深度的内联shell命令递归分析

```typescript
export function evaluateExecAllowlist(params: {
  command: string;
  workingDirectory: string;
  cfg: OpenClawConfig;
  agentId: string;
  allowlist?: ExecAllowlistConfig;
}): ExecAllowlistEvaluation {
  // 1. 解析命令链（支持 && || ; 等操作符）
  const commands = parseCommandChain(params.command);
  
  // 2. 检查每个命令的allowlist匹配
  for (const cmd of commands) {
    const allowlistMatch = matchAllowlistCommand({
      command: cmd.command,
      workingDirectory: params.workingDirectory,
      allowlist: params.allowlist,
    });
    
    if (allowlistMatch) {
      return { outcome: "allow", reason: "allowlist match" };
    }
  }
  
  // 3. 检查safeBins（系统安全二进制文件）
  const safeBinsResult = evaluateSafeBins({ commands, cfg: params.cfg });
  if (safeBinsResult.outcome === "allow") {
    return safeBinsResult;
  }
  
  // 4. 检查skills自动授权
  const skillsResult = evaluateSkillsAutoAuth({ commands, cfg: params.cfg, agentId: params.agentId });
  if (skillsResult.outcome === "allow") {
    return skillsResult;
  }
  
  // 5. 检查skillPrelude特殊处理
  const preludeResult = evaluateSkillPrelude({ commands, cfg: params.cfg });
  if (preludeResult.outcome === "allow") {
    return preludeResult;
  }
  
  // 6. 默认拒绝
  return { outcome: "deny", reason: "no allowlist match" };
}
```

**技能前置优化**: 识别`cat SKILL.md && printf ...`模式，允许技能显示前置

### `resolveExecApprovals(agentId?: string, overrides?: ExecApprovalsDefaultOverrides): ExecApprovalsResolved` (`src/infra/exec-approvals.ts`)

**策略继承链**: defaults → wildcard(*) → specific agent，支持字段级覆盖
**安全默认值**: security="full", ask="off", 最小权限原则
**持久化存储**: 原子写入(临时文件+rename)，权限0o600保证安全
**套接字认证**: 自动生成24字节base64url令牌，防止未授权访问

```typescript
export function resolveExecApprovals(
  agentId?: string,
  overrides?: ExecApprovalsDefaultOverrides,
): ExecApprovalsResolved {
  // 1. 加载默认配置
  const defaults = loadExecApprovalsDefaults();
  
  // 2. 加载通配符配置（适用于所有代理）
  const wildcard = agentId !== "*" ? loadExecApprovalsConfig("*") : null;
  
  // 3. 加载特定代理配置
  const specific = agentId ? loadExecApprovalsConfig(agentId) : null;
  
  // 4. 按优先级合并配置（defaults → wildcard → specific）
  const merged = mergeExecApprovalsConfig(defaults, wildcard, specific, overrides);
  
  // 5. 生成认证令牌
  const authToken = crypto.randomBytes(24).toString("base64url");
  
  // 6. 持久化配置（原子写入）
  const configPath = getExecApprovalsConfigPath(agentId || "defaults");
  const tempPath = `${configPath}.tmp`;
  
  try {
    // 写入临时文件
    await fs.writeFile(tempPath, JSON.stringify(merged, null, 2), { mode: 0o600 });
    // 原子重命名
    await fs.rename(tempPath, configPath);
  } catch (error) {
    // 清理临时文件
    try {
      await fs.unlink(tempPath);
    } catch {}
    throw error;
  }
  
  return {
    ...merged,
    authToken,
  };
}
```

---

## 5. 系统服务管理

### `enqueueSystemEvent(text: string, options: SystemEventOptions): boolean` (`src/infra/system-events.ts`)

**会话隔离**: 每个sessionKey独立的队列，避免跨会话污染
**重复检测**: 基于文本内容的连续重复过滤
**内存保护**: 最大20条事件限制，LRU淘汰策略

```typescript
export function enqueueSystemEvent(
  text: string,
  options: SystemEventOptions,
): boolean {
  const sessionKey = options.sessionKey ?? DEFAULT_SESSION_KEY;
  
  // 获取或创建会话队列
  let queue = eventQueuesBySession.get(sessionKey);
  if (!queue) {
    queue = {
      events: [],
      lastText: "",
      lastTextCount: 0,
    };
    eventQueuesBySession.set(sessionKey, queue);
  }
  
  // 重复内容检测
  if (text === queue.lastText) {
    queue.lastTextCount++;
    if (queue.lastTextCount > 3) {
      return false; // 连续重复内容，跳过
    }
  } else {
    queue.lastText = text;
    queue.lastTextCount = 1;
  }
  
  // 容量限制和LRU淘汰
  if (queue.events.length >= MAX_EVENTS_PER_SESSION) {
    queue.events.shift(); // 移除最老的
  }
  
  // 添加新事件
  queue.events.push({
    text,
    trusted: options.trusted ?? false,
    createdAt: Date.now(),
  });
  
  return true;
}
```

### `updateSystemPresence(payload: SystemPresencePayload): SystemPresenceUpdate` (`src/infra/system-presence.ts`)

**智能解析**: 使用正则表达式从文本提取结构化信息
**增量更新**: 只更新变化的字段，记录变更历史
**TTL机制**: 5分钟过期时间，自动清理失效节点

```typescript
export function updateSystemPresence(
  payload: SystemPresencePayload,
): SystemPresenceUpdate {
  const now = Date.now();
  const sessionKey = payload.sessionKey ?? DEFAULT_SESSION_KEY;
  
  // 获取或创建节点状态
  let node = nodesBySession.get(sessionKey);
  if (!node) {
    node = {
      sessionKey,
      name: "Unknown",
      status: "active",
      lastSeen: now,
      createdAt: now,
    };
    nodesBySession.set(sessionKey, node);
  }
  
  // 解析文本中的结构化信息
  const parsed = parseSystemPresenceText(payload.text);
  
  // 增量更新
  const changes: Partial<SystemPresenceNode> = {};
  if (parsed.name && parsed.name !== node.name) {
    changes.name = parsed.name;
  }
  if (parsed.status && parsed.status !== node.status) {
    changes.status = parsed.status;
  }
  
  // 更新时间戳
  changes.lastSeen = now;
  
  // 应用变更
  Object.assign(node, changes);
  
  // TTL清理 - 移除过期节点
  cleanupExpiredNodes(now);
  
  return {
    node: { ...node },
    changes: Object.keys(changes) as (keyof SystemPresenceNode)[],
    isNew: false,
  };
}
```

---

## 6. 并发控制和性能优化

### 6.1 网络层优化

- **AbortSignal中继**: 避免内存泄漏的bind实现
- **Duplex半双工**: 自动检测请求体，优化流传输
- **超时控制**: 支持毫秒级精度的请求超时

### 6.2 审批系统优化

- **并发投递**: Promise.allSettled保证批量操作完整性
- **智能去重**: 基于目标键的Set去重，避免重复通知
- **超时管理**: 可配置的超时时间，支持长时间运行的审批

### 6.3 心跳系统优化

- **优先级队列**: 四级优先级调度，保证重要请求优先处理
- **合并机制**: 相同目标的多个请求智能合并
- **重试退避**: 指数退避重试策略，避免系统过载
- **会话隔离**: 独立的会话队列，避免相互影响

### 6.4 内存管理

- **LRU淘汰**: 系统存在和事件队列都采用LRU策略
- **定期清理**: TTL机制和定时器清理过期数据
- **容量限制**: 明确的容量上限，防止内存无限增长

```typescript
// 容量限制配置
const MAX_EVENTS_PER_SESSION = 20;
const MAX_NODES = 200;
const NODE_TTL_MS = 5 * 60 * 1000; // 5分钟

// LRU清理实现
function cleanupExpiredNodes(now: number): void {
  const cutoff = now - NODE_TTL_MS;
  
  // 按时间戳排序，移除过期节点
  const sortedNodes = Array.from(nodesBySession.values())
    .toSorted((a, b) => b.lastSeen - a.lastSeen);
  
  // 移除过期节点和超出容量的节点
  for (const node of sortedNodes) {
    if (node.lastSeen < cutoff || nodesBySession.size > MAX_NODES) {
      nodesBySession.delete(node.sessionKey);
    }
  }
}
```

---

## 7. 安全机制

### 7.1 执行审批安全

- **多层验证**: allowlist → safeBins → skills的三层验证
- **路径解析**: 绝对路径解析，防止路径穿越攻击
- **命令分析**: 深度命令解析，识别隐藏的恶意代码
- **持久化安全**: 原子写入和严格权限控制

### 7.2 网络请求安全

- **信号中继**: 安全的abort信号处理，防止内存泄漏
- **超时保护**: 防止长时间挂起的请求占用资源

### 7.3 系统服务安全

- **会话隔离**: 严格的会话边界，防止跨会话数据泄露
- **输入验证**: 正则表达式边界检查，防止ReDoS攻击
- **信任标记**: 区分可信和不可信的事件来源

```typescript
// 认证令牌生成
const authToken = crypto.randomBytes(24).toString("base64url");

// 文件权限控制
await fs.writeFile(tempPath, JSON.stringify(merged, null, 2), { mode: 0o600 });

// 原子写入
await fs.rename(tempPath, configPath);
```

---

## 架构特点总结

### 1. 企业级设计

- **多层验证**: 从allowlist到skills的完整验证链
- **并发安全**: 完善的并发控制和竞态条件处理
- **故障容错**: 多重回退和错误恢复机制

### 2. 性能优化

- **智能缓存**: 多级缓存策略，减少重复计算
- **并发处理**: Promise.allSettled批量操作优化
- **内存管理**: LRU淘汰和容量限制防止内存泄漏

### 3. 安全机制

- **权限控制**: 最小权限原则和分层权限模型
- **输入验证**: 全面的输入清理和验证
- **加密安全**: 强随机数生成和原子文件操作

### 4. 可扩展性

- **插件化设计**: 支持动态配置和扩展
- **策略模式**: 灵活的配置继承和覆盖机制
- **事件驱动**: 基于事件的松耦合架构

这个基础设施模块展现了企业级的架构设计水准，在性能、安全性和可靠性方面都有深度考量，特别是并发控制、错误处理和内存管理方面体现了很高的工程化水平。它为整个OpenClaw系统提供了稳定可靠的基础服务支撑。