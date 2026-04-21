# src/context-engine/ - 上下文引擎详细分析

## 🏗️ 系统架构概述

OpenClaw的上下文引擎是**AI代理理解对话的核心基础设施**，通过**可插拔架构**、**上下文压缩**、**会话内存管理**等设计，实现智能、高效的对话上下文管理。

---

## 1. 核心接口定义 - ContextEngine

**文件**: `src/context-engine/types.ts`

### 1.1 接口方法一览

```typescript
export interface ContextEngine {
  readonly info: ContextEngineInfo;

  // 初始化
  bootstrap?(params: {
    sessionId: string;
    sessionKey?: string;
    sessionFile: string;
  }): Promise<BootstrapResult>;

  // 维护
  maintain?(params: {
    sessionId: string;
    sessionKey?: string;
    sessionFile: string;
    runtimeContext?: ContextEngineRuntimeContext;
  }): Promise<ContextEngineMaintenanceResult>;

  // 消息摄入
  ingest(params: {
    sessionId: string;
    sessionKey?: string;
    message: AgentMessage;
    isHeartbeat?: boolean;
  }): Promise<IngestResult>;

  // 批量摄入
  ingestBatch?(params: {
    sessionId: string;
    sessionKey?: string;
    messages: AgentMessage[];
    isHeartbeat?: boolean;
  }): Promise<IngestBatchResult>;

  // Turn后处理
  afterTurn?(params: {
    sessionId: string;
    sessionKey?: string;
    sessionFile: string;
    messages: AgentMessage[];
    prePromptMessageCount: number;
    autoCompactionSummary?: string;
    isHeartbeat?: boolean;
    tokenBudget?: number;
    runtimeContext?: ContextEngineRuntimeContext;
  }): Promise<void>;

  // 上下文组装
  assemble(params: {
    sessionId: string;
    sessionKey?: string;
    messages: AgentMessage[];
    tokenBudget?: number;
    availableTools?: Set<string>;
    citationsMode?: MemoryCitationsMode;
    model?: string;
    prompt?: string;
  }): Promise<AssembleResult>;

  // 上下文压缩
  compact(params: {
    sessionId: string;
    sessionKey?: string;
    sessionFile: string;
    tokenBudget?: number;
    force?: boolean;
    currentTokenCount?: number;
    compactionTarget?: "budget" | "threshold";
    customInstructions?: string;
    runtimeContext?: ContextEngineRuntimeContext;
  }): Promise<CompactResult>;

  // 子Agent准备
  prepareSubagentSpawn?(params: {
    parentSessionKey: string;
    childSessionKey: string;
    ttlMs?: number;
  }): Promise<SubagentSpawnPreparation | undefined>;

  // 子Agent结束
  onSubagentEnded?(params: {
    childSessionKey: string;
    reason: SubagentEndReason;
  }): Promise<void>;

  // 清理
  dispose?(): Promise<void>;
}
```

---

## 2. 上下文组装 - assemble()

### 2.1 方法签名

```typescript
assemble(params: {
  sessionId: string;
  sessionKey?: string;
  messages: AgentMessage[];
  tokenBudget?: number;
  availableTools?: Set<string>;
  citationsMode?: MemoryCitationsMode;
  model?: string;
  prompt?: string;
}): Promise<AssembleResult>
```

### 2.2 返回类型

```typescript
export type AssembleResult = {
  messages: AgentMessage[];
  estimatedTokens: number;
  systemPromptAddition?: string;
};
```

### 2.3 Legacy实现

```typescript
async assemble(params): Promise<AssembleResult> {
  return {
    messages: params.messages,
    estimatedTokens: 0,
  };
}
```

**关键点**：Legacy引擎不做任何处理，直接透传消息。

---

## 3. 消息摄入 - ingest()

### 3.1 方法签名

```typescript
ingest(params: {
  sessionId: string;
  sessionKey?: string;
  message: AgentMessage;
  isHeartbeat?: boolean;
}): Promise<IngestResult>
```

### 3.2 返回类型

```typescript
export type IngestResult = {
  ingested: boolean;
};
```

### 3.3 Legacy实现

```typescript
async ingest(_params): Promise<IngestResult> {
  return { ingested: false };
}
```

**关键点**：Legacy引擎是no-op，消息由SessionManager直接持久化。

---

## 4. 上下文压缩 - compact()

### 4.1 方法签名

