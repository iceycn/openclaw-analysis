# src/agents/bash-tools.ts - 安全命令执行系统详细分析

## 🏗️ 系统架构概述

OpenClaw的安全命令执行系统是**AI代理执行命令的核心基础设施**，通过**多层安全防护**、**进程注册管理**、**网关审批流程**等设计，实现安全、可靠的Shell命令执行能力。

---

## 1. 文件结构概览

```
src/agents/
├── bash-tools.ts                    # 主入口（重导出）
├── bash-tools.exec.ts               # exec 工具主体
├── bash-tools.exec-runtime.ts       # 进程执行运行时
├── bash-tools.exec-host-gateway.ts  # 网关白名单/审批处理
├── bash-tools.exec-types.ts         # 类型定义
├── bash-tools.process.ts            # process 工具主体
├── bash-tools.process-registry.ts   # 进程注册表
├── bash-tools.shared.ts            # 共享工具函数
└── bash-tools.descriptions.ts       # 工具描述
```

---

## 2. 安全Shell命令执行 - createExecTool()

**文件**: `src/agents/bash-tools.exec.ts:1282-1786`

### 2.1 方法签名

```typescript
export function createExecTool(
  defaults?: ExecToolDefaults,
): AgentToolWithMeta<typeof execSchema, ExecToolDetails>
```

### 2.2 核心执行流程

| 阶段 | 步骤 | 说明 |
|------|------|------|
| 1 | 解析安全策略 | 调用 `resolveExecSafeBinRuntimePolicy()` |
| 2 | 权限降级处理 | 根据 `elevatedRequested` 决定是否绕过审批 |
| 3 | 执行目标解析 | `resolveExecTarget()` 确定执行位置 |
| 4 | 环境隔离 | sandbox: `buildSandboxEnv()` / gateway/node: `sanitizeHostExecEnvWithDiagnostics()` |
| 5 | PATH保护 | 阻止用户自定义 PATH 变量 |
| 6 | 预检验证 | `validateScriptFileForShellBleed()` 检测注入攻击 |
| 7 | 网关白名单 | `processGatewayAllowlist()` 命令审批 |
| 8 | 进程执行 | `runExecProcess()` 启动进程 |
| 9 | 后台管理 | 支持 `yieldMs`/`background` 参数 |

---

## 3. 核心进程执行引擎 - runExecProcess()

**文件**: `src/agents/bash-tools.exec-runtime.ts:495-820`

### 3.1 方法签名

```typescript
export async function runExecProcess(opts: {
  command: string;
  execCommand?: string;
  workdir: string;
  env: Record<string, string>;
  sandbox?: BashSandboxConfig;
  usePty: boolean;
  timeoutSec: number | null;
  onUpdate?: (partialResult: AgentToolResult<ExecToolDetails>) => void;
}): Promise<ExecProcessHandle>
```

### 3.2 返回类型

```typescript
export type ExecProcessHandle = {
  session: ProcessSession;
  startedAt: number;
  pid?: number;
  promise: Promise<ExecProcessOutcome>;
  kill: () => void;
  disableUpdates: () => void;
};
```

### 3.3 三种执行模式

| 模式 | 触发条件 | 说明 |
|------|---------|------|
| **Sandbox** | `opts.sandbox` 存在 | Docker容器隔离执行 |
| **PTY** | `opts.usePty` 为 true | 交互式终端（支持cursor key mode） |
| **Child** | 默认模式 | 普通子进程执行 |

**PTY模式自动回退**：
```typescript
if (spawnSpec.mode === "pty") {
  try {
    managedRun = await supervisor.spawn({ mode: "pty", ... });
  } catch (err) {
    logWarn(`exec: PTY spawn failed; retrying without PTY...`);
    managedRun = await supervisor.spawn({ mode: "child", argv: spawnSpec.childFallbackArgv, ... });
  }
}
```

---

## 4. 预检脚本注入 - validateScriptFileForShellBleed()

**文件**: `src/agents/bash-tools.exec.ts:923-1025`

### 4.1 检测类型

| 检测类型 | 模式 | 攻击目标 |
|---------|------|---------|
| Shell变量注入 | `$SHELL_VAR` 语法 | Python/JS脚本 |
| JS文件伪装 | `.js` 文件以 `NODE` 开头 | Node.js脚本 |

### 4.2 Shell变量注入检测

```typescript
const envVarRegex = /\$[A-Z_][A-Z0-9_]{1,}/g;
if (first) {
  throw new Error(
    `exec preflight: detected likely shell variable injection (${token}) ` +
    `in ${target.kind} script...`
  );
}
```

**防护目标**：阻止 `$API_KEY`、`$SECRET` 等环境变量渗入脚本。

---

## 5. 环境变量净化 - sanitizeHostExecEnvWithDiagnostics()

**文件**: `src/infra/host-env-security.ts`

### 5.1 安全策略

| 策略类型 | 说明 |
|---------|------|
| **危险变量阻止** | LD_PRELOAD, DYLD_INSERT等动态库注入 |
| **PATH硬阻断** | 禁止用户自定义PATH变量 |
| **前缀匹配** | DYLD_, LD_, BASH_FUNC_前缀变量 |
| **覆盖阻止** | AWS_*, AZURE_*等凭证类变量 |

---

## 6. Process Registry管理

**文件**: `src/agents/bash-process-registry.ts`

### 6.1 核心数据结构

```typescript
const runningSessions = new Map<string, ProcessSession>();
const finishedSessions = new Map<string, FinishedSession>();
```

