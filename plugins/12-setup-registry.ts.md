# plugins/setup-registry - 插件设置注册表详细分析

## 🏗️ 系统架构概述

OpenClaw的插件设置注册表是**插件安装期设置注册和发现的核心模块**，支持Provider/CLI后端/配置迁移/自动启用的注册表解析。

---

## 1. 核心类型定义

### 1.1 四种注册类型

```typescript
type PluginSetupRegistry = {
  providers: SetupProviderEntry[];       // 模型提供者
  cliBackends: SetupCliBackendEntry[];   // CLI后端
  configMigrations: SetupConfigMigrationEntry[]; // 配置迁移
  autoEnableProbes: SetupAutoEnableProbeEntry[];  // 自动启用探测
};
```

### 1.2 Setup API路径解析

```typescript
function resolveSetupApiPath(rootDir: string): string | null
// 查找顺序: setup-api.{js,mjs,cjs,ts,mts,cts}
```

---

## 2. 缓存机制

### 2.1 LRU缓存

```typescript
const setupRegistryCache = new Map<string, PluginSetupRegistry>();
const setupProviderCache = new Map<string, ProviderPlugin | null>();
const setupCliBackendCache = new Map<string, SetupCliBackendEntry | null>();
let setupLookupCacheEntryCap = MAX_SETUP_LOOKUP_CACHE_ENTRIES; // 默认128
```

**LRU驱逐策略**：超过MAX_SETUP_LOOKUP_CACHE_ENTRIES时删除最老条目

---

## 3. 关键函数

### 3.1 核心解析函数

| 函数 | 作用 |
|------|------|
| resolvePluginSetupRegistry() | 解析完整的setup注册表 |
| resolvePluginSetupProvider() | 解析单个ProviderPlugin |
| resolvePluginSetupCliBackend() | 解析单个CliBackendPlugin |
| runPluginConfigMigrations() | 执行配置迁移 |
| resolvePluginSetupAutoEnableReasons() | 获取自动启用原因 |
| clearPluginSetupRegistryCache() | 清除所有缓存 |

### 3.2 失败关闭设计

当多个插件声明相同的provider/backend ID时，系统拒绝解析：

```typescript
// findUniqueSetupManifestOwner返回undefined（而非第一个匹配）
return matches.length === 1 ? matches[0] : undefined;
```

---

## 4. Setup API路径解析

```typescript
function resolveSetupApiPath(rootDir: string): string | null {
  // 查找顺序: setup-api.{js,mjs,cjs,ts,mts,cts}
  // 开发环境优先TypeScript，生产优先JavaScript
}
```

---

## 5. 核心技术亮点

### 🏆 **架构设计亮点**

1. **四种注册类型**：
   - providers（模型提供者）
   - cliBackends（CLI后端）
   - configMigrations（配置迁移）
   - autoEnableProbes（自动启用探测）

2. **失败关闭设计**：
   - 拒绝歧义声明
   - 确保确定性

3. **Setup-only模式**：
   - registrationMode: "setup-only"
   - 确保不执行运行时逻辑

### ⚡ **性能优化亮点**

1. **LRU缓存**：
   - setupRegistryCache
   - setupProviderCache
   - setupCliBackendCache

2. **Jiti懒加载**：
   - getCachedPluginJitiLoader缓存loader实例

### 🛡️ **确定性保证**

1. **Prompt Cache稳定性**：
   - toSorted()确保顺序确定性
   - 符合仓库规则要求

---

## 6. 总结

| 能力 | 说明 |
|------|------|
| **注册类型** | Provider/CLI后端/配置迁移/自动启用 |
| **缓存机制** | LRU驱逐策略 |
| **失败策略** | 失败关闭，拒绝歧义 |
| **Setup模式** | setup-only安装期注册 |
| **确定性** | toSorted()排序保证 |