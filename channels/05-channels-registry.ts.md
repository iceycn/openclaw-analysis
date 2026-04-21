# src/channels/registry.ts - 通道注册系统详细分析

## 🏗️ 系统架构概述

OpenClaw的通道注册系统是**多通道消息系统的核心基础设施**，通过**插件化架构**、**能力发现机制**、**配置适配器**等设计，实现20+消息平台的统一接入。

---

## 1. 文件结构概览

| 文件 | 职责 |
|------|------|
| `src/plugins/registry.ts` | **核心注册** - registerChannel()实际实现 |
| `src/channels/registry.ts` | **规范化与查询** - ID/别名解析，元数据查询 |
| `src/channels/plugins/message-action-discovery.ts` | **能力发现** - 通道消息能力矩阵 |
| `src/channels/plugins/types.core.ts` | **类型定义** - ChannelCapabilities等核心类型 |
| `src/channels/plugins/types.plugin.ts` | **插件契约** - ChannelPlugin接口定义 |
| `src/channels/plugins/types.adapters.ts` | **适配器定义** - 生命周期、配置、认证适配器 |

---

## 2. 核心注册机制 - registerChannel()

**文件**: `src/plugins/registry.ts:443-503`

### 2.1 方法签名

```typescript
const registerChannel = (
  record: PluginRecord,
  registration: OpenClawPluginChannelRegistration | ChannelPlugin,
  mode: PluginRegistrationMode = "full",
) => { /* ... */ }
```

### 2.2 参数类型

```typescript
type PluginRegistrationMode = "full" | "setup-only";

type OpenClawPluginChannelRegistration = {
  id: ChannelId;
  plugin: ChannelPlugin;
  enabled?: boolean;
  rootDir?: string;
};
```

### 2.3 核心算法流程

```
1. 归一化 registration
   ├── 如果是 OpenClawPluginChannelRegistration，取其 .plugin 字段
   └── 如果是 ChannelPlugin，直接使用

2. 提取通道 ID
   ├── normalizeOptionalString(plugin?.id)
   └── normalizeStringifiedOptionalString(plugin?.id) 作为 fallback

3. 验证 ID 非空
   └── 为空 → pushDiagnostic error, return

4. 检查重复注册 (mode !== "setup-only")
   ├── runtime 重复检查: registry.channels 中是否存在相同 ID
   └── setup 重复检查: registry.channelSetups 中是否存在相同 ID
   └── 任意重复 → pushDiagnostic error, return

5. 记录到 registry.channelSetups (始终)
   └── 保存 pluginId, pluginName, plugin, source, enabled, rootDir

6. 如果 mode === "full"，同时记录到 registry.channels
   └── 这表示该通道已完成运行时激活
```

---

## 3. 通道能力矩阵 - Capability Discovery

**文件**: `src/channels/plugins/message-capabilities.ts`

### 3.1 能力定义

```typescript
export const CHANNEL_MESSAGE_CAPABILITIES = [
  "interactive",
  "buttons",
  "cards",
  "components",
  "blocks",
] as const;

export type ChannelMessageCapability = (typeof CHANNEL_MESSAGE_CAPABILITIES)[number];
```

### 3.2 能力发现函数

| 函数 | 返回值 | 说明 |
|------|--------|------|
| `listChannelMessageCapabilities(cfg)` | `ChannelMessageCapability[]` | 所有已注册通道的能力 |
| `listChannelMessageCapabilitiesForChannel(params)` | `ChannelMessageCapability[]` | 特定通道的能力 |
| `channelSupportsMessageCapability(cfg, capability)` | `boolean` | 检查全局是否支持某能力 |
| `channelSupportsMessageCapabilityForChannel(params, capability)` | `boolean` | 检查特定通道是否支持 |

### 3.3 完整能力类型

```typescript
export type ChannelCapabilities = {
  chatTypes: Array<ChatType | "thread">;
  polls?: boolean;
  reactions?: boolean;
  edit?: boolean;
  unsend?: boolean;
  reply?: boolean;
  effects?: boolean;
  groupManagement?: boolean;
  threads?: boolean;
  media?: boolean;
  nativeCommands?: boolean;
  blockStreaming?: boolean;
};
```

---

## 4. 通道配置架构

**文件**: `src/channels/plugins/types.plugin.ts`

### 4.1 ChannelPlugin结构

```typescript
export type ChannelPlugin<ResolvedAccount, Probe, Audit> = {
  id: ChannelId;
  meta: ChannelMeta;
  capabilities: ChannelCapabilities;
  defaults?: { queue?: { debounceMs?: number } };
  reload?: { configPrefixes: string[]; noopPrefixes?: string[] };
  config: ChannelConfigAdapter<ResolvedAccount>;
  configSchema?: ChannelConfigSchema;
  setup?: ChannelSetupAdapter;
  auth?: ChannelAuthAdapter;
  // ... 更多适配器
};
```

### 4.2 配置适配器

```typescript
export interface ChannelConfigAdapter<ResolvedAccount> {
  readAccountConfig(channel: string, accountId: string): Promise<ResolvedAccount>;
  writeAccountConfig(channel: string, accountId: string, config: unknown): Promise<void>;
  deleteAccountConfig(channel: string, accountId: string): Promise<void>;
  listAccountIds(channel: string): Promise<string[]>;
}
```

---

## 5. 通道生命周期

**文件**: `src/channels/plugins/types.adapters.ts`

### 5.1 生命周期接口

