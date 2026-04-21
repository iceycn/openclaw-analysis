# src/web-search/ & src/web-fetch/ - Web工具链概述

## 🏗️ 系统架构概述

OpenClaw的web-search和web-fetch模块是**Web内容处理和搜索工具链**，支持网络搜索和网页内容获取。

---

## 1. Web搜索 (src/web-search/)

### 1.1 模块结构

```
src/web-search/
├── runtime.ts          # Web搜索运行时（355行）
├── types.ts            # 类型定义
├── providers.ts        # Provider管理
└── ...
```

---

### 1.2 Web搜索运行时

**核心功能**：
- 网络搜索查询执行
- 多Provider支持
- 搜索结果处理
- 缓存管理

**搜索模式**：
- cached：缓存模式
- live：实时搜索

---

## 2. Web获取 (src/web-fetch/)

### 2.1 模块结构

```
src/web-fetch/
├── runtime.ts          # Web获取运行时（181行）
├── types.ts            # 类型定义
└── ...
```

---

### 2.2 Web获取运行时

**核心功能**：
- 网页内容获取
- HTML解析
- 内容提取
- 格式转换

---

## 3. 集成使用

```typescript
// Web搜索
import { runWebSearch } from "./web-search/runtime.js";
const results = await runWebSearch({ query: "OpenClaw", mode: "live" });

// Web获取
import { runWebFetch } from "./web-fetch/runtime.js";
const content = await runWebFetch({ url: "https://example.com" });
```

---

## 4. 与link-understanding集成

```
用户消息包含链接
    ↓
link-understanding检测链接
    ↓
web-fetch获取页面内容
    ↓
媒体理解处理内容
    ↓
返回给AI模型
```
