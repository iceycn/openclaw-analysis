# src/secrets/runtime.ts - 密钥运行时系统详细分析

## 🏗️ 系统架构概述

OpenClaw的密钥运行时系统是**凭证管理的核心基础设施**，通过**快照机制**、**多Agent隔离**、**懒加载模块**等设计，实现安全、高效的密钥生命周期管理。

---

## 1. 核心类型定义

### 1.1 PreparedSecretsRuntimeSnapshot

```typescript
export type PreparedSecretsRuntimeSnapshot = {
  sourceConfig: OpenClawConfig;           // 原始配置（未解析）
  config: OpenClawConfig;                  // 已解析的配置
  authStores: Array<{                      // AuthProfileStore 数组
    agentDir: string;                      // Agent 目录路径
    store: AuthProfileStore;               // 认证配置存储
  }>;
  warnings: SecretResolverWarning[];       // 解析警告列表
  webTools: RuntimeWebToolsMetadata;       // WebTools 元数据
};
```

**含义**：运行时快照的完整数据结构，包含配置、认证存储、Web工具元数据和警告信息。

### 1.2 SecretsRuntimeRefreshContext

```typescript
type SecretsRuntimeRefreshContext = {
  env: Record<string, string | undefined>;           // 环境变量
  explicitAgentDirs: string[] | null;                // 显式指定的 Agent 目录
  loadAuthStore: (agentDir?: string) => AuthProfileStore;  // AuthStore 加载函数
  loadablePluginOrigins: ReadonlyMap<string, PluginOrigin>; // 可加载插件来源
};
```

---

## 2. 模块级变量（状态管理）

```typescript
let activeSnapshot: PreparedSecretsRuntimeSnapshot | null = null;      // 当前活跃快照
let activeRefreshContext: SecretsRuntimeRefreshContext | null = null;  // 当前刷新上下文
const preparedSnapshotRefreshContext = new WeakMap<...>();               // 快照→上下文映射
let runtimeManifestPromise: Promise<...> | null = null;                    // 清单加载 Promise
let runtimePreparePromise: Promise<...> | null = null;                   // 准备加载 Promise
```

---

## 3. 辅助函数详解

### 3.1 loadRuntimeManifestHelpers() - 懒加载单例

```typescript
function loadRuntimeManifestHelpers() {
  runtimeManifestPromise ??= import("./runtime-manifest.runtime.js");
  return runtimeManifestPromise;
}
```

**功能**：延迟加载 `runtime-manifest.runtime.js` 模块

**核心算法**：
- 使用 `??=` 操作符实现单例模式
- 首次调用时触发动态 import，之后返回缓存的 Promise

### 3.2 cloneSnapshot() - 深拷贝快照

```typescript
function cloneSnapshot(snapshot: PreparedSecretsRuntimeSnapshot): PreparedSecretsRuntimeSnapshot {
  return {
    sourceConfig: structuredClone(snapshot.sourceConfig),
    config: structuredClone(snapshot.config),
    authStores: snapshot.authStores.map((entry) => ({
      agentDir: entry.agentDir,
      store: structuredClone(entry.store),
    })),
    warnings: snapshot.warnings.map((warning) => ({ ...warning })),
    webTools: structuredClone(snapshot.webTools),
  };
}
```

**功能**：深拷贝快照对象

**核心算法**：
- 使用 `structuredClone()` 进行深拷贝（处理循环引用）
- `authStores` 单独遍历拷贝以保持结构
- `warnings` 使用浅拷贝

### 3.3 collectCandidateAgentDirs() - 收集Agent目录

```typescript
function collectCandidateAgentDirs(
  config: OpenClawConfig,
  env: NodeJS.ProcessEnv = process.env,
): string[] {
  const dirs = new Set<string>();
  dirs.add(resolveUserPath(resolveOpenClawAgentDir(env), env));
  for (const agentId of listAgentIds(config)) {
    dirs.add(resolveUserPath(resolveAgentDir(config, agentId, env), env));
  }
  return [...dirs];
}
```

**功能**：收集所有可能的 Agent 目录

**核心算法**：
1. 解析默认 Agent 目录
2. 遍历配置中的所有 Agent ID
3. 使用 Set 去重
4. 返回唯一目录列表

### 3.4 mergeSecretsRuntimeEnv() - 合并环境变量

```typescript
function mergeSecretsRuntimeEnv(
  env: NodeJS.ProcessEnv | Record<string, string | undefined> | undefined,
): Record<string, string | undefined> {
  const merged = { ...(env ?? process.env) } as Record<string, string | undefined>;
  for (const key of RUNTIME_PATH_ENV_KEYS) {
    if (merged[key] !== undefined) {
      continue;
    }
    const processValue = process.env[key];
    if (processValue !== undefined) {
      merged[key] = processValue;
    }
  }
  return merged;
}
```

