# src/process/ - 进程管理系统详细分析

## 🏗️ 系统架构概述

OpenClaw的进程管理系统是**安全执行的核心基础设施**，提供进程监管、跨平台命令执行、进程树杀灭、命令队列管理等功能。

---

## 1. 核心模块结构

```
src/process/
├── supervisor/
│   └── supervisor.ts       # 进程监管核心
├── adapters/
│   ├── child.ts           # Child模式适配器
│   └── pty.ts             # PTY模式适配器
├── exec.ts                # 跨平台命令执行
├── kill-tree.ts           # 进程树杀灭
├── command-queue.ts       # 命令队列管理
└── lanes.ts              # Lane定义
```

---

## 2. 进程监管核心 (supervisor.ts)

### 2.1 核心工厂函数

```typescript
createProcessSupervisor(): ProcessSupervisor
// 返回完整的进程监管接口
```

### 2.2 核心方法

| 方法 | 签名 | 功能 |
|------|------|------|
| cancel | (runId, reason?) => void | 取消指定进程 |
| cancelScope | (scopeKey, reason?) => void | 批量取消作用域内进程 |
| spawn | (input) => Promise<ManagedRun> | 启动新进程 |

### 2.3 cancel 核心逻辑

```typescript
// 1. 从active Map查找runId
// 2. 若不存在则直接返回(幂等)
// 3. 更新registry状态为"exiting"
// 4. 调用current.run.cancel(reason)
```

### 2.4 cancelScope 核心逻辑

```typescript
// 1. 空scopeKey直接返回
// 2. 遍历active Map筛选匹配的进程
// 3. 对每个进程调用cancel()
```

### 2.5 spawn 输入类型

```typescript
// child模式
type SpawnChildInput = SpawnBaseInput & {
  mode: "child"
  argv: string[]
  windowsVerbatimArguments?: boolean
  input?: string
  stdinMode?: "inherit" | "pipe-open" | "pipe-closed"
}

// pty模式
type SpawnPtyInput = SpawnBaseInput & {
  mode: "pty"
  ptyCommand: string
}
```

### 2.6 spawn 核心算法

```
1. RunId生成: crypto.randomUUID()
2. 状态初始化: 创建RunRecord，初始"starting"
3. 超时处理:
   - clampTimeout(): 最小值1ms
   - overallTimeoutMs: 整体超时
   - noOutputTimeoutMs: 无输出超时
4. 适配器选择: child/pty
5. 输出捕获: stdout/stderr捕获
6. 回调注册: onStdout/onStderr
7. 返回ManagedRun
```

---

## 3. 跨平台命令执行 (exec.ts)

### 3.1 核心工具函数

| 函数 | 功能 |
|------|------|
| isWindowsBatchCommand | 判断是否.bat/.cmd文件 |
| escapeForCmdExe | Windows参数安全转义 |
| buildCmdExeCommandLine | 构建cmd.exe命令行 |
| resolveNpmArgvForWindows | 解决CVE-2024-27980问题 |
| resolveCommand | Windows兼容命令解析 |
| resolveChildProcessInvocation | 解析子进程调用 |
| shouldSpawnWithShell | 安全策略函数(始终false) |
| runExec | Promise封装execFile |
| runCommandWithTimeout | 超时控制命令执行 |

### 3.2 escapeForCmdExe 核心算法

```typescript
// 1. 注入检测: 危险字符抛出错误
// 2. 无空格/引号: 直接返回原值
// 3. 其他: 双引号包裹，""转义
```

### 3.3 resolveNpmArgvForWindows

```typescript
// 解决Windows Node 18.20.2+的.cmd/.bat直接spawn EINVAL问题
// 检测npm/npx
// 解析为node.exe + cli.js
// 否则回退到.cmd/.bat shim
```

### 3.4 runCommandWithTimeout 核心算法

```
1. 环境解析: resolveCommandEnv()
2. Stdio解析: resolveCommandStdio()
3. 子进程spawn
4. 三重定时器:
   - timeoutMs: 整体超时
   - noOutputTimeoutMs: 无输出超时
   - closeFallbackTimer: Windows close等待(250ms)
5. Windows特殊处理: 轮询exitState
```

