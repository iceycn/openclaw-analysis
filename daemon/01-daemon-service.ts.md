# src/daemon/ - 跨平台守护进程服务详细分析

## 🏗️ 系统架构概述

OpenClaw的守护进程服务是**跨平台服务管理基础设施**，通过统一的GatewayService接口封装了macOS launchd、Linux systemd、Windows schtasks三种平台的具体实现。

---

## 1. 核心模块结构

```
src/daemon/
├── service.ts              # GatewayService主入口
├── service-runtime.ts      # 运行时状态定义
├── service-types.ts        # 类型定义
├── launchd.ts             # macOS launchd实现
├── systemd.ts             # Linux systemd实现
└── schtasks.ts           # Windows schtasks实现
```

---

## 2. GatewayService接口

### 2.1 接口定义

```typescript
export type GatewayService = {
  label: string;           // 服务标签描述
  loadedText: string;      // 已加载状态文本
  notLoadedText: string;   // 未加载状态文本
  stage: (args) => Promise<void>;     // 暂存服务配置
  install: (args) => Promise<void>;    // 安装服务
  uninstall: (args) => Promise<void>;   // 卸载服务
  stop: (args) => Promise<void>;       // 停止服务
  restart: (args) => Promise<...>;      // 重启服务
  isLoaded: (args) => Promise<boolean>; // 检查服务是否已加载
  readCommand: (env) => Promise<...>;  // 读取命令配置
  readRuntime: (env) => Promise<...>;  // 读取运行时状态
};
```

### 2.2 平台注册表

```typescript
const GATEWAY_SERVICE_REGISTRY = {
  darwin: { /* launchd实现 */ },
  linux: { /* systemd实现 */ },
  win32: { /* schtasks实现 */ },
};
```

**策略模式**：根据平台选择对应实现

---

## 3. 核心方法

### 3.1 readGatewayServiceState()

```typescript
export async function readGatewayServiceState(service, args?): Promise<GatewayServiceState>
// 1. 获取基础环境变量
// 2. 读取服务命令配置
// 3. 并行检查服务是否加载和读取运行时状态
// 4. 返回完整的服务状态对象
```

### 3.2 startGatewayService()

```typescript
export async function startGatewayService(service, args): Promise<GatewayServiceStartResult>
// 1. 读取当前服务状态
// 2. 如果服务未安装，返回missing-install
// 3. 调用restart方法启动服务
// 4. 捕获错误时重新检查状态
```

### 3.3 mergeGatewayServiceEnv()

```typescript
function mergeGatewayServiceEnv(baseEnv, command): GatewayServiceEnv
// 合并基础环境变量和命令配置中的环境变量
// command.environment的优先级更高
```

---

## 4. macOS launchd实现

### 4.1 核心方法

| 方法 | 功能 |
|------|------|
| resolveLaunchAgentLabel() | 解析服务标签 |
| resolveLaunchAgentPlistPath() | 解析plist文件路径 |
| isLaunchAgentLoaded() | 检查服务是否已加载 |
| readLaunchAgentRuntime() | 读取运行时状态 |
| installLaunchAgent() | 安装服务 |
| uninstallLaunchAgent() | 卸载服务 |
| stopLaunchAgent() | 停止服务 |
| restartLaunchAgent() | 重启服务 |

### 4.2 stopLaunchAgent() 核心算法

```typescript
// 1. 执行disable持久禁用KeepAlive/RunAtLoad
// 2. 执行stop停止当前进程
// 3. 等待最多10次探测确认服务已停止
// 4. 如果停止失败，使用bootout回退
```

### 4.3 restartLaunchAgent() 核心算法

```typescript
// 1. 如果当前进程本身就是launchd服务，执行detached handoff
// 2. 清理旧gateway进程
// 3. 执行enable清除disable状态
// 4. 执行kickstart重启
// 5. 如果服务未加载，先bootstrap再retry
```

---

## 5. Linux systemd实现

### 5.1 核心方法