### 6.2 ProcessSession结构

```typescript
export interface ProcessSession {
  id: string;
  command: string;
  scopeKey?: string;
  sessionKey?: string;
  stdin?: SessionStdin;
  pid?: number;
  startedAt: number;
  cwd?: string;
  maxOutputChars: number;
  pendingStdout: string[];
  pendingStderr: string[];
  aggregated: string;
  tail: string;
  exited: boolean;
  truncated: boolean;
  backgrounded: boolean;
  cursorKeyMode: "unknown" | "normal" | "application";
}
```

### 6.3 核心管理方法

| 方法 | 作用 |
|------|------|
| `createSessionSlug()` | 生成唯一会话ID |
| `addSession(session)` | 注册新会话，启动清理定时器 |
| `getSession(id)` | 获取运行中的会话 |
| `appendOutput(session, stream, chunk)` | 追加输出，自动截断 |
| `drainSession(session)` | 消费待处理输出 |
| `markExited(session, exitCode, signal, status)` | 标记会话已退出 |
| `markBackgrounded(session)` | 标记为后台会话 |

### 6.4 自动清理机制

```typescript
function pruneFinishedSessions() {
  const cutoff = Date.now() - jobTtlMs;  // 默认30分钟TTL
  for (const [id, session] of finishedSessions.entries()) {
    if (session.endedAt < cutoff) {
      finishedSessions.delete(id);
    }
  }
}
```

---

## 7. Host Gateway通信 - processGatewayAllowlist()

**文件**: `src/agents/bash-tools.exec-host-gateway.ts:95-447`

### 7.1 审批决策流程

```
evaluateShellAllowlist()
       │
       ▼
┌─────────────────────────────────────┐
│  allowlistSatisfied?                │
│  durableApprovalSatisfied?          │
│  requiresInlineEvalApproval?        │
└──────────────┬──────────────────────┘
               ▼
        requiresAsk = true?
               │
       ┌───────┴───────┐
       ▼               ▼
   构建待处理结果    异步等待审批
  (pendingResult)    (通过DM/Channel)
```

### 7.2 异步审批处理

```typescript
void (async () => {
  const decision = await resolveApprovalDecisionOrUndefined({ approvalId, ... });
  
  if (decision === "allow-once") { /* 单次执行 */ }
  if (decision === "allow-always") { /* 持久化 + 记录匹配 */ }
  if (decision === "deny") { /* 发送拒绝通知 */ }
  
  run = await runExecProcess({ command, ... });
  markBackgrounded(run.session);
  const outcome = await run.promise;
  await sendExecApprovalFollowupResult(followupTarget, summary);
})();
```

---

## 8. 信任策略执行

### 8.1 evaluateShellAllowlist()

**文件**: `src/infra/exec-approvals-analysis.ts`

### 8.2 rejectExecApprovalShellCommand()

```typescript
function rejectExecApprovalShellCommand(command: string): void
```

**防护目标**：阻止通过shell执行 `/approve` 命令，防止命令注入绕过审批。

---

## 9. 输出解析 - ExecProcessOutcome

```typescript
export type ExecProcessOutcome =
  | {
      status: "completed";
      exitCode: number;
      durationMs: number;
      aggregated: string;
      timedOut: false;
    }
  | {
      status: "failed";
      exitCode: number | null;
      durationMs: number;
      aggregated: string;
      timedOut: boolean;
      failureKind: ExecProcessFailureKind;
      reason: string;
    };

export type ExecProcessFailureKind =
  | "shell-command-not-found"  // 127
  | "shell-not-executable"    // 126
  | "overall-timeout"
  | "no-output-timeout"
  | "signal"
  | "aborted"
  | "runtime-error";
```

---

## 10. process工具 - createProcessTool()

**文件**: `src/agents/bash-tools.process.ts:97-618`

### 10.1 支持的动作

| action | 描述 |
|--------|------|
| `list` | 列出所有运行/结束的会话 |
| `poll` | 轮询会话状态，消费新输出 |
| `log` | 获取日志（支持分页） |
| `write` | 写入stdin |
| `send-keys` | 发送按键序列 |
| `submit` | 发送回车 |
| `paste` | 粘贴文本 |
| `kill` | 终止会话 |
| `clear` | 清理已结束的会话 |
| `remove` | 移除会话 |

---

## 11. 安全设计要点

### 🛡️ **纵深防御体系**

1. **环境变量清理** → 2. **白名单评估** → 3. **预检验证** → 4. **审批流程**

### 🔒 **关键安全机制**

| 机制 | 说明 |
|------|------|
| **PATH硬阻断** | 禁止用户自定义PATH变量 |
| **脚本注入检测** | Shell变量渗入检测 |
| **审批命令阻止** | 防止绕过审批 |
| **输出截断** | 防止无限输出（默认200KB） |
| **会话隔离** | 每个执行有唯一ID |
| **FD泄漏防护** | 会话结束时清理所有流 |

---

## 12. 总结

`bash-tools.ts` 是OpenClaw安全命令执行的核心模块，提供了：

| 能力 | 说明 |
|------|------|
| **三层执行模式** | Sandbox/PTY/Child进程 |
| **多层安全防护** | 环境清理→白名单→预检→审批 |
| **进程注册管理** | 会话跟踪、自动清理、输出截断 |
| **网关审批** | 异步命令审批流程 |
| **PTY自动回退** | 交互式终端降级支持 |
| **注入防护** | Shell变量、脚本伪装检测 |