### 3.5 Exit Code规范化

```typescript
// 超时统一返回124
const normalizedCode =
  termination === "timeout" || termination === "no-output-timeout"
    ? resolvedCode === 0 ? 124 : resolvedCode
    : resolvedCode
```

---

## 4. 进程树杀灭 (kill-tree.ts)

### 4.1 killProcessTree 核心逻辑

**Unix平台**:
```
1. SIGTERM到进程组(kill(-pid, SIGTERM))
2. 若失败回退到直接kill目标进程
3. 等待graceMs
4. 若进程组仍存活SIGKILL到进程组
5. 若目标进程仍存活SIGKILL到目标进程
```

**Windows平台**:
```
1. taskkill /T /PID <pid>
2. 等待graceMs
3. 若进程仍存在taskkill /F /T /PID <pid>
```

### 4.2 isProcessAlive

```typescript
// 使用kill(pid, 0)检测进程是否存在
// 不真正发送信号，仅检测
```

---

## 5. 命令队列管理 (command-queue.ts)

### 5.1 错误类型

```typescript
// Lane被清空时抛出
class CommandLaneClearedError extends Error

// Gateway重启耗尽期间拒绝新任务
class GatewayDrainingError extends Error
```

### 5.2 Lane定义

```typescript
enum CommandLane {
  Main = "main"       // 主队列(默认)
  Cron = "cron"       // 定时任务
  Subagent = "subagent"  // 子代理
  Nested = "nested"  // 嵌套任务
}
```

### 5.3 核心方法

| 方法 | 功能 |
|------|------|
| getQueueState | 获取全局单例队列状态 |
| drainLane | 执行队首任务 |
| enqueueCommandInLane | 在指定lane入队 |
| enqueueCommand | 使用默认main lane入队 |
| markGatewayDraining | 标记Gateway耗尽模式 |
| setCommandLaneConcurrency | 设置lane并发数 |
| getQueueSize | 获取队列深度 |
| getTotalQueueSize | 获取所有lane总深度 |
| clearCommandLane | 清空指定lane |
| waitForActiveTasks | 等待所有活动任务完成 |

### 5.4 drainLane 核心算法

```typescript
const pump = () => {
  while (state.activeTaskIds.size < state.maxConcurrent && state.queue.length > 0) {
    const entry = state.queue.shift()
    // 记录等待时间
    // 创建taskId并添加到activeTaskIds
    // 执行任务
    // completeTask()验证generation后移除
    // 递归泵送下一个
  }
}
```

### 5.5 Generation机制

```typescript
// 用于区分重启前后的任务
// 防止旧任务完成回调影响新任务
```

---

## 6. 适配器层

### 6.1 Child Adapter

```typescript
createChildAdapter(params): Promise<ChildAdapter>
// - spawnWithFallback创建子进程
// - stdinMode控制stdin行为
// - detached模式下子进程独立于父进程
```

### 6.2 PTY Adapter

```typescript
createPtyAdapter(params): Promise<PtyAdapter>
// - 动态导入@lydell/node-pty
// - 提供伪终端支持
// - 统一SpawnProcessAdapter接口
```

---

## 7. 错误处理机制

| 场景 | 处理方式 |
|------|----------|
| spawn失败 | registry记录spawn-error |
| 超时 | no-output-timeout/overall-timeout reason |
| Windows close延迟 | 250ms轮询fallback |
| SIGKILL后进程不退出 | 4000ms force kill fallback |
| 命令注入风险 | 检测危险字符并抛出错误 |
| Lane已清空 | CommandLaneClearedError |
| Gateway耗尽 | GatewayDrainingError |
| 进程不存在 | isProcessAlive返回false |

---

## 8. 总结

| 能力 | 说明 |
|------|------|
| **进程监管** | 生命周期管理+超时控制 |
| **跨平台执行** | Unix/Windows兼容 |
| **进程树杀灭** | 优雅终止+强制杀灭 |
| **命令队列** | 多lane+并发控制 |
| **安全策略** | 命令注入检测 |
| **适配器模式** | child/pty双模式 |