```typescript
export interface ChannelLifecycleAdapter {
  start?: (ctx: ChannelLifecycleContext) => Promise<void>;
  stop?: (ctx: ChannelLifecycleContext) => Promise<void>;
  restart?: (ctx: ChannelLifecycleContext) => Promise<void>;
  onHealthStateChange?: (ctx: ChannelLifecycleContext & { prev: string; next: string }) => void;
}
```

### 5.2 通道状态快照

```typescript
export type ChannelAccountSnapshot = {
  accountId: string;
  name?: string;
  enabled?: boolean;
  configured?: boolean;
  linked?: boolean;
  running?: boolean;
  connected?: boolean;
  restartPending?: boolean;
  reconnectAttempts?: number;
  lastConnectedAt?: number | null;
  lastDisconnect?: string | { at: number; status?: number; error?: string; loggedOut?: boolean } | null;
  lastMessageAt?: number | null;
  lastEventAt?: number | null;
  lastError?: string | null;
  healthState?: string;
};
```

---

## 6. 通道ID规范化

**文件**: `src/channels/registry.ts`

### 6.1 normalizeChannelId()

```typescript
export function normalizeChannelId(raw?: string | null): ChatChannelId | null
```

将输入规范化为内置聊天通道ID（telegram, discord, slack等）。

### 6.2 normalizeAnyChannelId()

```typescript
export function normalizeAnyChannelId(raw?: string | null): ChannelId | null
```

将输入规范化为**任意已注册通道**的ID（包括第三方插件通道）。

**算法**：
```
1. 空白检查: key = normalizeOptionalLowercaseString(raw)
2. 为空 → return null
3. findRegisteredChannelPluginEntry(key) 查找匹配项
   ├── 精确匹配 plugin.id
   └── 或匹配 plugin.meta.aliases 中的任意别名
4. 找到 → return plugin.id
5. 未找到 → return null
```

### 6.3 辅助查询函数

| 函数 | 返回值 | 说明 |
|------|--------|------|
| `listRegisteredChannelPluginIds()` | `ChannelId[]` | 所有已注册通道ID |
| `listRegisteredChannelPluginAliases()` | `string[]` | 所有通道别名 |
| `getRegisteredChannelPluginMeta(id)` | `ChannelMeta \| null` | 通道元数据 |
| `findRegisteredChannelPluginEntry(normalizedKey)` | `PluginRecord \| null` | 完整插件条目 |
| `findRegisteredChannelPluginEntryById(id)` | `PluginRecord \| null` | 按ID查找插件条目 |

---

## 7. 格式化函数

### 7.1 formatChannelPrimerLine()

```typescript
export function formatChannelPrimerLine(meta: ChannelMeta): string
// 格式: "{label}: {blurb}"
// 示例: "Discord: Connect your Discord server"
```

### 7.2 formatChannelSelectionLine()

```typescript
export function formatChannelSelectionLine(meta: ChannelMeta, docsLink?: string | null): string
// 格式: "{label} — {blurb} {docsPrefix} {docsLink}{extras}"
// 示例: "Discord — Connect your Discord server Docs: https://docs.openclaw.ai/channels/discord"
```

---

## 8. 诊断机制

### 8.1 pushDiagnostic()

```typescript
function pushDiagnostic(
  level: "error" | "warn" | "info",
  pluginId: string,
  source: string,
  message: string,
): void
```

### 8.2 错误级别

| 级别 | 说明 |
|------|------|
| `error` | 阻止注册 |
| `warn` | 警告但继续 |
| `info` | 信息性消息 |

---

## 9. 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│                     Plugin Loader                            │
│              (src/plugins/loader.ts)                          │
└─────────────────┬───────────────────────────────────────────┘
                  │ calls registerChannel()
                  ▼
┌─────────────────────────────────────────────────────────────┐
│               Plugin Registry                               │
│          (src/plugins/registry.ts)                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  registry.channels[]    - 运行时激活的通道          │   │
│  │  registry.channelSetups[] - 已注册的通道设置          │   │
│  │  registry.diagnostics[]  - 诊断信息                  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────┬───────────────────────────────────────────┘
                  │ queries
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              Channel Registry (轻量查询层)                   │
│         (src/channels/registry.ts)                           │
│  - normalizeChannelId()     通道 ID 规范化                  │
│  - normalizeAnyChannelId()  任意通道 ID 规范化              │
│  - listRegisteredChannelPluginIds()                         │
│  - formatChannelSelectionLine()                              │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│         Capability Discovery (能力发现)                      │
│  (src/channels/plugins/message-action-discovery.ts)           │
│  - listChannelMessageCapabilities()                          │
│  - channelSupportsMessageCapability()                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 10. 设计原则

1. **注册与查询分离**：
   - `registry.ts` 避免直接导入通道插件实现
   - 防止过早加载

2. **能力发现插件化**：
   - 各通道通过 `ChannelMessageActionAdapter.describeMessageTool()` 暴露能力

3. **诊断收集**：
   - 所有注册问题通过 `pushDiagnostic()` 统一收集
   - 不抛出异常

4. **双重注册**：
   - `channelSetups` 始终记录
   - `channels` 仅在 `mode="full"` 时记录

---

## 11. 总结

通道注册系统是OpenClaw多通道消息系统的核心模块，提供了：

| 能力 | 说明 |
|------|------|
| **通道注册** | registerChannel()统一注册所有通道 |
| **ID规范化** | normalizeChannelId()支持别名解析 |
| **能力矩阵** | Capability Discovery发现通道能力 |
| **配置适配** | ChannelConfigAdapter标准化配置读写 |
| **生命周期** | ChannelLifecycleAdapter统一生命周期管理 |
| **诊断收集** | pushDiagnostic()统一错误处理 |
| **双重注册** | channelSetups + channels分层注册 |