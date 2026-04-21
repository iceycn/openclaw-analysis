# src/tasks/task-executor.ts - 任务执行器详细分析

## 🏗️ 系统架构概述

任务执行器是OpenClaw任务系统的核心模块，负责任务的创建、执行、状态管理、流程控制和重试机制。

---

## 1. 内部辅助函数

### 1.1 isOneTaskFlowEligible

```typescript
function isOneTaskFlowEligible(task: TaskRecord): boolean
// 判断任务是否有资格创建单任务流
// 条件：
// 1. 无父流程（task.parentFlowId?.trim()为空）
// 2. scopeKind为session
// 3. deliveryStatus不为not_applicable
// 4. runtime为acp或subagent
```

### 1.2 ensureSingleTaskFlow

```typescript
function ensureSingleTaskFlow(params: {...}): TaskRecord
// 确保符合条件的任务创建单任务流
// 1. isOneTaskFlowEligible判断
// 2. 创建流程createTaskFlowForTask
// 3. 链接任务linkTaskToFlowById
```

### 1.3 isActiveTaskStatus

```typescript
function isActiveTaskStatus(status: TaskStatus): boolean
// 仅当状态为queued或running时返回true
```

### 1.4 isTerminalFlowStatus

```typescript
function isTerminalFlowStatus(status: ...): boolean
// 终态：succeeded/failed/cancelled/lost
```

### 1.5 markFlowCancelRequested

```typescript
function markFlowCancelRequested(flow: TaskFlowRecord): TaskFlowRecord | FlowUpdateFailure
// 为流程标记取消请求
// 使用乐观锁expectedRevision防止冲突
```

### 1.6 cancelManagedFlowAfterChildrenSettle

```typescript
function cancelManagedFlowAfterChildrenSettle(flow, endedAt): TaskFlowRecord | FlowUpdateFailure
// 所有子任务稳定后将流程标记为cancelled
```

### 1.7 resolveRetryableBlockedFlowTask

```typescript
function resolveRetryableBlockedFlowTask(flowId): {...}
// 解析被阻塞的流程任务是否可重试
// 可重试条件：
// 1. 流程存在
// 2. 至少有一个任务
// 3. 流程状态为blocked
// 4. 最新任务状态为succeeded且terminalOutcome为blocked
```

### 1.8 retryBlockedFlowTask

```typescript
function retryBlockedFlowTask(params: RetryBlockedFlowParams): RetryBlockedFlowResult
// 执行阻塞流程任务的重试逻辑
// 继承原任务的运行时属性
```

---

## 2. 导出的公开方法

### 2.1 createQueuedTaskRun

```typescript
export function createQueuedTaskRun(params: {...}): TaskRecord
// 创建排队状态任务
// 1. createTaskRecord创建任务
// 2. ensureSingleTaskFlow检查单任务流
```

### 2.2 getFlowTaskSummary

```typescript
export function getFlowTaskSummary(flowId: string): TaskRegistrySummary
// 获取指定流程的所有任务摘要汇总
```

### 2.3 createRunningTaskRun

```typescript
export function createRunningTaskRun(params: {...}): TaskRecord
// 创建运行状态任务
// 与createQueuedTaskRun区别：
// - 初始状态为running
// - 支持startedAt/lastEventAt/progressSummary
```

### 2.4 startTaskRunByRunId

```typescript
export function startTaskRunByRunId(params: {...})
// 通过runId将任务标记为已开始运行
```

### 2.5 recordTaskRunProgressByRunId

```typescript
export function recordTaskRunProgressByRunId(params: {...})
// 记录任务运行进度
```

### 2.6 completeTaskRunByRunId

```typescript
export function completeTaskRunByRunId(params: {...})
// 将任务标记为成功完成
```

### 2.7 failTaskRunByRunId

```typescript
export function failTaskRunByRunId(params: {...})
// 将任务标记为失败/超时/取消
```

### 2.8 markTaskRunLostById

```typescript
export function markTaskRunLostById(params: {...})
// 将任务标记为丢失
```

