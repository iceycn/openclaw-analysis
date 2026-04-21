# src/agents/auth-profiles.ts - 认证配置系统详细分析

## 🏗️ 系统架构概述

OpenClaw的认证配置系统是**多Provider认证管理的核心基础设施**，通过**AuthProfile机制**、**Provider别名解析**、**OAuth刷新**等设计，实现安全、灵活的凭证管理。

---

## 1. AuthProfile 类型定义

### 1.1 凭证类型联合

```typescript
export type AuthProfileCredential = ApiKeyCredential | TokenCredential | OAuthCredential;
```

### 1.2 API Key 凭证

```typescript
export type ApiKeyCredential = {
  type: "api_key";
  provider: string;
  key?: string;              // 内联密钥
  keyRef?: SecretRef;        // 密钥引用（通过 SecretRef 解析）
  email?: string;
  displayName?: string;
  metadata?: Record<string, string>; // 提供商特定元数据
};
```

### 1.3 Token 凭证

```typescript
export type TokenCredential = {
  type: "token";
  provider: string;
  token?: string;
  tokenRef?: SecretRef;
  expires?: number;          // 过期时间戳（毫秒）
  email?: string;
  displayName?: string;
};
```

### 1.4 OAuth 凭证

```typescript
export type OAuthCredential = OAuthCredentials & {
  type: "oauth";
  provider: string;
  clientId?: string;
  email?: string;
  displayName?: string;
  managedBy?: ExternalOAuthManager; // "codex-cli" | "minimax-cli"
};

export type OAuthCredentials = {
  access: string;           // Access Token
  refresh: string;          // Refresh Token
  expires: number;          // 过期时间戳
  provider?: OAuthProvider;
  email?: string;
  enterpriseUrl?: string;
  projectId?: string;
  accountId?: string;
};
```

---

## 2. Provider ID 规范化与别名解析

### 2.1 插件认证别名查找参数

```typescript
export type ProviderAuthAliasLookupParams = {
  config?: OpenClawConfig;
  workspaceDir?: string;
  env?: NodeJS.ProcessEnv;
  includeUntrustedWorkspacePlugins?: boolean;
};
```

### 2.2 插件来源优先级

```typescript
const PROVIDER_AUTH_ALIAS_ORIGIN_PRIORITY: Readonly<Record<PluginOrigin, number>> = {
  config: 0,      // 最高：用户在 config 中明确配置的
  bundled: 1,     // 其次：内置插件
  global: 2,      // 全局插件
  workspace: 3,   // 工作区插件（最低）
};
```

### 2.3 resolveProviderIdForAuth()

```typescript
export function resolveProviderIdForAuth(
  provider: string,
  params?: ProviderAuthAliasLookupParams,
): string {
  const normalized = normalizeProviderId(provider); // 转小写、去空格
  if (!normalized) {
    return normalized;
  }
  return resolveProviderAuthAliasMap(params)[normalized] ?? normalized;
}
```

### 2.4 别名映射构建逻辑

**别名映射构建流程**：

```
输入: "openai" 
  ↓
normalizeProviderId("openai") → "openai"
  ↓
resolveProviderAuthAliasMap(config) → { "openai": "openai", "anthropic": "anthropic", ... }
  ↓
aliases["openai"] ?? "openai" → "openai"
  ↓
输出: "openai"
```

---

## 3. AuthProfile 优先级解析

### 3.1 resolveAuthProfileOrder()

```typescript
export function resolveAuthProfileOrder(params: {
  cfg?: OpenClawConfig;
  store: AuthProfileStore;
  provider: string;
  preferredProfile?: string; // 用户显式选择的 profile
}): string[]
```

**核心算法逻辑**：

1. **清理过期冷却**：调用 `clearExpiredCooldowns(store, now)` 重置已过期的错误计数

2. **确定基础顺序**（优先级递减）：
   - `storedOrder`: `store.order[provider]` 存储的用户覆盖顺序
   - `configuredOrder`: `cfg.auth.order` 配置文件中定义的顺序
   - `explicitProfiles`: `cfg.auth.profiles` 中明确列出的 profile
   - `listProfilesForProvider`: 存储中该 provider 的所有 profile

3. **验证每个 Profile 的合格性**：
   ```typescript
   const isValidProfile = (profileId: string): boolean =>
     resolveAuthProfileEligibility({ cfg, store, provider, profileId, now }).eligible;
   ```

4. **轮询排序**（无显式顺序时）：
   ```typescript
   // 按类型偏好（oauth > token > api_key）和最后使用时间（最旧优先）
   const sorted = scored.toSorted((a, b) => {
     if (a.typeScore !== b.typeScore) return a.typeScore - b.typeScore;
     return a.lastUsed - b.lastUsed;
   });
   ```

### 3.2 resolveAuthProfileEligibility()

```typescript
export function resolveAuthProfileEligibility(params: {
  cfg?: OpenClawConfig;
  store: AuthProfileStore;
  provider: string;
  profileId: string;
  now?: number;
}): AuthProfileEligibility
```

**检查步骤**：

| 步骤 | 检查内容 | 失败时 reasonCode |
|------|---------|-------------------|
| 1 | Profile 是否存在于 store 中 | `profile_not_found` |
| 2 | Provider 匹配 | `provider_mismatch` |
| 3 | 配置兼容性 | `mode_incompatible` |
| 4 | 凭证有效性 | `credential_missing` / `credential_expired` |

---

## 4. 密钥引用解析

### 4.1 resolveApiKeyForProfile()

```typescript
export async function resolveApiKeyForProfile(
  params: {
    cfg?: OpenClawConfig;
    store: AuthProfileStore;
    profileId: string;
    agentDir?: string;
  }
): Promise<{ apiKey: string; provider: string; email?: string } | null>
```