```typescript
compact(params: {
  sessionId: string;
  sessionKey?: string;
  sessionFile: string;
  tokenBudget?: number;
  force?: boolean;
  currentTokenCount?: number;
  compactionTarget?: "budget" | "threshold";
  customInstructions?: string;
  runtimeContext?: ContextEngineRuntimeContext;
}): Promise<CompactResult>
```

### 4.2 返回类型

```typescript
export type CompactResult = {
  ok: boolean;
  compacted: boolean;
  reason?: string;
  result?: {
    summary?: string;
    firstKeptEntryId?: string;
    tokensBefore: number;
    tokensAfter?: number;
    details?: unknown;
  };
};
```

### 4.3 Legacy实现 - delegateCompactionToRuntime()

```typescript
export async function delegateCompactionToRuntime(params): Promise<CompactResult> {
  const { compactEmbeddedPiSessionDirect } = await loadCompactRuntime();
  
  const runtimeContext = params.runtimeContext as ContextEngineRuntimeContext &
    Partial<RuntimeCompactionParams>;
  
  const result = await compactEmbeddedPiSessionDirect({
    ...runtimeContext,
    sessionId: params.sessionId,
    sessionFile: params.sessionFile,
    tokenBudget: params.tokenBudget,
    currentTokenCount: params.currentTokenCount,
    force: params.force,
    customInstructions: params.customInstructions,
    workspaceDir: runtimeContext.workspaceDir ?? process.cwd(),
  });
  
  return {
    ok: result.ok,
    compacted: result.compacted,
    reason: result.reason,
    result: result.result ? {
      summary: result.result.summary,
      firstKeptEntryId: result.result.firstKeptEntryId,
      tokensBefore: result.result.tokensBefore,
      tokensAfter: result.result.tokensAfter,
      details: result.result.details,
    } : undefined,
  };
}
```

---

## 5. Transcript重写 - rewriteTranscriptEntriesInSessionManager()

**文件**: `src/agents/pi-embedded-runner/transcript-rewrite.ts`

### 5.1 核心算法 - Branch-and-Reappend

```typescript
export function rewriteTranscriptEntriesInSessionManager(params: {
  sessionManager: SessionManagerLike;
  replacements: TranscriptRewriteReplacement[];
}): TranscriptRewriteResult {
  // 1. 构建replacement map
  const replacementsById = new Map(
    params.replacements
      .filter(r => r.entryId.trim().length > 0)
      .map(r => [r.entryId, r.message])
  );

  // 2. 获取当前分支
  const branch = params.sessionManager.getBranch();
  
  // 3. 查找匹配的消息条目
  const matchedIndices: number[] = [];
  for (let index = 0; index < branch.length; index++) {
    const entry = branch[index];
    if (entry.type !== "message") continue;
    const replacement = replacementsById.get(entry.id);
    if (!replacement) continue;
    matchedIndices.push(index);
  }

  // 4. 从第一个匹配条目的parent创建新分支
  if (!firstMatchedEntry.parentId) {
    params.sessionManager.resetLeaf();
  } else {
    params.sessionManager.branch(firstMatchedEntry.parentId);
  }

  // 5. 重新应用从第一个匹配点到分支末尾的所有条目
  const appendMessage = getRawSessionAppendMessage(params.sessionManager);
  for (let index = matchedIndices[0]; index < branch.length; index++) {
    const entry = branch[index];
    const replacement = entry.type === "message" ? replacementsById.get(entry.id) : undefined;
    const newEntryId = replacement === undefined
      ? appendBranchEntry(entry)
      : appendMessage(replacement);
  }

  return { changed: true, bytesFreed, rewrittenEntries: matchedIndices.length };
}
```

### 5.2 核心特性

| 特性 | 说明 |
|------|------|
| **原子性** | 整个重写作为一个事务 |
| **Branch-and-Reappend** | 不是原地修改，而是创建新分支 |
| **字节统计** | `bytesFreed = Σ(max(0, originalBytes - replacementBytes))` |

---

## 6. Legacy上下文引擎 - LegacyContextEngine

**文件**: `src/context-engine/legacy.ts`

### 6.1 类定义

```typescript
export class LegacyContextEngine implements ContextEngine {
  readonly info: ContextEngineInfo = {
    id: "legacy",
    name: "Legacy Context Engine",
    version: "1.0.0",
  };

  async ingest(_params): Promise<IngestResult> {
    return { ingested: false };
  }

  async assemble(params): Promise<AssembleResult> {
    return { messages: params.messages, estimatedTokens: 0 };
  }

  async afterTurn(_params): Promise<void> {}

  async compact(params): Promise<CompactResult> {
    return await delegateCompactionToRuntime(params);
  }

  async dispose(): Promise<void> {}
}
```

