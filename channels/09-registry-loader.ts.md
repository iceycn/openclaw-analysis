# src/channels/plugins/registry-loader.ts - 通道注册表加载器详细分析

## 🏗️ 系统架构概述

通道注册表加载器是高阶函数，用于创建通道注册表的延迟加载加载器，实现"按需解析+缓存"机制。

---

## 1. 核心方法

### 1.1 createChannelRegistryLoader - 工厂函数

```typescript
export function createChannelRegistryLoader<TValue>(
  resolveValue: ChannelRegistryValueResolver<TValue>,
): (id: ChannelId) => Promise<TValue | undefined>
```

**参数**：
- resolveValue: 解析器函数，接收PluginChannelRegistration条目

**返回值**：
- 异步加载函数

**设计模式**：Factory Pattern + Closure组合

---

## 2. 内部状态

```typescript
const cache = new Map<ChannelId, TValue>();
let lastRegistry: PluginRegistry | null = null;
```

- cache: 通道ID到解析后值的缓存
- lastRegistry: 上一次解析时使用的注册表引用

---

## 3. 加载函数核心逻辑

### 3.1 注册表变更检测

```typescript
const registry = getActivePluginChannelRegistry();
if (registry !== lastRegistry) {
  cache.clear();
  lastRegistry = registry;
}
```

**变更检测机制**：
- 通过引用相等性比较（!==）判断注册表是否变更
- 变更时清空缓存，强制重新解析

### 3.2 缓存命中检查

```typescript
const cached = cache.get(id);
if (cached) {
  return cached;
}
```

### 3.3 注册表中查找

```typescript
const pluginEntry = registry?.channels.find((entry) => entry.plugin.id === id);
if (!pluginEntry) {
  return undefined;
}
```

### 3.4 值解析与条件缓存

```typescript
const resolved = resolveValue(pluginEntry);
if (resolved) {
  cache.set(id, resolved);
}
return resolved;
```

**注意**：resolved为falsy时**不缓存**，下次调用重新解析

---

## 4. 完整数据流图

```
调用loadChannelPlugin(id)
        │
        ▼
getActivePluginChannelRegistry()  ──获取当前注册表
        │
        ▼
registry !== lastRegistry ?  ──比较引用
  ├── 是 → cache.clear() + 更新lastRegistry
  └── 否 → 使用现有cache
        │
        ▼
cache.get(id) ──命中检查
  ├── 命中 → 直接返回缓存值
  └── 未命中 → 继续
        │
        ▼
registry.channels.find(e => e.plugin.id === id)
  ├── 找到 → resolveValue(pluginEntry)
  │         ├── resolved为truthy → cache.set → return
  │         └── resolved为falsy → 不缓存 → return
  └── 未找到 → return undefined
```

---

## 5. 缓存管理策略

| 维度 | 策略 |
|------|------|
| 缓存存储 | Map<ChannelId, TValue> |
| 失效机制 | 注册表引用变更时清空全部缓存 |
| 生命周期 | 与加载函数实例绑定 |
| 空值处理 | falsy结果不缓存 |
| 线程安全 | 单线程JS环境假设 |

---

## 6. 与runtime.ts的协作

```
registry-loader.ts                          runtime.ts
        │                                        │
        │ getActivePluginChannelRegistry()       │
        └──────────────► ┌──────────────────────┤
                        │ state.channel.registry │
                        │ state.activeRegistry  │
                        └──────────────────────┘
```

---

## 7. 总结

| 能力 | 说明 |
|------|------|
| **工厂模式** | createChannelRegistryLoader创建加载器 |
| **闭包状态** | cache + lastRegistry |
| **变更检测** | 引用相等性比较 |
| **条件缓存** | truthy结果才缓存 |
| **按需加载** | find + resolveValue |