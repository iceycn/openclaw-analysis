# src/agents/bash-tools.ts - Bash工具系统详细分析

## 🏗️ 系统架构概述

Bash工具系统是OpenClaw命令执行的核心基础设施，包含exec工具（命令执行）和process工具（进程管理），支持PTY、沙箱、Gateway审批、远程节点执行等企业级功能。

---

## 1. Bash工具 - createExecTool

### 1.1 方法签名

```typescript
export function createExecTool(
  defaults?: ExecToolDefaults,
): AgentToolWithMeta<typeof execSchema, ExecToolDetails>
```

### 1.2 ExecToolDefaults配置

```typescript
type ExecToolDefaults = {
  hasCronTool?: boolean;
  host?: ExecTarget;  // auto|sandbox|gateway|node
  security?: ExecSecurity;  // deny|allowlist|full
  ask?: ExecAsk;  // off|on-miss|always
  safeBins?: string[];
  timeoutSec?: number;
  sandbox?: BashSandboxConfig;
  elevated?: ExecElevatedDefaults;
  // ...
};
```

### 1.3 核心执行流程

```
1. 安全策略初始化
   └── resolveExecSafeBinRuntimePolicy()

2. 提权模式解析
   └── elevatedDefaultMode: full|ask|on|off

3. 执行目标解析
   └── resolveExecTarget(): auto|sandbox|gateway|node

4. 安全环境处理
   └── sanitizeHostExecEnvWithDiagnostics()

5. 审批流程处理
   └── processGatewayAllowlist()
```

---

## 2. 命令执行机制 - runExecProcess

### 2.1 方法签名

```typescript
export async function runExecProcess(opts: {
  command: string;
  workdir: string;
  env: Record<string, string>;
  usePty: boolean;
  timeoutSec: number | null;
  onUpdate?: (partialResult) => void;
}): Promise<ExecProcessHandle>
```

### 2.2 ExecProcessHandle

```typescript
type ExecProcessHandle = {
  session: ProcessSession;
  startedAt: number;
  pid?: number;
  promise: Promise<ExecProcessOutcome>;
  kill: () => void;
  disableUpdates: () => void;
};
```

### 2.3 核心算法

```
1. 会话初始化
   └── createSessionSlug() + addSession()

2. PTY/Child模式选择
   ├── sandbox → Docker exec (child模式)
   ├── usePty=true → PTY模式
   └── 默认 → 普通子进程模式

3. PTY DSR处理
   └── stripDsrRequests() 清理+响应

4. 输出管理
   └── detectCursorKeyMode() + appendOutput()
```

### 2.4 PTY回退机制

```typescript
try {
  managedRun = await supervisor.spawn({ mode: "pty", ... });
} catch (err) {
  if (spawnSpec.mode === "pty") {
    // PTY失败时回退到普通子进程
    managedRun = await supervisor.spawn({ mode: "child", ... });
  }
}
```

---

## 3. 安全处理机制

### 3.1 validateHostEnv

```typescript
export function validateHostEnv(env: Record<string, string>): void {
  // 阻止危险环境变量
  if (isDangerousHostInheritedEnvVarName(upperKey)) {
    throw new Error("Security Violation: Environment variable forbidden...");
  }
  // 阻止PATH修改
  if (upperKey === "PATH") {
    throw new Error("Security Violation: Custom PATH forbidden...");
  }
}
```

### 3.2 validateScriptFileForShellBleed

```typescript
// 1. 检测解释器命令
const target = extractScriptTargetFromCommand(command);

// 2. 验证脚本内容
const envVarRegex = /\$[A-Z_][A-Z0-9_]{1,}/g;
if (envVarRegex.exec(content)) {
  throw new Error("exec preflight: detected shell variable injection");
}

// 3. 检测JS文件shell语法
if (/^NODE\b/.test(firstNonEmpty)) {
  throw new Error("exec preflight: JS file starts with shell syntax...");
}
```

### 3.3 Gateway审批处理

```typescript
// 1. 评估白名单
const allowlistEval = evaluateShellAllowlist({...});

// 2. 检测是否需要审批
const requiresAsk = requiresExecApproval({...});

// 3. 如果需要，注册审批请求
if (requiresAsk) {
  const { approvalId, ... } = await createAndRegisterDefaultExecApprovalRequest({...});
  return buildExecApprovalPendingToolResult({...});
}
```

---

## 4. 进程管理工具 - createProcessTool

### 4.1 支持的操作

| 操作 | 说明 |
|------|------|
| list | 列出所有会话 |
| poll | 轮询会话状态 |
| log | 获取会话输出 |
| write | 写入stdin |
| send-keys | 发送键盘输入 |
| kill | 终止会话 |
| clear | 清空缓冲区 |

### 4.2 poll操作核心逻辑

```typescript
case "poll": {
  // 1. 会话已结束？返回结果
  if (scopedFinished) {
    return { content: [...], details: { status: scopedFinished.status } };
  }
  
  // 2. 等待轮询超时
  while (!scopedSession.exited && Date.now() < deadline) {
    await new Promise(setTimeout(resolve, ...));
  }
  
  // 3. 排出并返回输出
  const { stdout, stderr } = drainSession(scopedSession);
  return { content: [...], details: { retryInMs } };
}
```

---

## 5. 核心技术亮点

### 🏆 **架构设计亮点**

1. **承诺式结果处理**：
   - yield定时器 + promise链
   - 自动后台化机制

2. **PTY光标模式检测**：
   - detectCursorKeyMode()
   - 实时响应Cursor位置查询

3. **三层执行模式**：
   - sandbox → Docker exec
   - PTY → 终端UI支持
   - child → 普通子进程

### ⚡ **性能优化亮点**

1. **输出截断**：
   - maxOutputChars限制
   - 实时流式更新

2. **轮询优化**：
   - 指数退避重试
   - 批量输出合并

### 🛡️ **安全设计亮点**

1. **环境变量校验**：
   - 阻止危险变量
   - 阻止PATH修改

2. **Shell注入检测**：
   - validateScriptFileForShellBleed
   - JS文件shell语法检测

3. **Gateway白名单**：
   - evaluateShellAllowlist
   - 审批请求注册

---

## 6. 总结

| 能力 | 说明 |
|------|------|
| **命令执行** | createExecTool + runExecProcess |
| **进程管理** | createProcessTool (list/poll/log等) |
| **安全机制** | 环境变量校验/Shell注入检测 |
| **审批流程** | GatewayAllowlist + 审批请求 |
| **PTY支持** | 终端UI + 光标模式检测 |
| **沙箱执行** | Docker exec模式 |
| **远程执行** | executeNodeHostCommand |