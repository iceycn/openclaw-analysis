# src/agents/context-runtime-state.ts - 上下文运行时状态详细分析

## 🏗️ 系统架构概述

OpenClaw的上下文运行时状态管理采用**Symbol + globalThis**模式实现跨模块的运行时状态共享，是配置加载和缓存管理的核心基础设施。

---

## 1. 核心类型定义

### 1.1 ContextWindowRuntimeState

```typescript
type ContextWindowRuntimeState = {
  loadPromise: Promise<void> | null;                    // 配置加载promise
  configuredConfig: OpenClawConfig | undefined;       // 已加载的配置对象
  configLoadFailures: number;                          // 配置加载失败次数
  nextConfigLoadAttemptAtMs: number;                   // 下次重试时间戳
  modelsConfigRuntimePromise: Promise<...> | undefined; // 模型配置运行时模块动态导入promise
};
```

---

## 2. 核心组件

### 2.1 CONTEXT_WINDOW_RUNTIME_STATE单例

```typescript
export const CONTEXT_WINDOW_RUNTIME_STATE = (() => { ... })();
```

**核心算法**：
1. 在globalThis上查找/创建CONTEXT_WINDOW_RUNTIME_STATE_KEY属性
2. 首次访问时初始化所有字段为默认值
3. 返回该对象的引用（引用类型，非拷贝）

**状态字段初始化**：

| 字段 | 初始值 | 用途 |
|------|--------|------|
| loadPromise | null | 标记是否正在异步加载配置 |
| configuredConfig | undefined | 缓存已解析的配置对象 |
| configLoadFailures | 0 | 退避计数器 |
| nextConfigLoadAttemptAtMs | 0 | 限流时间戳 |
| modelsConfigRuntimePromise | undefined | 懒加载promise缓存 |

---

## 3. 核心方法

### 3.1 resetContextWindowCacheForTest()

```typescript
export function resetContextWindowCacheForTest(): void
```

**核心逻辑**：将全局状态重置为初始状态，用于测试隔离

**重置的字段**：
```typescript
CONTEXT_WINDOW_RUNTIME_STATE.loadPromise = null;
CONTEXT_WINDOW_RUNTIME_STATE.configuredConfig = undefined;
CONTEXT_WINDOW_RUNTIME_STATE.configLoadFailures = 0;
CONTEXT_WINDOW_RUNTIME_STATE.nextConfigLoadAttemptAtMs = 0;
CONTEXT_WINDOW_RUNTIME_STATE.modelsConfigRuntimePromise = undefined;
MODEL_CONTEXT_TOKEN_CACHE.clear();
```

---

## 4. 与context.ts的协作关系

### 4.1 读取配置

```typescript
// 1. 直接命中缓存
if (CONTEXT_WINDOW_RUNTIME_STATE.configuredConfig) { ... }

// 2. 退避限流检查
if (Date.now() < CONTEXT_WINDOW_RUNTIME_STATE.nextConfigLoadAttemptAtMs) {
  return undefined; // 还在冷却期
}

// 3. 捕获失败并更新退避时间
CONTEXT_WINDOW_RUNTIME_STATE.configLoadFailures += 1;
CONTEXT_WINDOW_RUNTIME_STATE.nextConfigLoadAttemptAtMs = Date.now() + backoffMs;
```

### 4.2 异步加载编排

```typescript
CONTEXT_WINDOW_RUNTIME_STATE.loadPromise = (async () => {
  await (await loadModelsConfigRuntime()).ensureOpenClawModelsJson(cfg);
  // ... 模型发现 ...
})().catch(() => { /* 保持 lookup best-effort */ });
```

---

## 5. 核心技术亮点

### 🏆 **架构设计亮点**

1. **全局单例**：
   - globalThis[Symbol.for(...)]而非模块级变量
   - 跨chunk/模块状态共享

2. **懒加载**：
   - modelsConfigRuntimePromise延迟动态import

3. **退避重试**：
   - configLoadFailures + nextConfigLoadAttemptAtMs指数退避

### ⚡ **性能优化亮点**

1. **最佳effort设计**：
   - 所有加载失败都被catch吞掉
   - 不阻断主流程

2. **引用传递**：
   - 返回对象引用而非拷贝
   - 减少内存分配

### 🛡️ **测试隔离**

1. **显式重置函数**：
   - resetContextWindowCacheForTest()
   - 隔离测试状态

2. **Token缓存清理**：
   - MODEL_CONTEXT_TOKEN_CACHE.clear()
   - 确保完整重置

---

## 6. 总结

| 能力 | 说明 |
|------|------|
| **全局状态** | Symbol + globalThis单例 |
| **配置加载** | loadPromise异步编排 |
| **退避策略** | configLoadFailures计数 |
| **缓存管理** | configuredConfig缓存 |
| **测试隔离** | resetContextWindowCacheForTest() |