---

## 7. SessionKey兼容性 - wrapContextEngineWithSessionCompat()

**文件**: `src/context-engine/registry.ts`

### 7.1 兼容机制

```typescript
function wrapContextEngineWithSessionKeyCompat(engine: ContextEngine): ContextEngine {
  return new Proxy(engine, {
    get(target, property, receiver) {
      if (property === LEGACY_SESSION_KEY_COMPAT) {
        return true;
      }

      const value = Reflect.get(target, property, receiver);
      if (typeof value !== "function") {
        return value;
      }

      // 智能重试：首次失败后剔除不兼容的legacy keys
      return (params: SessionKeyCompatParams) => {
        return invokeWithLegacyCompat(method, params, allowedKeys, {
          onLegacyModeDetected: () => { isLegacy = true; },
          onLegacyKeysDetected: (keys) => { rejectedKeys.add(key); },
          rejectedKeys,
        });
      };
    },
  });
}
```

### 7.2 重试算法

```typescript
async function invokeWithLegacyCompat<TResult, TParams>(
  method, params, allowedKeys, opts
): Promise<TResult> {
  let currentParams = params;
  
  try {
    return await method(currentParams);
  } catch (error) {
    while (true) {
      const rejectedKeys = detectRejectedLegacyCompatKeys(error, availableKeys);
      for (const key of rejectedKeys) {
        activeRejectedKeys.add(key);
      }
      
      currentParams = withoutLegacyCompatKeys(params, activeRejectedKeys);
      
      try {
        return await method(currentParams);
      } catch (retryError) {
        currentError = retryError;
      }
    }
  }
}
```

---

## 8. 引擎注册机制

**文件**: `src/context-engine/registry.ts`

### 8.1 注册函数

```typescript
export function registerContextEngineForOwner(
  id: string,
  factory: ContextEngineFactory,
  owner: string,
  opts?: RegisterContextEngineForOwnerOptions,
): ContextEngineRegistrationResult

export function registerContextEngine(
  id: string,
  factory: ContextEngineFactory,
): ContextEngineRegistrationResult
```

### 8.2 保护机制

- `"legacy"` id 受保护，第三方无法覆盖
- 支持 owner 隔离，core-owned 和 plugin-owned 分开

---

## 9. AgentMessage结构

```typescript
export type AgentMessage = {
  id: string;
  role: "user" | "assistant" | "system" | "tool";
  content: unknown;
  name?: string;
  toolUseId?: string;
  toolName?: string;
  agentId?: string;
  parentId?: string;
  tokenCount?: number;
  cached?: boolean;
  [key: string]: unknown;
};
```

---

## 10. 核心技术亮点

### 🏆 **架构设计亮点**

1. **可插拔架构**：
   - ContextEngine 接口定义生命周期方法
   - 支持多种引擎实现（Legacy/Modern）
   - 引擎注册表支持 owner 隔离

2. **上下文压缩委托**：
   - Legacy 引擎将压缩委托给运行时
   - 保持与现有 PI-Embedded Runner 的兼容性

3. **SessionKey 兼容**：
   - 智能重试机制
   - 自动剔除不兼容的参数

### ⚡ **性能优化亮点**

1. **惰性加载**：
   - `loadCompactRuntime()` 按需加载
   - 避免启动时加载重型模块

2. **Branch-and-Reappend**：
   - 原子性重写
   - 避免原地修改导致的状态不一致

### 🛡️ **错误处理亮点**

1. **严格验证**：
   - EntryId 非空检查
   - ParentId 存在性验证

2. **智能重试**：
   - Legacy 兼容参数自动剔除
   - 避免重复调用导致错误累积

---

## 11. 总结

`context-engine/` 是OpenClaw AI代理理解对话的核心模块，提供了：

| 能力 | 说明 |
|------|------|
| **可插拔架构** | ContextEngine 接口支持多种实现 |
| **上下文组装** | assemble() 在token预算下组装消息 |
| **消息摄入** | ingest() 存储消息到引擎 |
| **上下文压缩** | compact() 减少token使用 |
| **Transcript重写** | Branch-and-Reappend原子重写 |
| **Legacy兼容** | SessionKey参数智能重试 |
| **引擎注册** | 支持owner隔离的安全注册 |