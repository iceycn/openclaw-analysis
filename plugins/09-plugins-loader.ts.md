# src/plugins/loader.ts - 插件加载器详细分析

## 🏗️ 系统架构概述

OpenClaw的插件加载器是**插件系统的核心引擎**，通过**多层缓存**、**懒加载**、**边界安全**、**完整状态管理**等设计，实现灵活可靠的插件加载和热更新。

---

## 1. 文件概览

**路径**: `src/plugins/loader.ts` (2214行)
**核心导出**: `loadOpenClawPlugins()`, `loadOpenClawPluginCliRegistry()`, `resolveRuntimePluginRegistry()`, `clearPluginLoaderCache()`

---

## 2. 核心数据结构

### 2.1 CachedPluginState

```typescript
type CachedPluginState = {
  registry: PluginRegistry;
  memoryCapability: ReturnType<typeof getMemoryCapabilityRegistration>;
  agentHarnesses: ReturnType<typeof listRegisteredAgentHarnesses>;
  compactionProviders: ReturnType<typeof listRegisteredCompactionProviders>;
  memoryEmbeddingProviders: ReturnType<typeof listRegisteredMemoryEmbeddingProviders>;
  memoryFlushPlanResolver: ReturnType<typeof getMemoryFlushPlanResolver>;
  memoryPromptBuilder: ReturnType<typeof getMemoryPromptSectionBuilder>;
  memoryPromptSupplements: ReturnType<typeof listMemoryPromptSupplements>;
  memoryRuntime: ReturnType<typeof getMemoryRuntime>;
};
```

### 2.2 PluginLoadOptions

```typescript
export type PluginLoadOptions = {
  config?: OpenClawConfig;
  activationSourceConfig?: OpenClawConfig;
  workspaceDir?: string;
  env?: NodeJS.ProcessEnv;
  logger?: PluginLogger;
  coreGatewayHandlers?: Record<string, GatewayRequestHandler>;
  runtimeOptions?: CreatePluginRuntimeOptions;
  pluginSdkResolution?: PluginSdkResolutionPreference;
  cache?: boolean;
  mode?: "full" | "validate";
  onlyPluginIds?: string[];
  includeSetupOnlyChannelPlugins?: boolean;
  preferSetupRuntimeForChannelPlugins?: boolean;
  activate?: boolean;
  loadModules?: boolean;
  throwOnLoadError?: boolean;
};
```

---

## 3. 插件发现 - discoverOpenClawPlugins()

```typescript
discoverOpenClawPlugins(params: {
  workspaceDir?: string;
  extraPaths: string[];
  cache?: boolean;
  env: NodeJS.ProcessEnv;
})
```

**核心逻辑**:
1. 从 workspaceDir、global 和 stock 根目录扫描插件
2. 使用 loadPaths 配置的额外路径
3. 通过 env 支持自定义环境变量
4. 返回 candidates 候选数组

---

## 4. 插件验证 - validatePluginConfig()

```typescript
function validatePluginConfig(params: {
  schema?: Record<string, unknown>;
  cacheKey?: string;
  value?: unknown;
}): { ok: boolean; value?: Record<string, unknown>; errors?: string[] }
```

**验证流程**:
1. 检查 configSchema 是否存在
2. 使用 validateJsonSchemaValue 验证配置
3. 应用默认值 (applyDefaults: true)
4. 错误时返回结构化错误信息

---

## 5. 插件激活 - activatePlugin()

### 5.1 RegistrationMode 状态机

```typescript
registrationMode = null | "setup-only" | "setup-runtime" | "full"
```

### 5.2 激活流程

| 阶段 | 步骤 | 说明 |
|------|------|------|
| 1 | Memory Slot决策 | resolveMemorySlotDecision确定内存槽位 |
| 2 | API创建 | createApi()创建插件API |
| 3 | Register调用 | 调用插件的register()函数 |
| 4 | Registry激活 | activatePluginRegistry()激活 |

### 5.3 错误回滚

```typescript
try {
  const result = register(api);
} catch (err) {
  restoreRegisteredAgentHarnesses(previousAgentHarnesses);
  restoreRegisteredCompactionProviders(previousCompactionProviders);
  restoreRegisteredMemoryEmbeddingProviders(previousMemoryEmbeddingProviders);
  restoreMemoryPluginState({...});
  recordPluginError({...});
}
```

---

## 6. 动态加载 - createPluginJitiLoader()

### 6.1 方法签名

```typescript
function createPluginJitiLoader(
  options: Pick<PluginLoadOptions, "pluginSdkResolution">
): (modulePath: string) => ReturnType<typeof createJiti>
```

### 6.2 缓存策略

```typescript
// Jiti Loaders 按 cacheKey 缓存
const cacheKey = JSON.stringify({
  tryNative,
  aliasMap: Object.entries(aliasMap).toSorted(...),
});
const cached = jitiLoaders.get(cacheKey);
if (cached) return cached;
```

### 6.3 Windows路径处理

