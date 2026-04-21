# src/tasks/task-registry.ts - 任务注册表详细分析

## 🏗️ 系统架构概述

OpenClaw的任务注册表是**后台任务管理的核心基础设施**，通过**内存Map+SQLite双层存储**、**多索引机制**、**事件驱动状态同步**等设计，实现高效、可靠的后台任务调度和生命周期管理。

---

## 1. 核心数据结构 - 内存索引

```typescript
const tasks = new Map<string, TaskRecord>();                      // 主任务存储
const taskDeliveryStates = new Map<string, TaskDeliveryState>();  // 投递状态
const taskIdsByRunId = new Map<string, Set<string>>();            // runId → 任务ID集合
const taskIdsByOwnerKey = new Map<string, Set<string>>();         // ownerKey → 任务ID集合
const taskIdsByParentFlowId = new Map<string, Set<string>>();    // parentFlowId → 任务ID集合
const taskIdsByRelatedSessionKey = new Map<string, Set<string>>(); // sessionKey → 任务ID集合
const tasksWithPendingDelivery = new Set<string>();                 // 正在投递中的任务ID集合
```

**设计亮点**：多索引设计使得按 `runId`、`ownerKey`、`parentFlowId`、`sessionKey` 查询任务的时间复杂度为 O(1)。

---

## 2. 任务创建 - createTaskRecord()

### 2.1 方法签名

```typescript
export function createTaskRecord(params: {
  runtime: TaskRuntime;
  taskKind?: string;
  sourceId?: string;
  requesterSessionKey?: string;
  ownerKey?: string;
  scopeKind?: TaskScopeKind;
  requesterOrigin?: TaskDeliveryState["requesterOrigin"];
  childSessionKey?: string;
  parentFlowId?: string;
  parentTaskId?: string;
  agentId?: string;
  runId?: string;
  label?: string;
  task: string;
  preferMetadata?: boolean;
  status?: TaskStatus;
  deliveryStatus?: TaskDeliveryStatus;
  notifyPolicy?: TaskNotifyPolicy;
  startedAt?: number;
  lastEventAt?: number;
  cleanupAfter?: number;
  progressSummary?: string | null;
  terminalSummary?: string | null;
  terminalOutcome?: TaskTerminalOutcome | null;
}): TaskRecord
```

### 2.2 核心算法流程

| 阶段 | 步骤 | 说明 |
|------|------|------|
| 1 | 作用域解析 | resolveTaskScopeKind确定scopeKind |
| 2 | 去重检查 | findExistingTaskForCreate查找重复任务 |
| 3 | 任务创建 | 生成UUID，设置默认值 |
| 4 | 索引构建 | 添加到所有相关索引 |
| 5 | 副作用同步 | syncFlowFromTask同步父流程状态 |

### 2.3 去重机制

```typescript
// 如果存在完全匹配的任务，则合并元数据
if (existing) {
  return mergeExistingTaskForCreate(existing, params);
}
```

---

## 3. 任务更新 - updateTask()

### 3.1 方法签名

```typescript
private function updateTask(taskId: string, patch: Partial<TaskRecord>): TaskRecord | null
```

### 3.2 核心算法流程

| 阶段 | 步骤 | 说明 |
|------|------|------|
| 1 | 终态检查 | 如果任务变成终态，自动设置cleanupAfter |
| 2 | 索引维护 | 如果关键字段变化，更新相关索引 |
| 3 | 副作用同步 | syncFlowFromTask同步父流程状态 |
| 4 | 观察者通知 | emitTaskRegistryObserverEvent通知观察者 |

---

## 4. 后台任务调度 - ensureListener()

### 4.1 方法签名

```typescript
private function ensureListener(): void
```

### 4.2 事件映射

| Agent事件 | 任务状态 |
|----------|---------|
| `lifecycle/phase=start` | `status: "running"` |
| `lifecycle/phase=end` | `status: "succeeded"` 或 `"timed_out"` |
| `lifecycle/phase=error` | `status: "failed"` |
| `error`流 | 更新error字段 |

### 4.3 投递触发

```typescript
// 触发消息投递
maybeDeliverTaskStateChangeUpdate()
maybeDeliverTaskTerminalUpdate()
```

---

## 5. 终态投递 - maybeDeliverTaskTerminalUpdate()

### 5.1 方法签名

```typescript
export async function maybeDeliverTaskTerminalUpdate(taskId: string): Promise<TaskRecord | null>
```

