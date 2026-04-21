# src/agents/plugin-tool-delivery-defaults.ts - 工具投递策略详细分析

## 🏗️ 系统架构概述

OpenClaw的工具投递策略是**工具投递策略的占位符/扩展点**，负责根据投递上下文动态调整工具列表。

---

## 1. 核心方法：applyPluginToolDeliveryDefaults

### 1.1 方法签名

```typescript
function applyPluginToolDeliveryDefaults(params: {
  tools: AnyAgentTool[];
  deliveryContext?: DeliveryContext;
}): AnyAgentTool[]
```

### 1.2 参数说明

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| params.tools | AnyAgentTool[] | ✅ | 待处理的工具数组 |
| params.deliveryContext | DeliveryContext | ❌ | 投递上下文（当前未使用） |

### 1.3 当前实现状态

```typescript
export function applyPluginToolDeliveryDefaults(params: {
  tools: AnyAgentTool[];
  deliveryContext?: DeliveryContext;
}): AnyAgentTool[] {
  void params.deliveryContext;
  return params.tools;
}
```

**当前实现**：
- `void params.deliveryContext` - 显式丢弃参数（no-op语句）
- 直接返回原工具数组

---

## 2. 架构意义

该文件是**工具投递策略的占位符/扩展点**：

**设计意图**：根据DeliveryContext（投递上下文）动态调整工具列表

**可能的扩展方向**：
1. 基于用户Profile过滤可用工具
2. 根据渠道（channel）限制工具暴露
3. 基于会话状态动态启用/禁用工具
4. 工具优先级排序

---

## 3. 与其他模块的关系

```
DeliveryContext (投递上下文)
    ↓
applyPluginToolDeliveryDefaults (策略应用)
    ↓
AnyAgentTool[] (最终工具列表)
    ↓
Agent运行时使用
```

---

## 4. 总结

| 能力 | 说明 |
|------|------|
| **当前状态** | 存根实现（stub） |
| **策略扩展** | 待实现的投递策略扩展点 |
| **参数** | tools工具数组，deliveryContext投递上下文 |
| **返回值** | 处理后的工具数组 |