```typescript
function toSafeImportPath(specifier: string): string {
  if (process.platform !== "win32") return specifier;
  // Windows 绝对路径转换为 file:// URL
  if (path.win32.isAbsolute(specifier)) {
    return new URL(`file:///${encodeURI(normalizedSpecifier)}`).href;
  }
  return specifier;
}
```

---

## 7. 依赖解析 - 插件来源优先级

### 7.1 resolveCandidateDuplicateRank()

```typescript
// 优先级顺序（数字越小优先级越高）
const RANK_BY_ORIGIN = {
  "config": 0,      // 用户配置
  "global": 1,      // 全局安装
  "bundled": 2,     // 内置
  "workspace": 3,   // 工作区
};
```

### 7.2 buildProvenanceIndex()

```typescript
// 来源追踪
function buildProvenanceIndex(params: {
  config: OpenClawConfig;
  normalizedLoadPaths: string[];
  env: NodeJS.ProcessEnv;
}): PluginProvenanceIndex
```

---

## 8. 热更新 - registerReload()

```typescript
// 在createPluginRegistry中注册
if (registrationMode === "full") {
  if (definition?.reload) {
    registerReload(record, definition.reload);
  }
}
```

**热更新触发流程**:
1. 插件在 definition 中导出 reload 函数
2. 调用 registerReload(record, reload) 注册
3. 需要热更新时调用 record.reload() 重新加载

---

## 9. 沙箱安全 - openBoundaryFileSync()

```typescript
const opened = openBoundaryFileSync({
  absolutePath: loadSource,
  rootPath: pluginRoot,
  boundaryLabel: "plugin root",
  rejectHardlinks: candidate.origin !== "bundled",
  skipLexicalRootCheck: true,
});
if (!opened.ok) {
  pushPluginLoadError("plugin entry path escapes plugin root...");
  continue;
}
```

**安全检查**:
1. 路径逃逸检查：确保 loadSource 在 pluginRoot 内
2. 硬链接拒绝：非 bundled 插件拒绝硬链接
3. 文件描述符返回：返回安全打开的FD

---

## 10. 错误恢复 - recordPluginError()

```typescript
function recordPluginError(params: {
  logger: PluginLogger;
  registry: PluginRegistry;
  record: PluginRecord;
  seenIds: Map<string, PluginRecord["origin"]>;
  pluginId: string;
  origin: PluginRecord["origin"];
  phase: PluginRecord["failurePhase"];
  error: unknown;
  ...
})
```

**核心逻辑**:
1. 提取错误文本（包括堆栈）
2. 特殊错误处理（如废弃API提示）
3. 更新 record 状态（error, failedAt, failurePhase）
4. 添加到 registry.diagnostics

---

## 11. 缓存机制

### 11.1 buildCacheKey()

```typescript
// 缓存键组成
function buildCacheKey(params: {...}): string {
  // - roots: workspace/global/stock 根路径
  // - plugins: 规范化后的插件配置
  // - installs: 安装记录
  // - activationMetadataKey: SHA-256哈希
  // - scopeKey: 插件范围序列化
  // - runtimeSubagentMode: 子代理模式
}
```

### 11.2 LRU缓存

```typescript
const MAX_PLUGIN_REGISTRY_CACHE_ENTRIES = 128;

function setCachedPluginRegistry(cacheKey: string, state: CachedPluginState): void {
  if (registryCache.has(cacheKey)) registryCache.delete(cacheKey);
  registryCache.set(cacheKey, state);
  // LRU驱逐
  while (registryCache.size > MAX_PLUGIN_REGISTRY_CACHE_ENTRIES) {
    registryCache.delete(registryCache.keys().next().value);
  }
}
```

---

## 12. 主入口 - loadOpenClawPlugins()

```typescript
export function loadOpenClawPlugins(options: PluginLoadOptions = {}): PluginRegistry {
  // 1. 断言验证
  // 2. 解析加载上下文
  // 3. 缓存检查
  // 4. 防重入检查
  // 5. 清理旧状态
  // 6. 创建Jiti Loader
  // 7. 创建运行时工厂
  // 8. 创建懒加载运行时代理
  // 9. 创建注册表
  // 10. 发现插件
  // 11. 加载Manifest注册表
  // 12. 构建Provenance索引
  // 13. 遍历候选插件（验证/加载/注册）
  // 14. 缓存结果
  // 15. 激活注册表
}
```

---

## 13. 核心设计模式

| 模式 | 说明 |
|------|------|
| **Proxy懒加载** | PluginRuntime懒加载，避免过早初始化 |
| **LRU缓存** | 插件注册表缓存，最多128条 |
| **防重入** | 防止并发加载同一cacheKey |
| **边界安全** | openBoundaryFileSync路径检查 |
| **状态快照** | 快照模式下回滚所有注册表 |
| **内存Slot决策** | 内存插件槽位竞争解决 |
| **来源优先级** | config > global > bundled > workspace |

---

## 14. 总结

| 能力 | 说明 |
|------|------|
| **插件发现** | discoverOpenClawPlugins多目录扫描 |
| **插件验证** | validatePluginConfig JSON Schema验证 |
| **动态加载** | createPluginJitiLoader运行时编译 |
| **状态管理** | 多注册表状态维护 |
| **热更新** | registerReload热重载机制 |
| **沙箱安全** | openBoundaryFileSync边界检查 |
| **错误恢复** | recordPluginError+回滚机制 |
| **多级缓存** | LRU缓存最多128条 |