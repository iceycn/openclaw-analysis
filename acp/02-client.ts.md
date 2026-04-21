# src/acp/client.ts - ACP客户端详细分析

## 🏗️ 系统架构概述

ACP客户端是OpenClaw与ACP服务器进程建立连接、进行权限管理、消息发送和状态同步的核心模块。

---

## 1. 权限处理相关方法

### 1.1 resolveToolKindForPermission

```typescript
function resolveToolKindForPermission(
  toolName: string | undefined,
  approvalClass: AcpApprovalClass,
): string | undefined
```

**功能**：根据工具名称和审批分类解析工具的权限类型

**核心逻辑**：
- approvalClass === "unknown" 且 toolName 为空 → undefined
- approvalClass === "readonly_scoped" → "readonly_scoped"
- approvalClass === "readonly_search" → "readonly_search"
- 其他 → approvalClass

### 1.2 pickOption

```typescript
function pickOption(
  options: PermissionOption[],
  kinds: PermissionOption["kind"][],
): PermissionOption | undefined
```

**功能**：从权限选项列表中选择第一个匹配给定kind类型的选项

### 1.3 selectedPermission / cancelledPermission

```typescript
function selectedPermission(optionId: string): RequestPermissionResponse
function cancelledPermission(): RequestPermissionResponse
```

### 1.4 promptUserPermission

```typescript
function promptUserPermission(toolName: string | undefined, toolTitle?: string): Promise<boolean>
```

**核心逻辑**：
- 非交互检查：非TTY直接返回false
- 30秒超时自动拒绝
- 用户输入y/Y同意，其他拒绝

### 1.5 resolvePermissionRequest - 核心权限解析

```typescript
export async function resolvePermissionRequest(
  params: RequestPermissionRequest,
  deps: PermissionResolverDeps = {},
): Promise<RequestPermissionResponse>
```

**决策流程**：
```
1. 获取options（默认空数组）
2. 工具分类classifyAcpToolApproval
3. 工具类型resolveToolKindForPermission
4. 无options → cancelledPermission()
5. pickOption选取allowOption和rejectOption
6. 自动审批检查
   ├── 无需提示 → auto-approved
   └── 需要提示 → prompt用户
```

---

## 2. 环境与进程启动配置方法

### 2.1 toArgs

```typescript
function toArgs(value: string[] | string | undefined): string[]
// undefined → []
// string → [value]
// string[] → 直接返回
```

### 2.2 buildServerArgs

```typescript
function buildServerArgs(opts: AcpClientOptions): string[]
// 基础：["acp", ...toArgs(opts.serverArgs)]
// 若serverVerbose为true且参数中无--verbose/-v，追加--verbose
```

### 2.3 resolveAcpClientSpawnEnv

```typescript
export function resolveAcpClientSpawnEnv(
  baseEnv: NodeJS.ProcessEnv = process.env,
  options: AcpClientSpawnEnvOptions = {},
): NodeJS.ProcessEnv
```

### 2.4 shouldStripProviderAuthEnvVarsForAcpServer

```typescript
export function shouldStripProviderAuthEnvVarsForAcpServer(params = {}): boolean
// 当且仅当使用默认命令和默认参数时才剥离
```

### 2.5 buildAcpClientStripKeys

```typescript
export function buildAcpClientStripKeys(params: {
  stripProviderAuthEnvVars?: boolean;
  activeSkillEnvKeys?: Iterable<string>;
}): Set<string>
```

### 2.6 resolveAcpClientSpawnInvocation

```typescript
export function resolveAcpClientSpawnInvocation(
  params: { serverCommand: string; serverArgs: string[] },
  runtime: AcpSpawnRuntime = DEFAULT_ACP_SPAWN_RUNTIME,
): { command: string; args: string[]; shell?: boolean; windowsHide?: boolean }
```

---

## 3. 会话状态与输出处理

### 3.1 printSessionUpdate

```typescript
function printSessionUpdate(notification: SessionNotification): void
```

**处理的事件类型**：
| sessionUpdate值 | 输出逻辑 |
|---|---|
| agent_message_chunk | content.type==="text"时write stdout |
| tool_call | 打印[tool] title (status) |
| tool_call_update | 打印[tool update] toolCallId: status |
| available_commands_update | 打印[commands] /cmd1 /cmd2... |

---

## 4. 核心客户端创建方法

### 4.1 createAcpClient - 主入口

```typescript
export async function createAcpClient(opts: AcpClientOptions = {}): Promise<AcpClientHandle>
```

**完整流程**：
```
1. 基础配置（cwd、verbose日志）
2. CLI路径检查
3. 服务器参数构造
4. 入口点解析
5. 环境变量剥离策略
6. Windows特殊处理
7. 进程启动（spawn）
8. 连接建立（NDJSON流）
9. 协议握手（initialize）
10. 会话创建（newSession）
```

**返回值**：
```typescript
type AcpClientHandle = {
  client: ClientSideConnection;
  agent: ChildProcess;
  sessionId: string;
};
```

### 4.2 runAcpClientInteractive

```typescript
export async function runAcpClientInteractive(opts: AcpClientOptions = {}): Promise<void>
```

**交互流程**：
```
1. createAcpClient创建客户端
2. 创建readline Interface
3. 打印欢迎信息和sessionId
4. 循环prompt
   ├── 空输入 → 继续
   ├── exit/quit → 退出
   └── 其他 → client.prompt()
```

---

## 5. 核心技术亮点

### 🏆 **架构设计亮点**

1. **依赖注入**：
   - PermissionResolverDeps接受deps参数
   - 便于测试和定制

2. **环境隔离**：
   - stripKeys机制确保子进程不继承敏感环境变量

3. **NDJSON流协议**：
   - @agentclientprotocol/sdk的ndJsonStream实现进程间通信

4. **自动审批分类**：
   - classifyAcpToolApproval实现上下文感知的权限预审批

### ⚡ **性能优化亮点**

1. **process.execPath复用**：
   - 避免PATH查找开销

2. **NDJSON流处理**：
   - 高效的JSON行流处理

### 🛡️ **安全设计亮点**

1. **环境变量剥离**：
   - stripProviderAuthEnvVarsForAcpServer

2. **TTY检查**：
   - 非TTY环境直接拒绝权限

---

## 6. 总结

| 能力 | 说明 |
|------|------|
| **权限管理** | resolvePermissionRequest自动审批+用户prompt |
| **进程启动** | 跨平台Windows/macOS/Linux |
| **环境隔离** | 敏感环境变量剥离 |
| **会话管理** | NDJSON流协议通信 |
| **交互模式** | runAcpClientInteractive交互式CLI |