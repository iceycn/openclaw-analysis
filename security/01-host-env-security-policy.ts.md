# 主机环境安全策略系统详细分析

## 🏗️ 系统架构概述

OpenClaw的主机环境安全策略系统是**企业级安全基础设施**的核心组件，通过**策略派生算法**、**环境变量分类**、**运行时清理**等机制，确保AI代理在安全的环境中执行命令。该系统包含**不可变策略对象**、**双重危险检测**、**跨平台代码生成**等高级安全特性。

---

## 1. 策略配置结构 `host-env-security-policy.json`

### 核心配置分类

```json
{
  // 1. 任何场景下完全阻止的密钥（不继承、不允许覆盖）
  "blockedEverywhereKeys": [
    "NODE_OPTIONS", "NODE_PATH", "PYTHONPATH", "PYTHONHOME", "PYTHONBREAKPOINT",
    "GIT_SSL_NO_VERIFY", "GIT_EXEC_PATH", "BASH_ENV", "SHELLOPTS", "IFS",
    "CC", "CXX", "RUSTC_WRAPPER", "CARGO_HOME", "GOPATH"
  ],
  
  // 2. 仅阻止覆盖但允许继承的密钥
  "blockedOverrideOnlyKeys": [
    "HOME", "USER", "SHELL", "PATH", "AWS_*", "AZURE_*", "DATABASE_URL",
    "REDIS_URL", "MONGODB_URI", "SSH_AUTH_SOCK", "KUBECONFIG"
  ],
  
  // 3. 例外：即使在blockedOverrideOnlyKeys中也允许继承后覆盖
  "allowedInheritedOverrideOnlyKeys": [
    "HOME", "HTTP_PROXY", "HTTPS_PROXY", "NO_PROXY", "DOCKER_*", "KUBECONFIG"
  ],
  
  // 4. 阻止任何以前缀开头的密钥
  "blockedPrefixes": ["DYLD_", "LD_", "BASH_FUNC_"],
  
  // 5. 仅阻止覆盖的前缀
  "blockedOverridePrefixes": ["GIT_CONFIG_", "NPM_CONFIG_", "CARGO_REGISTRIES_", "TF_VAR_"]
}
```

### 危险变量分类表

| 类别 | 数量 | 代表变量 | 危险原因 |
|------|------|---------|----------|
| **直接阻止** | ~90个 | `NODE_OPTIONS`, `PYTHONPATH` | 可执行任意代码/导入路径劫持 |
| **覆盖阻止** | ~150个 | `AWS_SECRET_KEY`, `DATABASE_URL` | 凭证泄露/配置篡改 |
| **前缀阻止** | 3个 | `DYLD_`, `LD_` | 动态库注入攻击(macOS/Linux) |
| **覆盖前缀** | 4个 | `GIT_CONFIG_`, `NPM_CONFIG_` | 包管理器配置篡改 |

---

## 2. 核心策略派生算法 `derivePolicyArrays()`

**文件位置**：`src/infra/host-env-security-policy.js`

### 算法详解

```javascript
function derivePolicyArrays(policy) {
  // 1. 收集基础策略数组
  const blockedEverywhereKeys = policy.blockedEverywhereKeys ?? [];
  const blockedOverrideOnlyKeys = policy.blockedOverrideOnlyKeys ?? [];
  const allowedInheritedOverrideOnlyKeys = policy.allowedInheritedOverrideOnlyKeys ?? [];
  
  // 2. 构建允许继承的Set用于快速查找
  const allowedInheritedOverrideOnlyUpper = new Set(
    allowedInheritedOverrideOnlyKeys.map((value) => value.toUpperCase()),
  );
  
  // 3. 派生继承时完全阻止的密钥
  // blockedInheritedKeys = blockedEverywhereKeys + (blockedOverrideOnlyKeys - 允许继承的密钥)
  const blockedInheritedKeys = sortUniqueUppercase([
    ...blockedEverywhereKeys,
    ...blockedOverrideOnlyKeys.filter(
      (value) => !allowedInheritedOverrideOnlyUpper.has(value.toUpperCase()),
    ),
  ]);
  
  // 4. 派生继承时阻止的前缀（默认继承blockedPrefixes）
  const blockedInheritedPrefixes = sortUniqueUppercase(
    policy.blockedInheritedPrefixes ?? blockedPrefixes
  );
  
  return {
    blockedInheritedKeys,    // 继承时危险
    blockedInheritedPrefixes, // 继承时危险前缀
    blockedKeys: sortUniqueUppercase(blockedEverywhereKeys),      // 直接危险
    blockedOverrideKeys: sortUniqueUppercase(blockedOverrideOnlyKeys), // 覆盖危险
    blockedPrefixes: sortUniqueUppercase(blockedPrefixes),          // 直接前缀危险
    blockedOverridePrefixes: sortUniqueUppercase(blockedOverridePrefixes), // 覆盖前缀危险
  };
}
```