**处理流程**：

| 凭证类型 | 处理方式 |
|---------|---------|
| `api_key` | 直接解析 key/keyRef |
| `token` | 检查 expires 状态 |
| `oauth` | 检查 expires，过期则刷新 |

### 4.2 resolveProfileSecretString()

```typescript
async function resolveProfileSecretString(params: {
  profileId: string;
  provider: string;
  value: string | undefined;      // 内联值
  valueRef: unknown;                // SecretRef 引用
  refDefaults: SecretDefaults | undefined;
  configForRefResolution: OpenClawConfig;
  cache: SecretRefResolveCache;
}): Promise<string | undefined>
```

**解析优先级**：
1. 优先检查 `value` 是否是内联 SecretRef（以 `$` 或 `secret://` 开头）
2. 如果 `value` 为空，尝试解析显式 `valueRef`
3. 使用 `resolveSecretRefString` 解析 SecretRef

---

## 5. OAuth 刷新与错误恢复

### 5.1 refreshOAuthTokenWithLock()

**刷新策略**：

| 场景 | 处理方式 |
|------|---------|
| Access Token 未过期 | 直接使用 |
| Access Token 过期 | 尝试刷新 Refresh Token |
| 刷新失败 | 尝试备用 Profile 或主 Agent 凭证 |

### 5.2 WHAM 探测 (OpenAI Codex 特定)

```typescript
export async function probeWhamForCooldown(
  store: AuthProfileStore,
  profileId: string,
): Promise<WhamCooldownProbeResult | null>
```

- 仅对 `openai-codex` provider 的 `rate_limit` / `unknown` 失败触发
- 查询 `https://chatgpt.com/backend-api/wham/usage` 获取使用量数据

---

## 6. 使用统计与冷却管理

### 6.1 markAuthProfileFailure()

```typescript
export async function markAuthProfileFailure(params: {
  store: AuthProfileStore;
  profileId: string;
  reason: AuthProfileFailureReason;
  cfg?: OpenClawConfig;
  agentDir?: string;
  runId?: string;
  modelId?: string;
}): Promise<void>
```

**失败原因优先级**：
```typescript
const FAILURE_REASON_PRIORITY: AuthProfileFailureReason[] = [
  "auth_permanent", "auth", "billing", "format", "model_not_found",
  "overloaded", "timeout", "rate_limit", "unknown"
];
```

### 6.2 冷却时间计算

| 失败原因 | 冷却策略 |
|---------|---------|
| `billing` / `auth_permanent` | 指数退避（10min → 60min），进入 `disabledUntil` |
| 其他 | 固定步进（30s → 1min → 5min），进入 `cooldownUntil` |

---

## 7. Profile 存储管理

### 7.1 存储加载层次

```
loadAuthProfileStore()
    ├── loadPersistedAuthProfileStore()     → 读取 auth-profiles.json
    ├── loadLegacyAuthProfileStore()        → 回退到 legacy auth.json
    └── 合并 OAuth 文件、新建空存储
```

### 7.2 updateAuthProfileStoreWithLock()

```typescript
export async function updateAuthProfileStoreWithLock(params: {
  agentDir?: string;
  updater: (store: AuthProfileStore) => boolean;
}): Promise<AuthProfileStore | null>
```

- 使用文件锁 `withFileLock` 保证并发安全
- 锁定期间从磁盘重新加载，避免覆盖其他进程的更新

---

## 8. 常量定义

```typescript
export const AUTH_STORE_VERSION = 1;

export const CLAUDE_CLI_PROFILE_ID = "anthropic:claude-cli";
export const CODEX_CLI_PROFILE_ID = "openai-codex:codex-cli";
export const OPENAI_CODEX_DEFAULT_PROFILE_ID = "openai-codex:default";
export const MINIMAX_CLI_PROFILE_ID = "minimax-portal:minimax-cli";

export const AUTH_STORE_LOCK_OPTIONS = {
  retries: {
    retries: 10,
    factor: 2,
    minTimeout: 100,
    maxTimeout: 10_000,
    randomize: true,
  },
  stale: 30_000,  // 锁超时 30 秒
} as const;

export const EXTERNAL_CLI_SYNC_TTL_MS = 15 * 60 * 1000;  // 15 分钟
```

---

## 9. 核心技术亮点

### 🏆 **架构设计亮点**

1. **Provider 别名机制**：
   - 通过插件提供自定义别名
   - 来源优先级确保配置优先于插件

2. **多凭证类型支持**：
   - API Key / Token / OAuth 三种凭证
   - 统一的解析接口

3. **冷却机制**：
   - 按失败原因分类处理
   - 指数退避避免频繁重试

### ⚡ **性能优化亮点**

1. **类型偏好排序**：
   - oauth > token > api_key 优先级
   - 最久未用优先（轮询负载均衡）

2. **文件锁优化**：
   - 指数退避重试
   - 随机化避免惊群效应

### 🛡️ **安全机制亮点**

1. **密钥隔离**：
   - 每个 Agent 独立存储
   - 文件锁防止并发写入

2. **过期检查**：
   - Token 过期时间验证
   - OAuth 自动刷新

---

## 10. 总结

`auth-profiles.ts` 是 OpenClaw 多Provider认证的核心模块，提供了：

| 能力 | 说明 |
|------|------|
| **多Provider管理** | OpenAI/Anthropic/Google等统一认证接口 |
| **Provider别名** | 插件自定义认证名称映射 |
| **OAuth刷新** | 自动刷新过期Token |
| **冷却机制** | 按失败原因智能冷却 |
| **多Agent隔离** | 每个Agent独立凭证存储 |
| **文件锁** | 并发安全的存储更新 |