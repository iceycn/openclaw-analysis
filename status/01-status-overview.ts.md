# src/status/ - 状态管理概述

## 🏗️ 系统架构概述

OpenClaw的status模块是**运行时状态消息管理**，负责Agent运行中的状态展示和队列管理。

---

## 1. 模块结构概览

```
src/status/
├── status-text.ts          # 状态文本渲染（335行核心）
├── status-queue.ts         # 状态队列管理
├── fallback-notice-state.ts # 降级通知状态
└── ...
```

---

## 2. 状态文本渲染 (status-text.ts)

### 2.1 核心功能

**功能**：格式化运行时状态消息

**处理内容**：
- Agent运行状态
- 任务进度
- 错误信息
- 降级通知
- 性能指标

---

## 3. 降级通知状态 (fallback-notice-state.ts)

### 3.1 核心功能

**功能**：管理模型降级通知状态

**降级场景**：
- 主模型故障
- 自动切换到fallback模型
- 通知用户降级情况

---

## 4. 与媒体生成集成

```typescript
buildMediaGenerationNormalizationMetadata({
  normalization: sanitized.normalization,
})
```

---

## 5. 设计亮点

| 特性 | 实现 | 说明 |
|------|------|------|
| **状态格式化** | status-text.ts | 清晰的状态展示 |
| **降级通知** | fallback-notice-state.ts | 透明的降级告知 |
| **队列管理** | status-queue.ts | 有序状态更新 |