### 派生关系图

```
blockedEverywhereKeys ──────────────────────────► blockedKeys (直接阻止)
                    │
                    └─────────────────────────► blockedInheritedKeys (继承时阻止)
                                              ↑
blockedOverrideOnlyKeys ─┐                      │
                       │  filter掉 ─┴─ 允许继承 ─┘
allowedInheritedOverrideOnly ──────────────────────────► (从blockedInheritedKeys中排除)
```

---

## 3. 不可变策略加载 `loadHostEnvSecurityPolicy()`

```javascript
export function loadHostEnvSecurityPolicy(rawPolicy = HOST_ENV_SECURITY_POLICY_JSON) {
  const derived = derivePolicyArrays(rawPolicy);
  
  // 返回深度不可变对象
  return Object.freeze({
    // 原始数组冻结
    blockedEverywhereKeys: Object.freeze(rawPolicy.blockedEverywhereKeys ?? []),
    blockedOverrideOnlyKeys: Object.freeze(rawPolicy.blockedOverrideOnlyKeys ?? []),
    allowedInheritedOverrideOnlyKeys: Object.freeze(
      rawPolicy.allowedInheritedOverrideOnlyKeys ?? [],
    ),
    
    // 派生数组冻结
    blockedInheritedKeys: derived.blockedInheritedKeys,
    blockedInheritedPrefixes: derived.blockedInheritedPrefixes,
    blockedPrefixes: derived.blockedPrefixes,
    blockedOverridePrefixes: derived.blockedOverridePrefixes,
    blockedKeys: derived.blockedKeys,
    blockedOverrideKeys: derived.blockedOverrideKeys,
  });
}
```

**关键设计**：
- **双重冻结**：原始配置 + 派生数组都用 `Object.freeze()` 冻结
- **模块单例**：`export const HOST_ENV_SECURITY_POLICY = loadHostEnvSecurityPolicy()`

---

## 4. 运行时清理函数

### 4.1 环境变量名验证

```javascript
const PORTABLE_ENV_VAR_KEY = /^[A-Za-z_][A-Za-z0-9_]*$/;
const WINDOWS_COMPAT_OVERRIDE_ENV_VAR_KEY = /^[A-Za-z_][A-Za-z0-9_()]*$/;

export function normalizeEnvVarKey(rawKey: string, options?: { portable?: boolean }): string | null {
  const key = rawKey.trim();
  if (!key) { return null; }  // 空字符串拒绝
  if (options?.portable && !PORTABLE_ENV_VAR_KEY.test(key)) { return null; }
  return key;
}
```

### 4.2 三重危险检测

```javascript
// 直接危险检测：blockedKeys + blockedPrefixes
export function isDangerousHostEnvVarName(rawKey: string): boolean {
  const key = normalizeEnvVarKey(rawKey);
  if (!key) return false;
  const upper = key.toUpperCase();
  if (HOST_DANGEROUS_ENV_KEYS.has(upper)) return true;  // 精确匹配
  return HOST_DANGEROUS_ENV_PREFIXES.some((prefix) => upper.startsWith(prefix)); // 前缀匹配
}

// 继承危险检测：blockedInheritedKeys + blockedInheritedPrefixes
export function isDangerousHostInheritedEnvVarName(rawKey: string): boolean { ... }

// 覆盖危险检测：blockedOverrideKeys + blockedOverridePrefixes
export function isDangerousHostEnvOverrideVarName(rawKey: string): boolean { ... }
```

### 4.3 主清理函数 `sanitizeHostExecEnvWithDiagnostics()`

```javascript
export function sanitizeHostExecEnvWithDiagnostics(params?: {
  baseEnv?: Record<string, string | undefined>;
  overrides?: Record<string, string> | null;
  blockPathOverrides?: boolean;
}): HostExecEnvSanitizationResult {
  
  const baseEnv = params?.baseEnv ?? process.env;
  const merged: Record<string, string> = {};
  
  // 第一阶段：过滤继承的环境变量
  for (const [key, value] of listNormalizedEnvEntries(baseEnv)) {
    if (isDangerousHostInheritedEnvVarName(key)) { continue; }  // 危险继承变量丢弃
    merged[key] = value;  // 安全变量进入合并结果
  }
  
  // 第二阶段：应用覆盖
  const overrideResult = sanitizeHostEnvOverridesWithDiagnostics({ ... });
  if (overrideResult.acceptedOverrides) {
    for (const [key, value] of Object.entries(overrideResult.acceptedOverrides)) {
      merged[key] = value;  // 覆盖变量替换继承变量
    }
  }
  
  return {
    env: markOpenClawExecEnv(merged),
    rejectedOverrideBlockedKeys: overrideResult.rejectedOverrideBlockedKeys,
    rejectedOverrideInvalidKeys: overrideResult.rejectedOverrideInvalidKeys,
  };
}
```