### 2.9 setDetachedTaskDeliveryStatusByRunId

```typescript
export function setDetachedTaskDeliveryStatusByRunId(params: {...})
// 为游离任务设置投递状态
```

### 2.10 retryBlockedFlowAsQueuedTaskRun

```typescript
export function retryBlockedFlowAsQueuedTaskRun(params): RetryBlockedFlowResult
// 以排队状态重试被阻塞的流程任务
```

### 2.11 retryBlockedFlowAsRunningTaskRun

```typescript
export function retryBlockedFlowAsRunningTaskRun(params): RetryBlockedFlowResult
// 以运行状态重试被阻塞的流程任务
```

### 2.12 runTaskInFlow - 核心方法

```typescript
export function runTaskInFlow(params: {...}): RunTaskInFlowResult
// 在指定流程中创建并运行新任务
```

**前置检查**：
1. 流程必须存在
2. syncMode必须为managed
3. 未请求取消
4. 未处于终态

### 2.13 runTaskInFlowForOwner

```typescript
export function runTaskInFlowForOwner(params: {...}): RunTaskInFlowResult
// 带所有者验证的在流程中运行任务
```

### 2.14 cancelFlowById - 取消流程

```typescript
export async function cancelFlowById(params: {...}): Promise<CancelFlowResult>
```

**完整取消流程**：
```
1. 前置检查（存在、终态）
2. 标记取消请求markFlowCancelRequested
3. 遍历活跃子任务cancelTaskById
4. 检查剩余活跃任务
5. 最终状态检查
6. 完成取消cancelManagedFlowAfterChildrenSettle
```

**两阶段取消**：
- 先标记取消请求
- 等所有子任务稳定
- 最后更新流程状态

### 2.15 cancelFlowByIdForOwner

```typescript
export async function cancelFlowByIdForOwner(params: {...}): Promise<CancelFlowResult>
// 带所有者验证的流程取消
```

### 2.16 cancelDetachedTaskRunById

```typescript
export async function cancelDetachedTaskRunById(params: {...})
// 取消游离（不在任何流程中）的任务
```

---

## 3. 设计模式总结

| 模式 | 应用位置 |
|------|----------|
| 委托模式 | 大量方法委托给runtime-internal.js |
| 乐观锁 | updateFlowRecordByIdExpectedRevision使用expectedRevision |
| 两阶段提交 | cancelFlowById先标记再等子任务稳定 |
| 错误映射 | mapRunTaskInFlowCreateError |
| 守卫检查 | runTaskInFlow多层前置条件 |
| 继承式重试 | retryBlockedFlowTask新任务继承原任务属性 |

---

## 4. 核心技术亮点

### 🏆 **架构设计亮点**

1. **委托模式**：
   - 大量方法委托给runtime-internal.js
   - 解耦核心逻辑和持久化

2. **两阶段取消**：
   - 先标记取消请求
   - 等子任务稳定后真正取消

3. **乐观锁**：
   - expectedRevision防止并发冲突

### ⚡ **性能优化亮点**

1. **单任务流**：
   - isOneTaskFlowEligible快速判断
   - ensureSingleTaskFlow确保流程创建

2. **继承式重试**：
   - 新任务继承原任务属性
   - 减少配置重复

### 🛡️ **安全设计亮点**

1. **所有者验证**：
   - runTaskInFlowForOwner
   - cancelFlowByIdForOwner

2. **守卫检查**：
   - 多层前置条件检查
   - 流程存在性、syncMode、终态检查

---

## 5. 总结

| 能力 | 说明 |
|------|------|
| **任务创建** | createQueuedTaskRun/createRunningTaskRun |
| **状态管理** | start/complete/fail/lost |
| **流程控制** | runTaskInFlow/cancelFlowById |
| **重试机制** | retryBlockedFlowTask |
| **所有者验证** | ForOwner变体方法 |
| **两阶段取消** | markFlowCancelRequested + cancelManagedFlowAfterChildrenSettle |