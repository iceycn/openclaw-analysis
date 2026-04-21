# src/agents/content-blocks.ts - 内容块处理详细分析

## 🏗️ 系统架构概述

内容块处理是OpenClaw消息处理的简单但关键的模块，负责从内容块数组中提取文本内容。

---

## 1. 核心方法：collectTextContentBlocks

### 1.1 方法签名

```typescript
export function collectTextContentBlocks(content: unknown): string[]
```

### 1.2 参数说明

| 参数 | 类型 | 说明 |
|------|------|------|
| content | unknown | 任意类型的内容数据，通常是内容块数组 |

### 1.3 核心算法

```
1. 类型守卫：检查content是否为数组
2. 遍历数组
3. 跳过null/非对象类型的无效条目
4. 类型断言：{ type?: unknown; text?: unknown }
5. 仅当type === "text"且text为字符串时，推入结果数组
```

---

## 2. 错误处理机制

- 无显式错误抛出
- 通过typeof检查和Array.isArray防护
- 无效条目被静默跳过而非抛出异常

---

## 3. 总结

| 能力 | 说明 |
|------|------|
| **文本提取** | 从内容块数组中提取所有type="text"的text字段 |
| **类型安全** | 类型守卫和断言确保安全访问 |
| **容错处理** | 无效条目静默跳过 |