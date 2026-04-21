# src/realtime-voice/provider-registry.ts - 实时语音Provider注册表详细分析

## 🏗️ 系统架构概述

OpenClaw的实时语音Provider注册表是**实时语音通信的核心入口**，通过**Provider发现**、**ID规范化**、**别名解析**等设计，实现多Provider的统一抽象。

---

## 1. 核心方法 - normalizeRealtimeVoiceProviderId()

### 1.1 方法签名

```typescript
export function normalizeRealtimeVoiceProviderId(
  providerId: string | undefined,
): RealtimeVoiceProviderId | undefined
```

### 1.2 核心逻辑

- 委托给 `normalizeCapabilityProviderId()` 执行底层规范化
- 返回 `RealtimeVoiceProviderId` (string类型别名)

---

## 2. 核心方法 - resolveRealtimeVoiceProviderEntries()

### 2.1 方法签名

```typescript
function resolveRealtimeVoiceProviderEntries(
  cfg?: OpenClawConfig,
): RealtimeVoiceProviderPlugin[]
```

### 2.2 核心逻辑

```typescript
// 调用resolvePluginCapabilityProviders并指定key
const entries = resolvePluginCapabilityProviders({
  key: "realtimeVoiceProviders",
  cfg,
});

// 返回经过以下处理的Provider列表:
// 1. 运行时注册表获取
// 2. 配置兼容性解析(allowlist/enablement/vitest等)
```

---

## 3. 核心方法 - buildProviderMaps()

### 3.1 方法签名

```typescript
function buildProviderMaps(cfg?: OpenClawConfig): {
  canonical: Map<string, RealtimeVoiceProviderPlugin>;
  aliases: Map<string, RealtimeVoiceProviderPlugin>;
}
```

### 3.2 返回结构

| Map | 用途 |
|------|------|
| `canonical` | 存储规范ID → Provider的映射 |
| `aliases` | 存储所有ID/别名 → Provider的映射(合并视图) |

---

## 4. 核心方法 - listRealtimeVoiceProviders()

### 4.1 方法签名

```typescript
export function listRealtimeVoiceProviders(cfg?: OpenClawConfig): RealtimeVoiceProviderPlugin[]
```

### 4.2 核心逻辑

```typescript
// 1. 构建映射
const { canonical } = buildProviderMaps(cfg);

// 2. 提取所有Provider实例
return [...canonical.values()];
```

---

## 5. 核心方法 - getRealtimeVoiceProvider()

### 5.1 方法签名

```typescript
export function getRealtimeVoiceProvider(
  providerId: string | undefined,
  cfg?: OpenClawConfig,
): RealtimeVoiceProviderPlugin | undefined
```

### 5.2 核心逻辑

```typescript
// 1. 规范化Provider ID
const normalized = normalizeRealtimeVoiceProviderId(providerId);
if (!normalized) return undefined;

// 2. 从aliases Map查找
const { aliases } = buildProviderMaps(cfg);
return aliases.get(normalized);
```

---

## 6. 核心方法 - canonicalizeRealtimeVoiceProviderId()

### 6.1 方法签名

```typescript
export function canonicalizeRealtimeVoiceProviderId(
  providerId: string | undefined,
  cfg?: OpenClawConfig,
): RealtimeVoiceProviderId | undefined
```

### 6.2 核心逻辑

```typescript
// 1. 规范化输入ID
const normalized = normalizeRealtimeVoiceProviderId(providerId);
if (!normalized) return undefined;

// 2. 查找Provider获取规范ID
const provider = getRealtimeVoiceProvider(normalized, cfg);
return provider?.id ?? normalized;
```

---

## 7. 架构关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                    Provider Registry Layer                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  normalizeRealtimeVoiceProviderId() ──► ID小写规范化             │
│           │                                                      │
│           ▼                                                      │
│  resolveRealtimeVoiceProviderEntries()                            │
│           │                                                      │
│           ▼                                                      │
│      buildProviderMaps()                                          │
│           │                                                      │
│     ┌────┴────┐                                                  │
│     ▼         ▼                                                  │
│ canonical  aliases                                                │
│   Map        Map                                                 │
│                                                                  │
│  ┌──────────────────────┐  ┌──────────────────────┐         │
│  │listRealtimeVoice     │  │getRealtimeVoice      │         │
│  │Providers()           │  │Provider()            │         │
│  └──────────────────────┘  └──────────────────────┘         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│              Plugin Capability Runtime Layer                      │
│                                                                  │
│  resolvePluginCapabilityProviders({                              │
│    key: "realtimeVoiceProviders",                                │
│  })                                                              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. RealtimeVoiceProviderPlugin类型定义

```typescript
export type RealtimeVoiceProviderPlugin = {
  id: RealtimeVoiceProviderId;          // 唯一标识符
  label: string;                         // 用户可见标签
  aliases?: string[];                    // 可选别名列表
  autoSelectOrder?: number;             // 自动选择优先级
  resolveConfig?: (ctx) => RealtimeVoiceProviderConfig;
  isConfigured: (ctx) => boolean;
  createBridge: (req) => RealtimeVoiceBridge;
};
```

---

## 9. 设计模式总结

| 模式 | 体现 |
|------|------|
| **委托模式** | 多个方法委托给通用实现 |
| **两级回退** | 运行时注册表 → 配置兼容性解析 |
| **惰性求值** | buildProviderMaps()每次调用时重新构建 |
| **只读复制** | listRealtimeVoiceProviders返回新数组 |
| **可选配置** | 所有方法接受cfg?: OpenClawConfig |

---

## 10. 错误处理总结

| 场景 | 处理方式 |
|------|---------|
| Provider ID为undefined | 透传undefined |
| Provider ID格式无效 | 返回undefined |
| Provider不存在 | Map.get()返回undefined |
| 无Provider注册 | 返回空数组或undefined |

---

## 11. 总结

| 能力 | 说明 |
|------|------|
| **Provider发现** | resolveRealtimeVoiceProviderEntries获取所有Provider |
| **ID规范化** | normalizeRealtimeVoiceProviderId统一格式 |
| **别名解析** | buildProviderMaps支持别名查找 |
| **Provider查询** | listRealtimeVoiceProviders列出所有 |
| **Provider获取** | getRealtimeVoiceProvider按ID/别名获取 |
| **ID规范化** | canonicalizeRealtimeVoiceProviderId转换为规范ID |