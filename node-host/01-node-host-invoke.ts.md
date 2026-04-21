# src/node-host/ - Node.js代码执行沙箱详细分析

## 🏗️ 系统架构概述

OpenClaw的node-host模块是**系统命令执行沙箱环境**，负责安全地执行系统命令、管理执行审批、处理执行计划，并提供跨平台的命令执行能力。

---

## 1. 核心模块结构

```
src/node-host/
├── invoke.ts                  # 系统调用核心（665行）
├── invoke-system-run.ts       # 系统运行管理
├── invoke-system-run-plan.ts  # 执行计划生成（1235行）
├── runner.ts                  # 运行器
├── exec-policy.ts             # 执行策略
├── invoke-system-run-allowlist.ts # 系统调用白名单
├── invoke-types.ts            # 类型定义
└── plugin-node-host.ts        # 插件节点宿主
```

---

## 2. 系统调用核心 (invoke.ts)

### 2.1 核心常量

```typescript
const OUTPUT_CAP = 200_000          // 输出上限字符数
const OUTPUT_EVENT_TAIL = 20_000    // 输出事件尾部保留
const DEFAULT_NODE_PATH = "/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
```

### 2.2 Windows代码页映射

```typescript
const WINDOWS_CODEPAGE_ENCODING_MAP: Record<number, string> = {
  65001: "utf-8",
  54936: "gb18030",
  936: "gbk",
  950: "big5",
  932: "shift_jis",
  949: "euc-kr",
  1252: "windows-1252",
}
```

### 2.3 环境变量控制

```typescript
// 强制执行主机模式
const execHostEnforced = process.env.OPENCLAW_NODE_EXEC_HOST === "app"

// 允许执行主机回退
const execHostFallbackAllowed = process.env.OPENCLAW_NODE_EXEC_FALLBACK !== "0"

// macOS App执行主机优先
const preferMacAppExecHost = process.platform === "darwin" && execHostEnforced
```

---

### 2.4 核心类型

#### NodeInvokeRequestPayload
```typescript
export type NodeInvokeRequestPayload = {
  id: string;                        // 调用ID
  nodeId: string;                    // 节点ID
  command: string;                   // 命令名称
  paramsJSON?: string | null;        // JSON参数
  timeoutMs?: number | null;         // 超时时间
  idempotencyKey?: string | null;    // 幂等键
}
```

#### ExecApprovalsSnapshot
```typescript
type ExecApprovalsSnapshot = {
  path: string;       // 审批文件路径
  exists: boolean;    // 文件是否存在
  hash: string;       // 文件哈希
  file: ExecApprovalsFile;  // 审批文件内容
}
```

---

### 2.5 resolveExecSecurity

```typescript
function resolveExecSecurity(value?: string): ExecSecurity
```

**功能**：解析执行安全级别

**返回**："deny" | "allowlist" | "full"

**默认值**："allowlist"

---

### 2.6 isCmdExeInvocation

```typescript
function isCmdExeInvocation(argv: string[]): boolean
```

**功能**：检测是否为cmd.exe调用

**检测逻辑**：
1. 获取argv[0]
2. 取basename
3. 检查是否为"cmd.exe"或"cmd"

---

### 2.7 sanitizeEnv

```typescript
export function sanitizeEnv(overrides?: Record<string, string> | null): Record<string, string>
```

**功能**：清理环境变量

**核心逻辑**：
- 调用sanitizeHostExecEnv
- 阻止PATH环境变量覆盖

---

### 2.8 truncateOutput

```typescript
function truncateOutput(raw: string, maxChars: number): { text: string; truncated: boolean }
```

**功能**：截断输出文本

**截断格式**：`... (truncated) ${尾部内容}`

---

### 2.9 parseWindowsCodePage

```typescript
export function parseWindowsCodePage(raw: string): number | null
```

**功能**：解析Windows代码页

**核心逻辑**：正则匹配3-5位数字

---

### 2.10 resolveWindowsConsoleEncoding

```typescript
function resolveWindowsConsoleEncoding(): string | null
```

**功能**：解析Windows控制台编码

**缓存机制**：cachedWindowsConsoleEncoding避免重复执行

**检测方式**：执行`chcp`命令获取当前代码页

---

### 2.11 decodeCapturedOutputBuffer

```typescript
export function decodeCapturedOutputBuffer(params: {
  buffer: Buffer;
  platform?: NodeJS.Platform;
  windowsEncoding?: string | null;
}): string
```

**功能**：解码捕获的输出缓冲区

**编码处理**：
1. 尝试UTF-8解码
2. Windows平台使用特定编码
3. 处理无效字符

---

### 2.12 handleNodeInvoke

```typescript
export async function handleNodeInvoke(params: {
  request: NodeInvokeRequestPayload;
  gatewayClient: GatewayClient;
}): Promise<RunResult>
```

**功能**：主入口，处理节点调用请求

**核心流程**：
1. 解析请求参数
2. 检查执行安全级别
3. 获取执行审批快照
4. 构建系统运行参数
5. 调用handleSystemRunInvoke执行
6. 返回执行结果

---

## 3. 执行计划生成 (invoke-system-run-plan.ts)

### 3.1 可变参数解释器模式

```typescript
const MUTABLE_ARGV1_INTERPRETER_PATTERNS = [
  /^(?:node|nodejs)$/,    // Node.js
  /^perl$/,               // Perl
  /^php$/,                // PHP
  /^python(?:\d+(?:\.\d+)*)?$/,  // Python
  /^ruby$/,               // Ruby
] as const;
```

### 3.2 通用可变脚本运行器

```typescript
const GENERIC_MUTABLE_SCRIPT_RUNNERS = new Set([
  "esno",
  "jiti",
  "ts-node",
  "ts-node-esm",
  "tsx",
  "vite-node",
]);
```