**RUNTIME_PATH_ENV_KEYS 包含**：
```typescript
const RUNTIME_PATH_ENV_KEYS = [
  "HOME", "USERPROFILE", "HOMEDRIVE", "HOMEPATH",
  "OPENCLAW_HOME", "OPENCLAW_STATE_DIR", "OPENCLAW_CONFIG_PATH",
  "OPENCLAW_AGENT_DIR", "PI_CODING_AGENT_DIR", "OPENCLAW_TEST_FAST"
];
```

---

## 4. 核心导出函数详解

### 4.1 prepareSecretsRuntimeSnapshot() - 准备运行时快照

```typescript
export async function prepareSecretsRuntimeSnapshot(params: {
  config: OpenClawConfig;
  env?: NodeJS.ProcessEnv;
  agentDirs?: string[];
  includeAuthStoreRefs?: boolean;
  loadAuthStore?: (agentDir?: string) => AuthProfileStore;
  loadablePluginOrigins?: ReadonlyMap<string, PluginOrigin>;
}): Promise<PreparedSecretsRuntimeSnapshot>
```

**功能**：准备运行时快照（核心初始化方法）

**核心流程**：

| 阶段 | 步骤 | 说明 |
|------|------|------|
| 1 | 加载准备模块 | 异步加载 `runtime-prepare.runtime.js` |
| 2 | 合并环境变量 | 调用 `mergeSecretsRuntimeEnv()` |
| 3 | 克隆配置 | 深拷贝 sourceConfig 和 resolvedConfig |
| 4 | 解析插件来源 | 如果有插件配置则解析 |
| 5 | 创建解析上下文 | 调用 `createResolverContext()` |
| 6 | 收集配置分配 | 调用 `collectConfigAssignments()` |
| 7 | 加载 AuthStore | 遍历候选目录加载每个 Agent 的 AuthProfileStore |
| 8 | 收集 AuthStore 分配 | 调用 `collectAuthStoreAssignments()` |
| 9 | 解析 SecretRef | 调用 `resolveSecretRefValues()` 解析所有引用 |
| 10 | 应用解析结果 | 调用 `applyResolvedAssignments()` |
| 11 | 解析 WebTools | 调用 `resolveRuntimeWebTools()` |
| 12 | 构建快照 | 组装最终快照对象 |
| 13 | 关联刷新上下文 | 存储到 WeakMap 供后续刷新使用 |

### 4.2 activateSecretsRuntimeSnapshot() - 激活快照

```typescript
export function activateSecretsRuntimeSnapshot(snapshot: PreparedSecretsRuntimeSnapshot): void
```

**功能**：激活快照，使其成为当前活跃运行时状态

**核心算法**：

```typescript
export function activateSecretsRuntimeSnapshot(snapshot: PreparedSecretsRuntimeSnapshot): void {
  // 1. 克隆快照（防止外部修改）
  const next = cloneSnapshot(snapshot);
  
  // 2. 获取刷新上下文（优先级：预存 > 当前活跃 > 默认）
  const refreshContext = preparedSnapshotRefreshContext.get(snapshot)
    ?? activeRefreshContext
    ?? defaultContext;
  
  // 3. 设置配置快照
  setRuntimeConfigSnapshot(next.config, next.sourceConfig);
  
  // 4. 替换 AuthProfileStore 快照
  replaceRuntimeAuthProfileStoreSnapshots(next.authStores);
  
  // 5. 更新活跃状态
  activeSnapshot = next;
  activeRefreshContext = cloneRefreshContext(refreshContext);
  
  // 6. 设置 WebTools 元数据
  setActiveRuntimeWebToolsMetadata(next.webTools);
  
  // 7. 设置刷新处理器（用于配置热更新）
  setRuntimeConfigSnapshotRefreshHandler({
    refresh: async ({ sourceConfig }) => {
      const refreshed = await prepareSecretsRuntimeSnapshot({...});
      activateSecretsRuntimeSnapshot(refreshed);
      return true;
    },
  });
}
```

**刷新上下文优先级**：
1. `preparedSnapshotRefreshContext.get(snapshot)` - 快照预存的上下文
2. `activeRefreshContext` - 当前活跃上下文
3. 默认值 - 使用进程环境变量

### 4.3 getActiveSecretsRuntimeSnapshot() - 获取当前快照

```typescript
export function getActiveSecretsRuntimeSnapshot(): PreparedSecretsRuntimeSnapshot | null
```

