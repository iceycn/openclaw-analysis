# src/secrets/configure.ts - 密钥配置详细分析

## 🏗️ 系统架构概述

OpenClaw的密钥配置交互式CLI模块，提供完整的密钥提供者（Provider）和密钥引用（Secret Ref）管理，支持env/file/exec三种密钥来源。

---

## 1. 工具辅助函数

### 1.1 isAbsolutePathValue

```typescript
function isAbsolutePathValue(value: string): boolean
// 判断是否为绝对路径
// - path.isAbsolute()标准检测
// - Windows盘符检测（A:/B:）
// - Windows UNC网络路径检测（\\\\server\\share）
```

### 1.2 parseCsv

```typescript
function parseCsv(value: string): string[]
// 逗号分隔字符串解析
// "foo, bar ,baz" → ["foo", "bar", "baz"]
```

### 1.3 parseOptionalPositiveInt

```typescript
function parseOptionalPositiveInt(value: string, max: number): number | undefined
// 解析可选正整数（1到max）
// 空字符串 → undefined
// 非数字 → undefined
```

---

## 2. 配置读写函数

### 2.1 getSecretProviders

```typescript
function getSecretProviders(config: OpenClawConfig): Record<string, SecretProviderConfig>
// 安全访问config.secrets?.providers
```

### 2.2 setSecretProvider

```typescript
function setSecretProvider(
  config: OpenClawConfig,
  providerAlias: string,
  providerConfig: SecretProviderConfig,
): void
// 设置或更新密钥提供者
```

### 2.3 removeSecretProvider

```typescript
function removeSecretProvider(config: OpenClawConfig, providerAlias: string): boolean
// 删除提供者并清理defaults引用
```

---

## 3. Prompt辅助函数

### 3.1 providerHint

```typescript
function providerHint(provider: SecretProviderConfig): string
// 为交互生成简短描述提示
```

### 3.2 toSourceChoices

```typescript
function toSourceChoices(config: OpenClawConfig): Array<{ value: SecretRefSource; label: string }>
// 根据已有配置生成来源选项
```

### 3.3 assertNoCancel

```typescript
function assertNoCancel<T>(value: T | symbol, message: string): T
// 确保用户没有取消prompt
```

### 3.4 validateEnvNameCsv

```typescript
function validateEnvNameCsv(value: string): string | undefined
// 验证环境变量名称CSV格式
// 正则：/^[A-Z][A-Z0-9_]{0,127}$/
```

---

## 4. Prompt交互函数

### 4.1 promptEnvNameCsv

```typescript
async function promptEnvNameCsv(params: {...}): Promise<string[]>
// 提示输入逗号分隔的环境变量名列表
```

### 4.2 promptOptionalPositiveInt

```typescript
async function promptOptionalPositiveInt(params: {...}): Promise<number | undefined>
// 提示输入可选正整数（可留空）
```

### 4.3 promptNewAuthProfileCandidate

```typescript
async function promptNewAuthProfileCandidate(agentId: string): Promise<ConfigureCandidate>
// 引导创建新的auth profile密钥映射候选
```

### 4.4 promptProviderAlias

```typescript
async function promptProviderAlias(params: {...}): Promise<string>
// 提示输入提供者别名（默认default）
```

### 4.5 promptProviderSource

```typescript
async function promptProviderSource(initial?: SecretRefSource): Promise<SecretRefSource>
// 提示选择密钥来源类型（env/file/exec）
```

### 4.6 promptEnvProvider / promptFileProvider / promptExecProvider

```typescript
async function promptEnvProvider(base?): Promise<SecretProviderConfig>
async function promptFileProvider(base?): Promise<SecretProviderConfig>
async function promptExecProvider(base?): Promise<SecretProviderConfig>
// 三种来源类型的交互式配置
```

---

## 5. 核心业务逻辑函数

### 5.1 configureProvidersInteractive

```typescript
async function configureProvidersInteractive(config: OpenClawConfig): Promise<void>
// 交互式循环管理密钥提供者（增删改）
```

**交互循环**：
- add：选择来源→输入别名→填写配置→setSecretProvider
- edit：选择→选择新来源→填写→更新
- remove：选择→确认→removeSecretProvider
- continue：退出

### 5.2 runSecretsConfigureInteractive - 主入口

```typescript
export async function runSecretsConfigureInteractive(params = {}): Promise<SecretsConfigureResult>
```

**核心流程**：
```
1. 前置检查（TTY校验、配置有效性）
2. 克隆配置快照
3. 若未skipProviderSetup → configureProvidersInteractive
4. 收集Provider变更
5. 若非providersOnly → 构建ConfigureCandidates
6. 构建配置计划
7. 执行预检（write:false）
```

---

## 6. 核心技术亮点

### 🏆 **架构设计亮点**

1. **关注点分离**：
   - 工具函数：格式校验
   - 配置函数：状态修改
   - Prompt函数：人机交互
   - 业务函数：流程编排

2. **三种密钥来源**：
   - env：环境变量
   - file：文件
   - exec：外部命令

3. **验证机制**：
   - validateEnvNameCsv环境变量格式
   - isAbsolutePathValue路径校验
   - isSafeExecutableValue可执行文件校验

### ⚡ **性能优化亮点**

1. **快照机制**：
   - 克隆配置快照作为暂存

2. **预检机制**：
   - write:false预检验证

### 🛡️ **安全设计亮点**

1. **路径校验**：
   - isAbsolutePathValue防止相对路径
   - isSafeExecutableValue可执行文件安全

2. **allowlist机制**：
   - env的allowlist过滤
   - exec的trustedDirs信任目录

---

## 7. 总结

| 能力 | 说明 |
|------|------|
| **三种来源** | env/file/exec |
| **交互式配置** | add/edit/remove/continue循环 |
| **验证机制** | 路径/格式/可执行文件 |
| **预检验证** | write:false执行预检 |
| **安全校验** | allowlist/trustedDirs |