### 5.2 核心算法流程

| 阶段 | 步骤 | 说明 |
|------|------|------|
| 1 | 幂等检查 | tasksWithPendingDelivery防止重复投递 |
| 2 | 优先级选择 | pickPreferredRunIdTask选择最高优先级任务 |
| 3 | 投递路径 | 优先直接sendMessage，降级到queueTaskSystemEvent |
| 4 | 失败处理 | 直接投递失败自动降级到系统事件队列 |

---

## 6. SQLite持久化机制

### 6.1 持久化函数族

| 函数 | 作用 |
|------|------|
| `persistTaskRegistry()` | 全量保存当前快照到SQLite |
| `persistTaskUpsert(task)` | 增量更新单个任务 |
| `persistTaskDelete(taskId)` | 删除单个任务 |
| `persistTaskDeliveryStateUpsert(state)` | 仅更新deliveryState |
| `persistTaskDeliveryStateDelete(taskId)` | 仅删除deliveryState |

### 6.2 恢复机制 - restoreTaskRegistryOnce()

```typescript
private function restoreTaskRegistryOnce(): void {
  // 1. 使用restoreAttempted标志确保只恢复一次
  // 2. 从SQLite加载快照到内存Map
  // 3. 重建所有索引
  // 4. 发送restored观察者事件
}
```

---

## 7. 维护和清理

### 7.1 保留期常量

```typescript
const DEFAULT_TASK_RETENTION_MS = 7 * 24 * 60 * 60_000; // 7天
```

### 7.2 自动设置时机

| 时机 | 逻辑 |
|------|------|
| 任务创建时 | 如果状态是终态，设置cleanupAfter |
| 任务更新时 | 变成终态时，自动设置cleanupAfter |

---

## 8. 并发控制

### 8.1 投递锁

```typescript
const tasksWithPendingDelivery = new Set<string>();
// 用于防止同一任务在投递期间被重复投递
```

### 8.2 恢复锁

```typescript
let restoreAttempted = false;
// 确保restoreTaskRegistryOnce只执行一次
```

### 8.3 监听器锁

```typescript
let listenerStarted = false;
// 确保ensureListener只初始化一次监听器
```

---

## 9. 任务查询接口

| 方法 | 查询维度 |
|------|----------|
| `getTaskById(taskId)` | 按taskId精确查询 |
| `findTaskByRunId(runId)` | 按runId查询，返回优先级最高的一个 |
| `listTasksForSessionKey(sessionKey)` | 按sessionKey查询 |
| `listTasksForOwnerKey(ownerKey)` | 按ownerKey查询 |
| `listTasksForFlowId(flowId)` | 按parentFlowId查询 |
| `resolveTaskForLookupToken(token)` | 多维度模糊查询 |

---

## 10. 任务取消 - cancelTaskById()

### 10.1 方法签名

```typescript
export async function cancelTaskById(params: {
  cfg: OpenClawConfig;
  taskId: string;
}): Promise<{ found: boolean; cancelled: boolean; reason?: string; task?: TaskRecord }>
```

### 10.2 取消逻辑

| Runtime | 取消方式 |
|---------|---------|
| `acp` | getAcpSessionManager().cancelSession() |
| `subagent` | killSubagentRunAdmin() |
| `cli` | 跳过运行时取消（CLI任务由外部管理） |

---

## 11. 核心技术亮点

### 🏆 **架构设计亮点**

1. **多索引Map设计**：支持O(1)复杂查询
2. **内存+SQLite双存储**：内存操作高效，SQLite保证持久化
3. **事件驱动架构**：通过onAgentEvent自动同步Agent生命周期

### ⚡ **性能优化亮点**

1. **幂等性设计**：findExistingTaskForCreate去重、tasksWithPendingDelivery防止重复投递
2. **乐观锁并发控制**：通过revision字段防止流程更新冲突
3. **投递策略降级**：直接投递失败后自动降级到系统事件队列

---

## 12. 总结

| 能力 | 说明 |
|------|------|
| **任务注册** | createTaskRecord创建任务，支持去重 |
| **任务更新** | updateTask更新任务状态，维护索引 |
| **事件驱动** | ensureListener订阅Agent生命周期 |
| **终态投递** | maybeDeliverTaskTerminalUpdate消息投递 |
| **持久化** | SQLite双层存储，支持恢复 |
| **并发控制** | 多种锁机制确保线程安全 |
| **任务查询** | 多维度索引支持O(1)查询 |