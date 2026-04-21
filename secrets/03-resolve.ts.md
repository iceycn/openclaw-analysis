# src/secrets/resolve.ts - 密钥解析详细分析

## 🏗️ 系统架构概述

密钥解析是OpenClaw安全基础设施的核心模块，负责从不同来源（环境变量、文件、外部命令）安全地解析密钥值，采用Promise缓存、并发限制、多层安全校验等设计。

---

## 1. 核心方法

### 1.1 resolveSecretRefValues - 主入口

```typescript
export async function resolveSecretRefValues(
  refs: SecretRef[],
  options: ResolveSecretRefOptions,
): Promise<Map<string, unknown>>
```

**核心流程**：
```
1. 空值检查
2. resolveResolutionLimits获取限制
3. 去重与验证
   - id不能为空
   - exec类型的ref必须通过isValidExecSecretRefId验证
4. 按source:provider分组
5. runTasksWithConcurrency并发执行
6. 结果合并
```

**关键设计**：
- secretRefKey(ref)作为唯一键避免重复解析
- maxProviderConcurrency=4提供者并发
- maxRefsPerProvider=512每个提供者

### 1.2 resolveSecretRefValue

```typescript
export async function resolveSecretRefValue(
  ref: SecretRef,
  options: ResolveSecretRefOptions,
): Promise<unknown>
```

**特点**：
- 内部调用resolveSecretRefValues（单个ref版本）
- 缓存支持：cache.resolvedByRefKey缓存Promise

### 1.3 resolveSecretRefString

```typescript
export async function resolveSecretRefString(
  ref: SecretRef,
  options: ResolveSecretRefOptions,
): Promise<string>
```

**特点**：
- 底层调用resolveSecretRefValue
- 验证解析结果必须是非空字符串

---

## 2. 提供者解析

### 2.1 resolveProviderRefs - 调度中心

```typescript
async function resolveProviderRefs(params: {...}): Promise<ProviderResolutionOutput>
// 路由逻辑：
// - source === "env" → resolveEnvRefs
// - source === "file" → resolveFileRefs
// - source === "exec" → resolveExecRefs
```

### 2.2 resolveEnvRefs - ENV提供者解析

```typescript
async function resolveEnvRefs(params: {...}): Promise<ProviderResolutionOutput>
// 1. 白名单检查（如果配置了allowlist）
// 2. 从params.env[ref.id]获取值
// 3. 非空验证
// 4. 结果存储
```

### 2.3 resolveFileRefs - FILE提供者解析

```typescript
async function resolveFileRefs(params: {...}): Promise<ProviderResolutionOutput>
// 1. readFileProviderPayload读取文件
// 2. singleValue模式：文件内容作为单一值
// 3. json模式：使用JSON Pointer提取
```

### 2.4 resolveExecRefs - EXEC提供者解析

```typescript
async function resolveExecRefs(params: {...}): Promise<ProviderResolutionOutput>
// 最复杂的解析器
// 1. ID去重
// 2. 命令路径安全验证（assertSecurePath）
// 3. 请求构建
// 4. 进程执行（runExecResolver）
// 5. 结果解析（parseExecValues）
```

---

## 3. 错误处理

### 3.1 错误类体系

```typescript
// 提供者级别失败
export class SecretProviderResolutionError extends Error {
  readonly scope = "provider" as const;
  readonly source: SecretRefSource;
  readonly provider: string;
}

// 单个引用级别失败
export class SecretRefResolutionError extends Error {
  readonly scope = "ref" as const;
  readonly source: SecretRefSource;
  readonly provider: string;
  readonly refId: string;
}
```

### 3.2 类型守卫

```typescript
export function isProviderScopedSecretResolutionError(value: unknown): value is SecretProviderResolutionError
function isSecretResolutionError(value: unknown): value is SecretProviderResolutionError | SecretRefResolutionError
```

---

## 4. 安全特性

### 4.1 assertSecurePath - 路径安全验证

**多层检查**：
1. 绝对路径验证（支持Windows UNC）
2. Symlink处理（默认拒绝）
3. 可信目录检查（白名单）
4. 权限检查（拒绝world-writable/group-writable）
5. Windows ACL验证

### 4.2 文件读取安全

- 超时控制（默认5秒）
- 大小限制（默认1MB）
- 编码处理（自动移除尾部换行符）

### 4.3 进程执行安全

- 无shell执行（shell: false）
- 输出大小限制（默认1MB）
- 无输出超时
- 总超时控制

---

## 5. 配置限制

| 配置项 | 默认值 |
|--------|--------|
| maxProviderConcurrency | 4 |
| maxRefsPerProvider | 512 |
| file.timeoutMs | 5000ms |
| file.maxBytes | 1MB |
| exec.timeoutMs | 5000ms |
| exec.maxOutputBytes | 1MB |

---

## 6. 核心技术亮点

### 🏆 **架构设计亮点**

1. **Promise缓存模式**：
   - resolveSecretRefValue缓存Promise而非值
   - 支持并发请求共享

2. **工厂函数模式**：
   - 错误对象通过工厂函数创建

3. **类型守卫模式**：
   - isProviderScopedSecretResolutionError等

### ⚡ **性能优化亮点**

1. **并发限制**：
   - runTasksWithConcurrency控制并发

2. **分组批量处理**：
   - 按提供者分组减少进程启动开销

### 🛡️ **安全设计亮点**

1. **多层路径校验**：
   - 绝对路径/UNC/Symlink/ACL

2. **权限检查**：
   - 拒绝world-writable/group-writable

---

## 7. 总结

| 能力 | 说明 |
|------|------|
| **三种来源** | env/file/exec |
| **安全校验** | assertSecurePath多层检查 |
| **错误处理** | Provider/Ref两级错误类 |
| **缓存机制** | Promise缓存模式 |
| **并发控制** | maxProviderConcurrency限制 |