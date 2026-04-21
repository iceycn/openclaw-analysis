# src/plugins/install.ts - 插件安装系统详细分析

## 🏗️ 系统架构概述

OpenClaw的插件安装系统是**插件生命周期管理的核心模块**，支持从多种来源（npm、目录、归档文件）安装插件，采用**运行时懒加载**模式将重型依赖延迟到实际安装时才加载。

---

## 1. 核心类型定义

### 1.1 错误码枚举

```typescript
export const PLUGIN_INSTALL_ERROR_CODE = {
  INVALID_NPM_SPEC: "invalid_npm_spec",
  INVALID_MIN_HOST_VERSION: "invalid_min_host_version",
  UNKNOWN_HOST_VERSION: "unknown_host_version",
  INCOMPATIBLE_HOST_VERSION: "incompatible_host_version",
  MISSING_OPENCLAW_EXTENSIONS: "missing_openclaw_extensions",
  EMPTY_OPENCLAW_EXTENSIONS: "empty_openclaw_extensions",
  NPM_PACKAGE_NOT_FOUND: "npm_package_not_found",
  PLUGIN_ID_MISMATCH: "plugin_id_mismatch",
  SECURITY_SCAN_BLOCKED: "security_scan_blocked",
  SECURITY_SCAN_FAILED: "security_scan_failed",
};
```

### 1.2 安装结果类型

```typescript
export type InstallPluginResult =
  | {
      ok: true;
      pluginId: string;
      targetDir: string;
      manifestName?: string;
      version?: string;
      extensions: string[];
      npmResolution?: NpmSpecResolution;
      integrityDrift?: NpmIntegrityDrift;
    }
  | { ok: false; error: string; code?: PluginInstallErrorCode };
```

---

## 2. 运行时懒加载机制

### loadPluginInstallRuntime()

```typescript
(): Promise<typeof import("./install.runtime.js")>

// 使用单例模式 + Promise缓存
// 确保install.runtime.js只会被导入一次
```

---

## 3. 插件ID验证体系

### validatePluginId()

```typescript
(pluginId: string): string | null
```

**验证规则**：
1. 非空检查（trim后必须非空）
2. 反斜杠检查（不允许\路径分隔符）
3. 分段完整性（按/分割后每段必须非空）
4. 路径遍历检查（禁止.或..）
5. 单段情况（无scope插件不能以@开头）
6. 双段情况（scope插件必须恰好两段且第一段以@开头且长度>=2）

### matchesExpectedPluginId()

```typescript
(params: {
  expectedPluginId?: string;
  pluginId: string;
  manifestPluginId?: string;
  npmPluginId: string;
}): boolean
```

**核心算法**：三级匹配策略
1. 无预期ID → 通过
2. 精确匹配预期ID → 通过
3. 向后兼容逻辑（无显式manifest id + unscoped包名匹配）

---

## 4. 安装源解析

### resolvePluginInstallDir()

```typescript
(pluginId: string, extensionsDir?: string): string

// 1. 确定extensions基础目录
// 2. 验证pluginId
// 3. 调用resolveSafeInstallDir生成安全路径
```

### encodePluginInstallDirName()

```typescript
(pluginId: string): string

// 无scope插件 → safeDirName处理
// 有scope插件 → @{hashed_slug}形式
```

### resolveEffectiveInstallMode()

```typescript
(params: {
  runtime: ...;
  requestedMode: "install" | "update";
  targetPath: string;
}): Promise<"install" | "update">

// 请求update但目标不存在 → 自动降级为install
```

---

## 5. 安全扫描体系

### runInstallSourceScan()

```typescript
(params: {
  subject: string;
  scan: () => Promise<InstallSecurityScanResult | undefined>;
}): Promise<... | null>

// 执行扫描回调
// 扫描结果blocked → 构建阻塞结果
// 扫描过程抛异常 → 返回通用失败错误
```

### buildBlockedInstallResult()

```typescript
(params: { blocked: ... }): Extract<InstallPluginResult, { ok: false }>

// 将扫描结果的blocked结构转换为标准错误结果
```

---

## 6. Manifest与Extensions验证

### ensureOpenClawExtensions()