**功能**：获取当前活跃快照的克隆副本

**设计意图**：
- 返回克隆而非引用，保证内部状态不可被外部修改
- 克隆时保持刷新上下文的关联

---

## 5. 多Agent密钥隔离机制

### 隔离策略

| 层级 | 隔离方式 | 说明 |
|------|----------|------|
| **目录级别** | 每个 Agent 有独立目录 | `agentDir` 参数区分 |
| **存储级别** | 每个 Agent 有独立 AuthProfileStore | `authStores[]` 数组 |
| **配置级别** | Agent 特定配置解析 | `collectCandidateAgentDirs()` |
| **上下文级别** | 刷新上下文独立管理 | `SecretsRuntimeRefreshContext` |

### 工作流程

```
prepareSecretsRuntimeSnapshot()
    │
    ├── collectCandidateAgentDirs() → 收集所有 Agent 目录
    │
    └── for each agentDir
            │
            ├── loadAuthStore(agentDir) → 加载该 Agent 的 AuthProfileStore
            │
            └── collectAuthStoreAssignments() → 收集该 Agent 的密钥分配
```

---

## 6. AuthProfileStore 数据结构

```typescript
export type AuthProfileStore = AuthProfileSecretsStore & AuthProfileState;

// 密钥存储
export type AuthProfileSecretsStore = {
  version: number;
  profiles: Record<string, AuthProfileCredential>;  // profile ID -> 凭证
};

// 凭证类型联合
export type AuthProfileCredential = 
  | ApiKeyCredential      // API Key 类型的凭证
  | TokenCredential       // Token 类型的凭证  
  | OAuthCredential;      // OAuth 类型的凭证

// 凭证状态
export type AuthProfileState = {
  order?: Record<string, string[]>;        // per-agent profile 顺序
  lastGood?: Record<string, string>;         // 最近成功的 profile
  usageStats?: Record<string, ProfileUsageStats>;  // 使用统计
};
```

---

## 7. WebTools 元数据管理

```typescript
let activeRuntimeWebToolsMetadata: RuntimeWebToolsMetadata | null = null;

export function setActiveRuntimeWebToolsMetadata(metadata: RuntimeWebToolsMetadata): void {
  activeRuntimeWebToolsMetadata = structuredClone(metadata);  // 深拷贝
}

export function getActiveRuntimeWebToolsMetadata(): RuntimeWebToolsMetadata | null {
  if (!activeRuntimeWebToolsMetadata) {
    return null;
  }
  return structuredClone(activeRuntimeWebToolsMetadata);  // 返回克隆
}
```

**设计特点**：
- 使用 `structuredClone()` 确保元数据不被外部修改
- 每次获取都返回新克隆

---

## 8. 核心技术亮点

### 🏆 **架构设计亮点**

1. **快照机制**：
   - 使用 `PreparedSecretsRuntimeSnapshot` 保存运行时状态
   - WeakMap 关联刷新上下文
   - 支持配置热更新

2. **多Agent隔离**：
   - 通过独立目录和 AuthProfileStore 实现密钥隔离
   - 统一的刷新上下文管理

3. **懒加载模块**：
   - 通过 `runtime-*.runtime.ts` 文件实现按需加载
   - 单例模式避免重复加载

### ⚡ **性能优化亮点**

1. **structuredClone**：
   - 原生深拷贝，处理循环引用
   - 比 JSON.parse(JSON.stringify()) 更安全

2. **写时复制**：
   - 返回克隆而非引用
   - 保证内部状态不可被外部修改

3. **环境变量缓存**：
   - RUNTIME_PATH_ENV_KEYS 预定义
   - 避免每次重新计算

### 🛡️ **安全机制亮点**

1. **密钥隔离**：
   - 多Agent独立 AuthProfileStore
   - 防止跨会话凭证泄露

2. **配置验证**：
   - SecretRef 解析时验证配置兼容性
   - AuthStore 分配时检查凭证有效性

3. **刷新安全**：
   - 刷新处理器需要显式设置
   - 防止意外的配置覆盖

---

## 9. 总结

`secrets/runtime.ts` 是 OpenClaw 凭证管理的核心模块，提供了：

| 能力 | 说明 |
|------|------|
| **多Agent隔离** | 通过独立目录和 AuthProfileStore 实现密钥隔离 |
| **快照机制** | 使用快照保存运行时状态，支持热更新 |
| **懒加载** | 通过 runtime 模块实现按需加载 |
| **配置刷新** | 支持配置变更时自动刷新运行时状态 |
| **WebTools集成** | 管理 WebSearch/WebFetch 的凭证解析 |
| **错误恢复** | 通过 structuredClone 保证状态一致性 |