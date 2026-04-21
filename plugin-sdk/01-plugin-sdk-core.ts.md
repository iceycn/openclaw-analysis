# src/plugin-sdk/ - 插件SDK公共合约层详细分析

## 🏗️ 系统架构概述

OpenClaw的plugin-sdk是**第三方/捆绑插件的唯一公共契约入口**，提供频道插件定义、配置辅助、API基准、Facade运行时和SSRF安全策略等核心功能。

---

## 1. 核心模块结构

```
src/plugin-sdk/
├── core.ts                    # 插件SDK核心类型与公共接口
├── channel-config-helpers.ts  # 频道配置辅助逻辑
├── channel-entry-contract.ts  # 频道入口合约
├── api-baseline.ts            # API基准合约
├── facade-runtime.ts          # Facade运行时
├── facade-loader.ts           # Facade加载器
├── ssrf-policy.ts             # SSRF安全策略
├── provider-onboard.ts        # Provider接入流程
├── provider-tools.ts          # Provider工具注册
├── persistent-dedupe.ts       # 持久化去重逻辑
├── facade-activation-check.runtime.ts # Facade激活检查
├── allowlist-config-edit.ts   # 白名单配置编辑
├── reply-payload.ts           # 回复消息载体
├── bluebubbles.ts             # BlueBubbles频道SDK合约
├── direct-dm.ts               # Direct DM频道SDK合约
├── matrix.ts                  # Matrix频道SDK合约
├── webhook-targets.ts         # Webhook目标
├── webhook-request-guards.ts  # Webhook请求守卫
└── windows-spawn.ts           # Windows进程生成
```

---

## 2. 核心类型与接口 (core.ts)

### 2.1 defineChannelPluginEntry

```typescript
export function defineChannelPluginEntry<TPlugin>({
  id, name, description, plugin, configSchema, 
  setRuntime, registerCliMetadata, registerFull 
}: DefineChannelPluginEntryOptions<TPlugin>): DefinedChannelPluginEntry<TPlugin>
```

**功能**：频道插件的规范化入口辅助函数

**核心逻辑**：
1. 如果configSchema是函数则调用执行，否则使用默认空schema
2. 根据api.registrationMode分发到不同的注册路径
3. 在"full"模式下同时调用registerCliMetadata和registerFull

---

### 2.2 defineSetupPluginEntry

```typescript
export function defineSetupPluginEntry<TPlugin>(plugin: TPlugin)
```

**功能**：为仅需要导出{ plugin }的setup入口提供最小化辅助函数

---

### 2.3 createChatChannelPlugin

```typescript
export function createChatChannelPlugin<TResolvedAccount, Probe, Audit>(params: {
  base: ChatChannelPluginBase<TResolvedAccount, Probe, Audit>
  security?: ChannelSecurityAdapter<TResolvedAccount> | ChatChannelSecurityOptions<TResolvedAccount>
  pairing?: ChannelPairingAdapter | ChatChannelPairingOptions
  threading?: ChannelThreadingAdapter | ChatChannelThreadingOptions<TResolvedAccount>
  outbound?: ChannelOutboundAdapter | ChatChannelAttachedOutboundOptions
}): ChannelPlugin<TResolvedAccount, Probe, Audit>
```

**功能**：为聊天风格频道创建完整插件

**适配器处理**：
- resolveChatChannelSecurity() - 处理安全配置（支持内联dm配置）
- resolveChatChannelPairing() - 处理配对配置
- resolveChatChannelThreading() - 处理线程配置（支持多种回复模式）
- resolveChatChannelOutbound() - 处理出站配置

---

### 2.4 createChannelPluginBase

```typescript
export function createChannelPluginBase<TResolvedAccount>(
  params: CreateChannelPluginBaseOptions<TResolvedAccount>
): CreatedChannelPluginBase<TResolvedAccount>
```

**功能**：创建频道插件基础对象

---

### 2.5 频道工具函数

