# src/cron/ - 定时任务系统详细分析

## 🏗️ 系统架构概述

OpenClaw的定时任务系统是**生产级事件驱动调度器**，支持一次性/周期/cron三种调度模式，以及main/isolated两种执行模式。

---

## 1. 核心模块结构

```
src/cron/
├── service.ts              # CronService 主入口类
├── service/
│   ├── ops.ts              # CRUD 操作实现
│   ├── timer.ts            # 定时器核心 + 任务执行
│   ├── jobs.ts             # 任务调度算法
│   ├── store.ts            # SQLite 持久化加载
│   ├── state.ts            # 服务状态定义
│   ├── normalize.ts        # 输入规范化
│   ├── initial-delivery.ts # 交付配置初始化
│   └── locked.ts           # 文件锁机制
├── schedule.ts             # Cron 表达式解析
├── store.ts                # 文件系统存储
├── parse.ts                # 时间解析
├── session-reaper.ts       # 会话回收
├── stagger.ts              # 错峰配置
└── types.ts               # 类型定义
```

---

## 2. 定时任务调度核心

### 2.1 CronService.start() - 服务启动

```typescript
async start() {
  await ops.start(this.state);
}
```

**启动流程**：
1. 启动清理：清除所有任务上残留的runningAtMs标记（崩溃恢复）
2. 区分作业类型：at(一次性) vs cron/every(周期性)
3. 执行遗漏任务：runMissedJobs() - 重启后补执行
4. 重新计算调度：recomputeNextRuns()
5. 设置定时器：armTimer()

### 2.2 armTimer() - 定时器注册

```typescript
export function armTimer(state: CronServiceState)
// 1. 清除现有定时器
// 2. 如果调度被禁用则跳过
// 3. 计算最近一次任务执行时间
// 4. 计算延迟并设置定时器
// 5. delay === 0时强制2秒最小延迟防止热循环
```

**关键常量**：
- MAX_TIMER_DELAY_MS = 60_000 (60秒) - 最大定时器延迟
- MIN_REFIRE_GAP_MS = 2_000 (2秒) - 防止同一任务在2秒内重复触发

### 2.3 onTimer() - 定时器触发主循环

```typescript
export async function onTimer(state: CronServiceState)
// 1. 如果上一个tick仍在执行，设置检查定时器
// 2. 在锁内收集可执行任务
// 3. 并发执行任务（受maxConcurrentRuns限制）
// 4. 在锁内应用结果
// 5. 会话回收（自节流：每5分钟一次）
```

---

## 3. Cron表达式解析

### 3.1 computeNextRunAtMs() - 计算下次执行时间

```typescript
export function computeNextRunAtMs(schedule: CronSchedule, nowMs: number): number | undefined
// kind === "at" → 一次性任务返回绝对时间戳
// kind === "every" → 基于间隔计算
// kind === "cron" → 使用croner库解析
```

**Cron缓存机制**：
- 使用Map缓存已解析的Cron对象
- 缓存key = timezone + "\0" + expr
- 最大缓存512条

### 3.2 parseAbsoluteTimeMs() - 绝对时间解析

```typescript
export function parseAbsoluteTimeMs(input: string): number | null
// 支持格式：
// 1. 纯数字时间戳
// 2. ISO日期
// 3. ISO日期时间
// 4. ISO日期时间+时区
```

---

## 4. 任务队列管理

### 4.1 ensureLoaded() - 存储加载

```typescript
export async function ensureLoaded(state, opts?)
// 1. 快速路径：内存已有则跳过
// 2. 强制重载：检查文件mtime是否变化
// 3. 从文件加载并规范化每个任务
// 4. 更新storeFileMtimeMs
```

**mtime变化检测**：避免在文件未变时重复解析

### 4.2 saveCronStore() - 存储保存

```typescript
export async function saveCronStore(storePath, store, opts?)
// 1. 写临时文件 -> 原子重命名
// 2. 备份旧文件
// 3. 原子替换
```

**原子性保证**：使用写临时文件 + rename(2)的原子替换模式

### 4.3 locked() - 文件锁机制

```typescript
async function locked(state, fn)
// 1. 尝试获取锁文件(cron.lock)
// 2. 如果获取失败，等待后重试
// 3. 执行fn()
// 4. 释放锁
```

---

## 5. 任务投递

### 5.1 executeJobCore() - 任务执行入口

```typescript
export async function executeJobCore(state, job, abortSignal?)
// kind === "main" → executeMainSessionCronJob()
// kind === "isolated" → executeDetachedCronJob()
```

**两种执行模式**：
1. Main Session：向主会话队列投递系统事件
2. Isolated：创建独立的Agent运行会话

### 5.2 applyJobResult() - 执行结果应用

```typescript
export function applyJobResult(state, job, result): boolean
// 1. 更新状态：runningAtMs/lastRunAtMs/lastStatus/lastDurationMs
// 2. 错误处理：退避算法、发送告警
// 3. 一次性任务处理：删除/重试/禁用
// 4. 周期任务：计算下次执行时间
```

**错误退避表**：
- 30秒 → 1分钟 → 5分钟 → 15分钟 → 1小时

---

## 6. 会话回收

### 6.1 sweepCronRunSessions() - 过期会话清理

```typescript
export async function sweepCronRunSessions(params): Promise<ReaperResult>
// 1. 自节流：每5分钟最多执行一次
// 2. 解析保留期（默认24小时）
// 3. 遍历会话存储，删除过期的cron run会话
// 4. 清理关联的会话记录文件
```

**关键常量**：
- DEFAULT_RETENTION_MS = 24小时
- MIN_SWEEP_INTERVAL_MS = 5分钟节流

---

## 7. 错峰机制

### 7.1 resolveStableCronOffsetMs() - 稳定偏移量

```typescript
function resolveStableCronOffsetMs(jobId, staggerMs)
// 基于jobId的确定性哈希
// 避免多个相同cron表达式的任务同时执行
```

---

## 8. 核心技术亮点

### 🏆 **架构设计亮点**

1. **高可靠性**：
   - 原子存储、文件锁
   - 防重复触发机制
   - 启动追赶执行

2. **容错性**：
   - 错误退避算法
   - 自动禁用
   - 崩溃恢复

3. **可观测性**：
   - 完整的事件emit
   - 任务状态追踪

### ⚡ **性能优化亮点**

1. **Cron缓存**：
   - Map缓存已解析表达式
   - 最大512条，超出删除最旧

2. **内存存储快照**：
   - mtime变化检测
   - 避免重复解析

3. **并发控制**：
   - maxConcurrentRuns限制
   - Promise.all批量执行

### 🛡️ **安全设计亮点**

1. **文件锁机制**：
   - 多进程环境互斥
   - 崩溃恢复

2. **输入规范化**：
   - createJob验证
   - normalizeCronJobInput

---

## 9. 总结

| 能力 | 说明 |
|------|------|
| **三种调度模式** | at(一次性)/every(周期)/cron |
| **两种执行模式** | main/isolated |
| **Cron解析** | croner库+缓存+错误处理 |
| **持久化** | 原子存储+文件锁 |
| **错误处理** | 退避算法/告警/自动禁用 |
| **会话回收** | 24小时保留+5分钟节流 |
| **错峰机制** | 确定性哈希偏移 |