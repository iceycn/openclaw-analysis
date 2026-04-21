# src/agents/tool-catalog.ts - 工具目录系统详细分析

## 🏗️ 系统架构概述

OpenClaw的工具目录系统是**AI工具管理的核心基础设施**，通过**静态注册表**、**策略模式**、**分组索引**等设计，实现32+核心工具的统一管理。

---

## 1. 核心类型定义

### 1.1 ToolProfileId - 工具配置档

```typescript
export type ToolProfileId = "minimal" | "coding" | "messaging" | "full";
```

| 值 | 含义 | 使用场景 |
|---|---|---|
| minimal | 最小配置 | 仅基础会话状态工具 |
| coding | 编码配置 | 完整开发工具集 |
| messaging | 消息配置 | 消息发送和会话管理 |
| full | 完整配置 | 无限制 |

### 1.2 ToolProfilePolicy - 工具过滤策略

```typescript
type ToolProfilePolicy = {
  allow?: string[];
  deny?: string[];
};
```

### 1.3 CoreToolSection - 工具分组

```typescript
type CoreToolSection = {
  id: string;
  label: string;
  tools: Array<{
    id: string;
    label: string;
    description: string;
  }>;
};
```

---

## 2. 工具分组顺序

```typescript
const CORE_TOOL_SECTION_ORDER = [
  { id: "fs", label: "Files" },
  { id: "runtime", label: "Runtime" },
  { id: "web", label: "Web" },
  { id: "memory", label: "Memory" },
  { id: "sessions", label: "Sessions" },
  { id: "ui", label: "UI" },
  { id: "messaging", label: "Messaging" },
  { id: "automation", label: "Automation" },
  { id: "nodes", label: "Nodes" },
  { id: "agents", label: "Agents" },
  { id: "media", label: "Media" },
];
```

---

## 3. 核心方法

### 3.1 listCoreToolIdsForProfile()

```typescript
function listCoreToolIdsForProfile(profile: ToolProfileId): string[]
// 根据配置档筛选工具ID列表
```

### 3.2 buildCoreToolGroupMap()

```typescript
function buildCoreToolGroupMap(): Record<string, string[]>
// 构建工具分组映射表
```

**返回结构**：
```typescript
{
  "group:openclaw": [...精选工具],
  "group:fs": ["read", "write", "edit", "apply_patch"],
  "group:runtime": ["exec", "process", "code_execution"],
  // ...
}
```

### 3.3 resolveCoreToolProfilePolicy()

```typescript
export function resolveCoreToolProfilePolicy(profile?: string): ToolProfilePolicy | undefined
// 解析配置档对应的工具过滤策略
```

### 3.4 listCoreToolSections()

```typescript
export function listCoreToolSections(): CoreToolSection[]
// 获取所有工具分组的列表
```

### 3.5 resolveCoreToolProfiles()

```typescript
export function resolveCoreToolProfiles(toolId: string): ToolProfileId[]
// 查询指定工具支持的所有配置档
```

### 3.6 isKnownCoreToolId()

```typescript
export function isKnownCoreToolId(toolId: string): boolean
// 检查工具ID是否为已知的核心工具
```

---

## 4. 工具分组统计

| 分组 | 工具数 | 示例工具 |
|---|---|---|
| fs | 4 | read, write, edit, apply_patch |
| runtime | 3 | exec, process, code_execution |
| web | 3 | web_search, web_fetch, x_search |
| memory | 2 | memory_search, memory_get |
| sessions | 7 | sessions_list, sessions_send, sessions_spawn |
| ui | 2 | browser, canvas |
| messaging | 1 | message |
| automation | 2 | cron, gateway |
| nodes | 1 | nodes |
| agents | 2 | agents_list, update_plan |
| media | 5 | image, image_generate, music_generate, video_generate, tts |

---

## 5. 核心技术亮点

### 🏆 **架构设计亮点**

1. **静态注册表模式**：
   - 工具定义以常量形式存在
   - 初始化时构建索引
   - 查询效率高

2. **策略模式**：
   - ToolProfilePolicy支持allow/deny两种过滤语义

3. **防御性复制**：
   - 防止外部修改导出数据

### ⚡ **性能优化亮点**

1. **Map索引**：
   - CORE_TOOL_BY_ID提供O(1)查询

2. **分组排序**：
   - CORE_TOOL_SECTION_ORDER保证展示顺序一致

---

## 6. 总结

| 能力 | 说明 |
|------|------|
| **工具注册** | 32+核心工具静态定义 |
| **配置档** | minimal/coding/messaging/full四种配置 |
| **分组管理** | 11个工具分组 |
| **策略过滤** | allow/deny白名单/黑名单 |
| **工具发现** | isKnownCoreToolId O(1)查询 |