| 函数 | 功能 |
|------|------|
| getChatChannelMeta | 获取指定频道ID的元数据 |
| stripChannelTargetPrefix | 移除目标字符串中的已知provider前缀 |
| stripTargetKindPrefix | 移除通用目标类型前缀 |
| buildChannelOutboundSessionRoute | 构建出站会话路由的有效载荷 |

---

## 3. 频道配置辅助 (channel-config-helpers.ts)

### 3.1 配置权限相关

| 函数 | 功能 |
|------|------|
| resolveChannelConfigWrites | 解析配置写入权限 |
| authorizeConfigWrite | 授权配置写入操作 |
| canBypassConfigWritePolicy | 检查是否可以绕过配置写入策略 |
| formatConfigWriteDeniedMessage | 格式化配置写入被拒绝的消息 |

---

### 3.2 AllowFrom列表处理

| 函数 | 功能 |
|------|------|
| mapAllowFromEntries | 将混合类型的allowlist配置值强制转换为纯字符串 |
| formatTrimmedAllowFromEntries | 规范化用户面向的allowlist条目 |
| resolveOptionalConfigString | 将可空配置标量折叠为修剪后的可选字符串 |

---

### 3.3 适配器构建

```typescript
// createScopedAccountConfigAccessors
// 构建账户作用域的allowlist/default target适配器

// createScopedChannelConfigBase
// 为存储多个命名账户的频道构建通用CRUD/config辅助函数

// createScopedChannelConfigAdapter
// 构建完整的共享配置适配器

// createTopLevelChannelConfigBase
// 为顶级单账户频道构建CRUD/config辅助函数

// createHybridChannelConfigBase
// 为混合频道构建CRUD辅助函数

// createScopedDmSecurityResolver
// 将账户特定的DM安全字段转换为共享运行时策略解析器
```

---

## 4. API基准合约 (api-baseline.ts)

### 4.1 核心类型

```typescript
type PluginSdkApiExportKind = 
  | "class" | "const" | "enum" | "function" 
  | "interface" | "namespace" | "type" | "unknown" | "variable"

type PluginSdkApiExport = {
  declaration: string | null
  exportName: string
  kind: PluginSdkApiExportKind
  source: PluginSdkApiSourceLink | null
}

type PluginSdkApiModule = {
  category: PluginSdkDocCategory
  entrypoint: PluginSdkDocEntrypoint
  exports: PluginSdkApiExport[]
  importSpecifier: string
  source: PluginSdkApiSourceLink
}

type PluginSdkApiBaseline = {
  generatedBy: "scripts/generate-plugin-sdk-api-baseline.ts"
  modules: PluginSdkApiModule[]
}
```

---

### 4.2 renderPluginSdkApiBaseline

```typescript
export async function renderPluginSdkApiBaseline(params?: {
  repoRoot?: string
}): Promise<PluginSdkApiBaselineRender>
```

**功能**：渲染Plugin SDK API基线，生成模块和导出的完整快照

**核心逻辑**：
1. 调用validateMetadata()验证元数据
2. 使用TypeScript Compiler API创建编译上下文
3. 遍历所有入口点，构建每个模块的导出表面
4. 按导入说明符排序模块

---

### 4.3 writePluginSdkApiBaselineStatefile

```typescript
export async function writePluginSdkApiBaselineStatefile(params?: {
  repoRoot?: string
  check?: boolean
  jsonPath?: string
  statefilePath?: string
  hashPath?: string
}): Promise<PluginSdkApiBaselineWriteResult>
```

**功能**：写入plugin SDK API基线状态文件

**核心逻辑**：
1. 渲染基线
2. 计算哈希并与当前哈希比较
3. 如果check为true则仅返回比较结果
4. 否则写入哈希文件、JSON和JSONL文件

---

## 5. Facade运行时 (facade-runtime.ts / facade-loader.ts)

### 5.1 延迟加载

```typescript
// createLazyFacadeObjectValue<T>
// 创建延迟加载的facade对象值（使用Proxy实现懒加载）

// createLazyFacadeArrayValue<T>
// 创建延迟加载的facade数组值
```