| 方法 | 功能 |
|------|------|
| readSystemdServiceExecStart() | 解析ExecStart命令 |
| parseSystemdShow() | 解析systemctl show输出 |
| execSystemctlUser() | 执行systemctl命令 |
| installSystemdService() | 安装服务 |
| uninstallSystemdService() | 卸载服务 |
| stopSystemdService() | 停止服务 |
| restartSystemdService() | 重启服务 |

### 5.2 execSystemctlUser() 核心逻辑

```typescript
// 1. 解析machine user
// 2. 如果是sudo且有非root用户，使用--machine user@ --user
// 3. 直接执行systemctl --user
// 4. 失败时回退到machine scope
```

---

## 6. Windows schtasks实现

### 6.1 核心方法

| 方法 | 功能 |
|------|------|
| resolveTaskName() | 解析任务名称 |
| buildTaskScript() | 生成批处理脚本 |
| installScheduledTask() | 安装任务 |
| uninstallScheduledTask() | 卸载任务 |
| stopScheduledTask() | 停止任务 |
| restartScheduledTask() | 重启任务 |

### 6.2 activateScheduledTask() 核心逻辑

```typescript
// 1. 尝试更新已存在的任务
// 2. 创建新任务(/Create /SC ONLOGON /RL LIMITED)
// 3. 失败时回退到Startup文件夹方式
```

**回退机制**：从schtasks回退到Startup文件夹

---

## 7. 类型系统

### 7.1 GatewayServiceRuntime

```typescript
type GatewayServiceRuntime = {
  status?: string;           // running/stopped/unknown
  state?: string;           // 平台特定状态
  subState?: string;         // 平台特定子状态
  pid?: number;             // 进程ID
  lastExitStatus?: number;   // 上次退出码
  lastExitReason?: string;   // 上次退出原因
  detail?: string;          // 详细信息
  cachedLabel?: boolean;     // 是否是缓存的标签
  missingUnit?: boolean;     // 服务单元是否缺失
};
```

### 7.2 GatewayServiceState

```typescript
type GatewayServiceState = {
  installed: boolean;  // 是否已安装
  loaded: boolean;     // 是否已加载/启用
  running: boolean;    // 是否正在运行
  env: GatewayServiceEnv;
  command: GatewayServiceCommandConfig | null;
  runtime?: GatewayServiceRuntime;
};
```

---

## 8. 错误处理机制

| 平台 | 检测不可用 | 权限问题 | 超时处理 |
|------|-----------|---------|---------|
| macOS | launchctl print返回非0 | domain does not support | 轮询10次确认停止 |
| Linux | systemctl status失败 | permission denied | systemctl命令级超时 |
| Windows | schtasks /Query失败 | access is denied | 端口释放轮询5秒 |

---

## 9. 核心技术亮点

### 🏆 **架构设计亮点**

1. **策略模式**：
   - GATEWAY_SERVICE_REGISTRY根据平台选择实现

2. **适配器模式**：
   - 统一的GatewayService接口封装平台差异

3. **工厂模式**：
   - resolveGatewayService()动态创建服务实例

4. **回退模式**：
   - Windows从schtasks回退到Startup文件夹

### ⚡ **性能优化亮点**

1. **并行检查**：
   - Promise.all并行检查加载状态和运行时

2. **缓存机制**：
   - Cron表达式缓存
   - mtime变化检测

### 🛡️ **安全设计亮点**

1. **原子替换**：
   - 写临时文件+rename(2)

2. **权限验证**：
   - SUDO_USER检测
   - machine scope回退

---

## 10. 总结

| 能力 | 说明 |
|------|------|
| **跨平台支持** | macOS/Linux/Windows |
| **统一接口** | GatewayService抽象 |
| **安装/卸载** | 各平台原生方式 |
| **启动/停止** | 各平台原生方式 |
| **状态监控** | 运行时状态读取 |
| **错误处理** | 分层错误处理+回退机制 |