# src/channels/plugins/module-loader.ts - 通道模块加载器详细分析

## 🏗️ 系统架构概述

OpenClaw的通道模块加载器是**插件模块动态加载的核心基础设施**，通过**Jiti运行时编译器**、**路径安全校验**、**LRU缓存**等设计，实现安全、高效的TypeScript/JavaScript模块加载。

---

## 1. 核心组件

### 1.1 Jiti加载器工厂 - createModuleLoader()

```typescript
function createModuleLoader() {
  const jitiLoaders = new Map<string, ReturnType<typeof createJiti>>();
  
  return (modulePath: string) => {
    const { tryNative, aliasMap, cacheKey } = resolvePluginLoaderJitiConfig({
      modulePath,
      argv1: process.argv[1],
      moduleUrl: import.meta.url,
      preferBuiltDist: true,
    });
    const cached = jitiLoaders.get(cacheKey);
    if (cached) return cached;
    
    const loader = createJiti(import.meta.url, {
      ...buildPluginLoaderJitiOptions(aliasMap),
      tryNative,
    });
    jitiLoaders.set(cacheKey, loader);
    return loader;
  };
}
```

**核心逻辑**：
- 使用Map缓存已创建的jiti loader实例
- cacheKey通过resolvePluginLoaderJitiConfig生成
- 相同cacheKey的模块路径复用同一个loader

---

## 2. 核心方法

### 2.1 loadModule - 全局模块加载器实例

```typescript
let loadModule = createModuleLoader();

// 单例模式，整个文件生命周期内只创建一个加载器实例
```

### 2.2 isJavaScriptModulePath()

```typescript
export function isJavaScriptModulePath(modulePath: string): boolean
// 判断是否为JavaScript模块路径（.js/.mjs/.cjs）
```

### 2.3 resolveCompiledBundledModulePath()

```typescript
export function resolveCompiledBundledModulePath(modulePath: string): string
// 将dist-runtime路径转换为dist路径
// 实现开发/生产环境透明切换
```

**替换规则**：
```
输入: ".../dist-runtime/some/plugin/index.js"
输出: ".../dist/some/plugin/index.js"（如果存在）

输入: ".../dist/some/plugin/index.js"
输出: ".../dist/some/plugin/index.js"（不变）
```

### 2.4 resolvePluginModuleCandidates()

```typescript
export function resolvePluginModuleCandidates(rootDir: string, specifier: string): string[]
// 生成模块候选路径数组
```

**返回值示例**：
| specifier | 返回数组 |
|-----------|----------|
| ./plugin | ["./plugin", "./plugin.ts", "./plugin.js", "./plugin.mjs", "./plugin.cjs"] |
| ./plugin.ts | ["./plugin.ts"] |

### 2.5 resolveExistingPluginModulePath()

```typescript
export function resolveExistingPluginModulePath(rootDir: string, specifier: string): string
// 返回第一个存在的候选路径
```

---

## 3. 主入口：loadChannelPluginModule()

### 3.1 方法签名

```typescript
export function loadChannelPluginModule(params: {
  modulePath: string;
  rootDir: string;
  boundaryRootDir?: string;
  boundaryLabel?: string;
  shouldTryNativeRequire?: (safePath: string) => boolean;
}): unknown
```

### 3.2 完整加载流程

```
┌─────────────────────────────────────────────────────────────┐
│                 loadChannelPluginModule()                  │
├─────────────────────────────────────────────────────────────┤
│  1. 边界安全校验                                            │
│     openBoundaryFileSync()                                  │
│     - absolutePath: params.modulePath                      │
│     - rootPath: boundaryRootDir ?? rootDir                │
│     - rejectHardlinks: false                               │
│     - skipLexicalRootCheck: true                          │
│                                                             │
│     校验失败 → throw Error                                  │
│     校验成功 → 获取safePath并关闭文件描述符                 │
├─────────────────────────────────────────────────────────────┤
│  2. Windows原生Require降级（仅Windows平台）                 │
│     if (process.platform === "win32" &&                    │
│         shouldTryNativeRequire?.(safePath))                │
│                                                             │
│     尝试nodeRequire(safePath)                               │
│     成功 → 直接返回模块                                     │
│     失败 → 继续执行Jiti加载路径                            │
├─────────────────────────────────────────────────────────────┤
│  3. Jiti运行时加载                                          │
│     loadModule(safePath)(safePath)                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. 错误处理机制

| 阶段 | 失败条件 | 处理方式 |
|------|---------|---------|
| 边界校验 | 模块路径超出插件根目录 | 抛出Error |
| 原生Require | Windows平台require加载失败 | 静默降级到Jiti |
| Jiti加载 | 运行时错误 | 向上传播 |

---

## 5. 核心技术亮点

### 🏆 **架构设计亮点**

1. **Jiti运行时编译**：
   - 支持TypeScript动态导入
   - 缓存loader实例

2. **路径安全校验**：
   - openBoundaryFileSync防止路径遍历
   - 边界根目录限制

3. **跨平台兼容**：
   - Windows反斜杠转换为正斜杠
   - Windows原生Require降级

### ⚡ **性能优化亮点**

1. **LRU缓存**：
   - jitiLoaders Map缓存
   - 相同cacheKey复用loader

2. **优先使用dist**：
   - preferBuiltDist: true
   - 避免重复编译

### 🛡️ **安全设计亮点**

1. **路径遍历防护**：
   - openBoundaryFileSync校验
   - 拒绝越界访问

2. **硬链接控制**：
   - rejectHardlinks: false（允许）
   - skipLexicalRootCheck: true

---

## 6. 总结

| 能力 | 说明 |
|------|------|
| **模块加载** | Jiti运行时TypeScript编译 |
| **路径安全** | 边界校验和路径遍历防护 |
| **缓存机制** | Jiti loader实例缓存 |
| **跨平台** | Windows/macOS/Linux兼容 |
| **降级策略** | Windows原生Require降级 |