### 3.3 不透明可变脚本运行器

```typescript
const OPAQUE_MUTABLE_SCRIPT_RUNNERS = new Set(["busybox", "toybox"]);
```

### 3.4 Bun子命令

```typescript
const BUN_SUBCOMMANDS = new Set([
  "add", "audit", "completions", "create", "exec", "help",
  "init", "install", "link", "outdated", "patch", "pm",
  "publish", "remove", "repl", "run", "test", "unlink",
  "update", "upgrade", "x",
]);
```

### 3.5 Bun选项

```typescript
const BUN_OPTIONS_WITH_VALUE = new Set([
  "--backend", "--bunfig", "--conditions", "--config",
  "--cwd", "--env-file", "--inspect", "--preload", ...,
]);
```

### 3.6 Deno选项

```typescript
const DENO_RUN_OPTIONS_WITH_VALUE = new Set([
  "--cached-only", "--cert", "--config", "--env-file",
  "--import-map", "--inspect", "--lock", "--reload", ...,
]);
```

### 3.7 Node文件选项

```typescript
const NODE_OPTIONS_WITH_FILE_VALUE = new Set([
  "-r", "--experimental-loader", "--import", "--loader", "--require",
]);
```

### 3.8 不安全审批标志

```typescript
const RUBY_UNSAFE_APPROVAL_FLAGS = new Set(["-I", "-r", "--require"]);
const PERL_UNSAFE_APPROVAL_FLAGS = new Set(["-I", "-M", "-m"]);
```

---

### 3.9 buildSystemRunApprovalPlan

```typescript
export function buildSystemRunApprovalPlan(params: {
  argv: string[];
  cwd: string;
  env: Record<string, string>;
  approvals: ExecApprovalsResolved;
  security?: ExecSecurity;
  skillsBins?: SkillBinsProvider;
}): SystemRunApprovalPlan
```

**功能**：构建系统运行审批计划

**核心算法**：
1. 解析命令链（支持多命令管道）
2. 识别命令解析器（shell、wrapper等）
3. 展开别名和包装器
4. 分析命令参数
5. 检查allowlist匹配
6. 确定审批策略

**返回**：包含以下信息：
- 原始命令链
- 展开的命令链
- 识别到的风险
- 需要的审批
- 建议的安全级别

---

### 3.10 analyzeCommandChain

```typescript
function analyzeCommandChain(params: {
  commands: ParsedCommand[];
  skillsBins?: SkillBinsProvider;
}): CommandChainAnalysis
```

**功能**：分析命令链，识别风险和安全属性

**分析内容**：
- 命令类型（系统命令、脚本、内置命令）
- 文件系统操作
- 网络操作
- 环境变量修改
- 子进程创建
- 权限提升请求

---

### 3.11 expandAliases

```typescript
function expandAliases(params: {
  argv: string[];
  shell: string;
}): string[]
```

**功能**：展开命令别名

**支持的shell**：bash、zsh、fish

---

### 3.12 resolveCommandResolution

```typescript
function resolveCommandResolution(params: {
  token: string;
  cwd: string;
  env: Record<string, string>;
}): CommandResolution
```

**功能**：解析命令位置

**解析逻辑**：
1. 绝对路径直接使用
2. 相对路径基于cwd解析
3. 在PATH中搜索
4. 检查文件可执行性

---

## 4. 执行策略 (exec-policy.ts)

### 4.1 安全级别

```typescript
type ExecSecurity = "deny" | "allowlist" | "full";
```

- deny: 完全禁止执行
- allowlist: 只允许白名单中的命令
- full: 允许所有命令

### 4.2 审批策略

```typescript
type ExecAsk = "off" | "on-miss" | "always";
```

- off: 不询问
- on-miss: 白名单未命中时询问
- always: 总是询问

---

## 5. 设计亮点

| 特性 | 实现 | 说明 |
|------|------|------|
| **多层安全** | ExecSecurity + ExecAsk | 安全级别+审批策略双控制 |
| **命令链分析** | buildSystemRunApprovalPlan | 支持管道和多命令复杂场景 |
| **别名展开** | expandAliases | 支持多种shell |
| **包装器识别** | unwrapKnownDispatchWrapperInvocation | 识别sudo、npx等包装器 |
| **脚本语言处理** | MUTABLE_ARGV1_INTERPRETER_PATTERNS | 特殊处理解释型脚本 |
| **输出截断** | truncateOutput | 防止输出过大 |
| **Windows编码** | resolveWindowsConsoleEncoding | 处理中文Windows编码 |
| **环境清理** | sanitizeEnv | 防止环境变量注入 |

---

## 6. 安全特性

### 6.1 执行审批流程

```
handleNodeInvoke
    ↓
resolveExecSecurity (检查deny/allowlist/full)
    ↓
readExecApprovalsSnapshot (读取审批配置)
    ↓
buildSystemRunApprovalPlan (构建审批计划)
    ↓
system运行执行
    ↓
返回结果
```

### 6.2 命令解析深度

1. 原始argv
2. 别名展开
3. 包装器解包
4. 命令链分割
5. 各命令风险分析
6. 最终审批决策

---

## 7. 使用示例

```typescript
// 执行系统命令
const result = await handleNodeInvoke({
  request: {
    id: "call-001",
    nodeId: "node-001",
    command: "system_run",
    paramsJSON: JSON.stringify({
      argv: ["ls", "-la"],
      cwd: "/home/user",
    }),
    timeoutMs: 30000,
  },
  gatewayClient,
});

// 结果
// result.code: 0
// result.stdout: "total 128\ndrwxr-xr-x..."
// result.stderr: ""
// result.durationMs: 150
```