```typescript
(params: { manifest: PackageManifest }):
  | { ok: true; entries: string[] }
  | { ok: false; error: string; code: PluginInstallErrorCode }

// 三种状态处理：
// - missing → MISSING_OPENCLAW_EXTENSIONS
// - empty → EMPTY_OPENCLAW_EXTENSIONS
// - resolved → 返回扩展条目列表
```

---

## 7. 主安装流程

### installPluginFromSourceDir() - 源目录安装入口

```typescript
(params: { sourceDir: string } & PackageInstallCommonParams): Promise<InstallPluginResult>

// 三级检测优先级：
// 1. Native Package检测 → installPluginFromPackageDir
// 2. Bundle检测 → installBundleFromSourceDir
// 3. Package兜底 → installPluginFromPackageDir
```

### installPluginFromPackageDir() - 包目录安装（核心逻辑）

```typescript
(params: { packageDir: string } & PackageInstallCommonParams): Promise<InstallPluginResult>
```

**核心流程**：
```
1. 加载Manifest（验证package.json存在和JSON可解析）
2. Extensions验证（ensureOpenClawExtensions）
3. Plugin ID解析（manifestPluginId > npmPluginId）
4. 最低主机版本检查
   - invalid格式
   - unknown_host_version
   - incompatible_host_version
5. 安全扫描（runInstallSourceScan）
6. 执行安装（installPluginDirectoryIntoExtensions）
   - 复制后验证extensions路径
   - 依赖树扫描
```

### installPluginDirectoryIntoExtensions() - 实际复制操作

```typescript
(params: {
  sourceDir: string;
  pluginId: string;
  // ...
  afterCopy?: (installedDir: string) => Promise<void>;
  afterInstall?: (installedDir: string) => Promise<... | null>;
}): Promise<InstallPluginResult>

// 核心流程：
// 1. 解析目标目录
// 2. 检查目标可用性（install vs update）
// 3. dryRun短路
// 4. 执行实际复制
// 5. 执行afterCopy和afterInstall钩子
```

---

## 8. NPM安装流程

### installPluginFromNpmSpec()

```typescript
(params: {
  spec: string;
  // ...
  expectedIntegrity?: string;
  onIntegrityDrift?: (params: ...) => boolean | Promise<boolean>;
}): Promise<InstallPluginResult>
```

**核心流程**：
```
1. validateRegistryNpmSpec（npm spec格式校验）
2. installFromNpmSpecArchiveWithInstaller
   - 下载npm pack tarball
   - 解压到临时目录
   - 调用installPluginFromArchive
   - 支持integrity drift检测
3. finalizeNpmSpecArchiveInstall（组装最终结果）
```

---

## 9. 便捷入口方法

### installPluginFromPath() - 智能路径入口

```typescript
(params: { path: string } & PackageInstallCommonParams): Promise<InstallPluginResult>

// 自动检测逻辑：
// - 目录 → installPluginFromDir
// - 归档文件 → installPluginFromArchive
// - 单个文件 → installPluginFromFile
```

---

## 10. 核心技术亮点

### 🏆 **架构设计亮点**

1. **运行时懒加载**：
   - install.runtime.js延迟到实际安装时导入
   - 单例模式+Promise缓存

2. **Discriminated Union**：
   - InstallPluginResult通过ok字段区分成功/失败
   - TypeScript可穷尽检查

3. **安全扫描体系**：
   - 安装源扫描
   - 依赖树扫描
   - 双扫描保护

### ⚡ **性能优化亮点**

1. **版本检查优化**：
   - 提前检测版本兼容性
   - 避免无效安装

2. **Integrity Drift检测**：
   - npm包完整性验证
   - 安全敏感场景保护

### 🛡️ **错误处理亮点**

1. **明确的错误码**：
   - 10种具体错误码
   - 便于下游精确处理

2. **向后兼容**：
   - 旧版安装记录兼容
   - unscoped包名匹配

---

## 11. 总结

| 能力 | 说明 |
|------|------|
| **安装来源** | npm/目录/归档文件/单个文件 |
| **ID验证** | 完整的安全验证规则 |
| **版本检查** | 最低主机版本兼容性 |
| **安全扫描** | 安装源+依赖树双扫描 |
| **错误处理** | 10种具体错误码 |
| **向后兼容** | 旧版安装记录兼容 |