**两阶段处理流程**：
```
[Host Environment] ──► [继承过滤] ──► [合并基础环境]
                                         │
                  [Overrides] ──► [覆盖验证] ──┘
                                         │
                                 [最终安全环境]
```

---

## 5. PATH硬阻断机制

```javascript
// PATH永远不允许通过请求覆盖
if (blockPathOverrides && upper === "PATH") {
  rejectedBlocked.push(upper);
  continue;
}
```

**安全价值**：`PATH`是命令解析的安全边界，攻击者通过覆盖PATH可以：
- 替换系统命令为恶意版本
- 劫持动态库加载路径
- 注入伪造的二进制文件

---

## 6. Shell Wrapper白名单

```javascript
// 仅允许以下环境变量通过shell wrapper
const HOST_SHELL_WRAPPER_ALLOWED_OVERRIDE_ENV_KEY_VALUES = [
  "TERM", "LANG", "LC_ALL", "LC_CTYPE", "LC_MESSAGES", 
  "COLORTERM", "NO_COLOR", "FORCE_COLOR"
];
```

**白名单设计**：极窄的允许列表，最小化shell wrapper的暴露面。

---

## 7. 跨平台代码生成

```typescript
// host-env-security.policy-parity.test.ts
it("keeps generated macOS host env policy in sync with shared JSON policy", () => {
  // 解析Swift生成代码中的数组
  const swiftBlockedKeys = parseSwiftStringArray(generatedSource, "static let blockedKeys");
  // 验证与JSON策略一致
  expect(swiftBlockedKeys).toEqual(policy.blockedKeys);
});
```

**同步流程**：
```
host-env-security-policy.json
         │
         ▼ (pnpm generate脚本)
apps/macos/Sources/OpenClaw/HostEnvSecurityPolicy.generated.swift
         │
         ▼
apps/macos/Sources/OpenClaw/HostEnvSanitizer.swift (引用生成的策略)
```

---

## 8. 核心技术亮点

### 🛡️ **安全设计亮点**

1. **不可变策略对象**：
   - `Object.freeze()` + `sortUniqueUppercase` 实现深度不可变
   - 防止运行时策略被篡改

2. **双重危险检测**：
   - 精确匹配 + 前缀匹配
   - 直接危险 + 继承危险 + 覆盖危险

3. **PATH硬阻断**：
   - 即使其他检查通过，PATH覆盖也被拒绝
   - PATH是命令解析的安全边界

4. **大小写不敏感**：
   - 统一 `toUpperCase()` 比较
   - 防止大小写混淆绕过

### ⚡ **性能优化亮点**

1. **Set快速查找**：
   - `HOST_DANGEROUS_ENV_KEYS.has()` O(1)查找
   - 避免数组遍历

2. **前缀树优化**：
   - `HOST_DANGEROUS_ENV_PREFIXES.some()` 有限前缀检查
   - 避免正则表达式开销

3. **诊断返回**：
   - 返回 `rejectedOverrideBlockedKeys`
   - 便于调试和安全审计

### 🔧 **工程化亮点**

1. **策略派生算法**：
   - 单一配置源 → 多个派生策略
   - 避免配置不一致

2. **跨平台代码生成**：
   - JSON → Swift 自动同步
   - 确保macOS原生端与Core策略一致

3. **测试完整性**：
   - 策略parity测试
   - 覆盖所有危险场景

---

## 9. 危险变量速查表

### 直接危险（完全阻止继承+覆盖）

| 类别 | 代表变量 | 危险原因 |
|------|----------|----------|
| **Node.js** | `NODE_OPTIONS`, `NODE_PATH` | 运行时选项篡改/模块劫持 |
| **Python** | `PYTHONPATH`, `PYTHONHOME` | 导入路径劫持 |
| **Git** | `GIT_SSL_NO_VERIFY`, `GIT_EXEC_PATH` | 中间人攻击/命令注入 |
| **Shell** | `BASH_ENV`, `SHELLOPTS`, `IFS` | Shell初始化注入 |
| **编译器** | `CC`, `CXX`, `RUSTC_WRAPPER` | 供应链投毒 |

### 凭证类（仅阻止覆盖，允许继承）

| 类别 | 代表变量 |
|------|----------|
| **AWS** | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` |
| **Azure** | `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET` |
| **数据库** | `DATABASE_URL`, `REDIS_URL`, `MONGODB_URI` |
| **SSH** | `SSH_AUTH_SOCK`, `GIT_SSH_COMMAND` |

---

## 10. 总结

主机环境安全策略系统是**企业级安全基础设施**的典范，展现了：

1. **策略派生架构**：单一配置源派生多个安全策略
2. **不可变安全对象**：防止运行时策略被篡改
3. **三重危险检测**：直接/继承/覆盖的全面防护
4. **PATH硬阻断**：命令解析安全边界保护
5. **跨平台代码生成**：确保多端策略一致性

这是**现代AI系统安全架构**的优秀实践，为构建**企业级安全AI代理**提供了坚实的安全基础。🏆