---

### 5.2 模块加载

```typescript
// loadFacadeModuleAtLocationSync<T>
// 在指定位置同步加载facade模块
// - 检查缓存
// - 使用openBoundaryFileSync()打开边界文件（安全检查）
// - 使用Jiti动态加载模块
// - 缓存已加载的模块和插件ID

// loadBundledPluginPublicSurfaceModuleSync<T>
// 同步加载bundled插件的公共表面模块

// listImportedBundledPluginFacadeIds
// 列出已导入的bundled插件facade ID

// resetFacadeLoaderStateForTest
// 重置facade加载器的测试状态
```

---

### 5.3 激活检查

```typescript
// canLoadActivatedBundledPluginPublicSurface
// 检查是否可以加载已激活的bundled插件公共表面

// loadActivatedBundledPluginPublicSurfaceModuleSync<T>
// 加载已激活的bundled插件公共表面模块（如果不允许则抛出）

// tryLoadActivatedBundledPluginPublicSurfaceModuleSync<T>
// 尝试加载已激活的bundled插件公共表面模块（不抛错）
```

---

## 6. SSRF安全策略 (ssrf-policy.ts)

### 6.1 私有网络Opt-In

```typescript
// isPrivateNetworkOptInEnabled
// 检查是否启用了私有网络opt-in

// ssrfPolicyFromPrivateNetworkOptIn
// 将私有网络opt-in输入转换为SSRF策略

// ssrfPolicyFromDangerouslyAllowPrivateNetwork
// 从dangerouslyAllowPrivateNetwork布尔值转换为SSRF策略
```

---

### 6.2 遗留配置迁移

```typescript
// hasLegacyFlatAllowPrivateNetworkAlias
// 检查值是否包含遗留的扁平allowPrivateNetwork别名

// migrateLegacyFlatAllowPrivateNetworkAlias
// 将遗留扁平allowPrivateNetwork配置迁移到嵌套network.dangerouslyAllowPrivateNetwork

// createLegacyPrivateNetworkDoctorContract
// 创建遗留私有网络配置修复契约（用于openclaw doctor --fix）
```

---

### 6.3 HTTP URL安全检查

```typescript
// assertHttpUrlTargetsPrivateNetwork
// 断言HTTP URL必须指向受信任的私有/内部主机
// - 仅允许http:协议（HTTPS自动通过）
// - 如果主机名被阻塞（环回/私有），直接返回
// - 检查allowPrivateNetwork权限
// - DNS解析主机并验证所有地址都是私有的
```

---

### 6.4 主机名白名单

```typescript
// normalizeHostnameSuffix
// 规范化主机名后缀

// isHostnameAllowedBySuffixAllowlist
// 检查主机名是否匹配后缀白名单

// normalizeHostnameSuffixAllowlist
// 规范化后缀风格的主机白名单

// isHttpsUrlAllowedByHostnameSuffixAllowlist
// 检查URL是否为HTTPS且主机名匹配规范化后缀白名单

// buildHostnameAllowlistPolicyFromSuffixAllowlist
// 将后缀风格的主机白名单转换为SSRF主机名白名单模式
```

---

## 7. 总结

| 文件 | 主要职责 |
|------|----------|
| core.ts | 插件入口定义、频道插件工厂、路由构建 |
| channel-config-helpers.ts | 配置CRUD、allowlist规范化、DM安全策略 |
| channel-entry-contract.ts | 频道入口合约定义 |
| api-baseline.ts | SDK API基线生成和验证（用于API漂移检测） |
| facade-runtime.ts | Bundled插件公共表面的激活检查和加载 |
| facade-loader.ts | 延迟加载facade、模块缓存、边界文件安全 |
| ssrf-policy.ts | 私有网络opt-in、配置迁移、HTTP URL安全检查 |
| webhook-*.ts | Webhook机制（目标、请求守卫） |
| bluebubbles.ts/direct-dm.ts/matrix.ts | 具体频道SDK合约 |
| windows-spawn.ts | Windows进程生成安全 |
