# src/commands/ - CLI命令实现详细分析

## 🏗️ 系统架构概述

OpenClaw的commands目录包含所有CLI命令实现，是用户可见的核心功能入口。核心模块包括Doctor诊断、Onboard接入引导、Sessions清理、Health健康检查和配置向导。

---

## 1. 核心模块结构

```
src/commands/
├── doctor.ts                     # Doctor诊断命令主入口
├── doctor-health.ts              # 健康检查主入口
├── doctor-health-contributions.ts # 健康检查贡献点
├── onboard-custom.ts             # 自定义接入引导
├── sessions-cleanup.ts           # 会话清理
├── health.ts                     # 系统健康检查
├── configure.wizard.ts           # 配置向导
├── tasks.ts                      # 任务管理命令
├── message-format.ts             # 消息格式化
├── status.command-sections.ts    # 状态命令分组
└── agents.commands.*.ts          # Agent相关命令
```

---

## 2. Doctor诊断命令 (doctor.ts / doctor-health.ts)

### 2.1 doctorCommand - 主导入方法

```typescript
export async function doctorCommand(
  runtime: RuntimeEnv = defaultRuntime,
  options: DoctorOptions = {},
)
```

**功能**：openclaw doctor命令的主入口

**核心算法**：
1. **初始化阶段**：创建诊断提示器，打印向导头部
2. **版本检查**：调用maybeOfferUpdateBeforeDoctor检查更新
3. **UI协议修复**：调用maybeRepairUiProtocolFreshness修复新鲜度
4. **安装问题检测**：调用noteSourceInstallIssues记录源码安装问题
5. **平台优化提示**：调用noteStartupOptimizationHints输出优化建议
6. **配置加载与迁移**：调用loadAndMaybeMigrateDoctorConfig
7. **健康检查贡献**：调用runDoctorHealthContributions运行各类检查
8. **输出完成信息**：打印"Doctor complete."

**错误处理**：
- 更新处理：如果updateResult.handled为true，直接返回
- WizardCancelledError由prompter抛出，被上层捕获

---

### 2.2 27个健康检查项

| ID | 标签 | 核心检查内容 |
|----|------|-------------|
| doctor:gateway-config | Gateway config | gateway.mode设置；auth mode模糊 |
| doctor:auth-profiles | Auth profiles | OAuth profile ID修复；健康检查 |
| doctor:claude-cli | Claude CLI | Claude CLI健康状态 |
| doctor:gateway-auth | Gateway auth | token auth配置；生成token提议 |
| doctor:legacy-state | Legacy state | 旧状态迁移检测和执行 |
| doctor:legacy-plugin-manifests | Legacy plugin manifests | 插件清单合约修复 |
| doctor:bundled-plugin-runtime-deps | Bundled plugin runtime deps | 内置插件运行时依赖检查 |
| doctor:state-integrity | State integrity | 状态完整性检查 |
| doctor:session-locks | Session locks | 会话锁健康检查 |
| doctor:legacy-cron | Legacy cron | 旧cron store修复 |
| doctor:sandbox | Sandbox | 沙箱镜像修复；范围警告 |
| doctor:gateway-services | Gateway services | 额外服务扫描；服务配置修复 |
| doctor:startup-channel-maintenance | Startup channel maintenance | 渠道插件启动维护 |
| doctor:security | Security | 安全警告 |
| doctor:browser | Browser | Chrome MCP浏览器就绪状态 |
| doctor:oauth-tls | OAuth TLS | OpenAI OAuth TLS前置条件 |
| doctor:hooks-model | Hooks model | hooks.gmail.model有效性验证 |
| doctor:systemd-linger | systemd linger | systemd linger配置（仅Linux local） |
| doctor:workspace-status | Workspace status | 工作区状态 |
| doctor:bootstrap-size | Bootstrap size | 引导文件大小 |
| doctor:shell-completion | Shell completion | Shell补全 |
| doctor:gateway-health | Gateway health | Gateway健康探测；内存探测 |
| doctor:memory-search | Memory search | 记忆召回/搜索健康 |
| doctor:gateway-daemon | Gateway daemon | Gateway守护进程修复 |
| doctor:write-config | Write config | 配置写入 |
| doctor:workspace-suggestions | Workspace suggestions | 工作区备份提示；记忆系统建议 |
| doctor:final-config-validation | Final config validation | 最终配置校验 |

---

## 3. Onboard接入引导 (onboard-custom.ts)

### 3.1 核心类型

```typescript
type CustomApiCompatibility = "openai" | "anthropic"

type CustomApiResult = {
  config: OpenClawConfig
  providerId?: string
  modelId?: string
  providerIdRenamedFrom?: string
}
```

---

### 3.2 applyCustomApiConfig

```typescript
export function applyCustomApiConfig(params: ApplyCustomApiConfigParams): CustomApiResult
```

**功能**：将用户输入的自定义API提供者配置应用到OpenClaw配置

**核心算法**：
1. **URL验证**：检查baseUrl是否为合法URL格式
2. **Azure检测**：判断是否为Azure AI Foundry或Azure OpenAI URL
3. **Provider ID解析**：调用resolveCustomProviderId生成唯一ID
4. **别名验证**：调用resolveAliasError检查别名冲突
5. **模型配置构建**：
   - Azure模型使用更大的上下文窗口（400k）和最大令牌（16k）
   - 非Azure模型使用默认配置
   - 如果已存在同名模型则合并，否则添加新模型
6. **主模型设置**：调用applyPrimaryModel
7. **推理模型特殊处理**：如果是Azure推理模型，设置thinking参数
8. **别名应用**：如果提供了别名，更新配置中的模型别名映射

**错误码**：
- missing_required：缺少必需参数
- invalid_compatibility：无效的兼容性类型
- invalid_base_url：无效的基础URL
- invalid_model_id：无效的模型ID
- invalid_provider_id：无效的提供者ID
- invalid_alias：无效的别名

---

### 3.3 promptCustomApiConfig

```typescript
export async function promptCustomApiConfig(params: {
  prompter: WizardPrompter
  runtime: RuntimeEnv
  config: OpenClawConfig
  secretInputMode?: SecretInputMode
}): Promise<CustomApiResult>
```

**功能**：通过交互式向导提示用户输入自定义API配置

**核心流程**：
1. 收集基础信息：baseUrl和API key
2. 选择兼容性：OpenAI/Anthropic/自动检测
3. 输入模型ID
4. 自动检测循环（当选择Unknown时）：
   - 先尝试OpenAI风格请求验证
   - 失败则尝试Anthropic风格请求验证
   - 都失败则提示修改
5. 验证循环：对选择的兼容性进行实际API调用验证
6. 提供者ID输入：使用URL生成的默认ID，允许自定义
7. 别名输入（可选）：允许设置模型别名
8. 应用配置：调用applyCustomApiConfig
9. 冲突处理：如果ID冲突，提示用户

---

## 4. Sessions清理 (sessions-cleanup.ts)

### 4.1 SessionsCleanupOptions

```typescript
type SessionsCleanupOptions = {
  store?: string           // 存储路径
  agent?: string          // Agent ID
  allAgents?: boolean     // 是否清理所有Agent
  dryRun?: boolean        // 是否仅预览
  enforce?: boolean       // 是否强制执行
  activeKey?: string      // 活动会话键
  json?: boolean          // 是否输出JSON
  fixMissing?: boolean    // 是否修复缺失文件
}
```

---

### 4.2 sessionsCleanupCommand

```typescript
export async function sessionsCleanupCommand(
  opts: SessionsCleanupOptions,
  runtime: RuntimeEnv
)
```

**功能**：执行会话存储的清理操作

**核心算法**：

**Phase 1：预览（Dry Run）**
1. 调用resolveMaintenanceConfig获取维护配置
2. 对每个目标存储调用previewStoreCleanup：
   - pruneMissingTranscriptEntries：修复缺失的转录文件
   - pruneStaleEntries：标记过期条目
   - capEntryCount：标记超出数量限制的条目
   - enforceSessionDiskBudget：计算磁盘预算超限需要驱逐的条目
3. 如果是dry-run模式，输出计划操作并返回

**Phase 2：执行（Enforce）**
1. 对每个目标存储调用updateSessionStore
2. 传入维护配置和回调函数
3. onMaintenanceApplied回调接收实际执行的报告
4. 加载执行后的存储状态
5. 构建并返回执行摘要

---

## 5. Health健康检查 (health.ts)

### 5.1 HealthSummary

```typescript
type HealthSummary = {
  ok: true
  ts: number
  durationMs: number
  channels: Record<string, ChannelHealthSummary>
  channelOrder: string[]
  channelLabels: Record<string, string>
  heartbeatSeconds: number
  defaultAgentId: string
  agents: AgentHealthSummary[]
  sessions: {
    path: string
    count: number
    recent: Array<{ key: string; updatedAt: number | null; age: number | null }>
  }
}
```

---

### 5.2 healthCommand

```typescript
export async function healthCommand(
  opts: { json?: boolean; timeoutMs?: number; verbose?: boolean; config?: OpenClawConfig },
  runtime: RuntimeEnv,
)
```

**功能**：执行系统健康检查

**核心算法**：

**Phase 1：获取健康快照**
- 通过callGateway RPC调用获取网关健康摘要
- 如果启用verbose模式，探测每个渠道账户

**Phase 2：JSON输出模式**
- 如果指定--json，直接将摘要写入运行时JSON

**Phase 3：人类可读输出模式**
1. 调试信息（如果启用OPENCLAW_DEBUG_HEALTH）
2. 渠道状态行：使用formatHealthChannelLines格式化
3. 代理信息：列出所有代理（默认代理标记为(default)）
4. 会话存储信息：显示路径、条目数、最近5个会话

**错误处理**：
- fatal标志始终为false
- 网关不可达时通过callGateway错误处理
- 渠道探测错误被捕获并记录

---

## 6. 配置向导 (configure.wizard.ts)

### 6.1 runConfigureWizard

```typescript
export async function runConfigureWizard(
  opts: ConfigureWizardParams,
  runtime: RuntimeEnv = defaultRuntime,
)
```

**功能**：运行交互式配置向导

**核心算法**：

**Phase 0：初始化**
1. 显示intro欢迎信息
2. 创建clack prompter
3. 读取配置文件快照
4. 检测现有配置并显示摘要

**Phase 1：网关模式选择**
- 选项：local（本机）或remote（远程）
- 如果选择remote，配置远程网关并返回

**Phase 2：配置节处理**

| 节 | 处理函数 | 功能 |
|---|---|---|
| workspace | configureWorkspace | 设置工作区目录 |
| model | promptAuthConfig | 配置模型提供商认证 |
| web | promptWebToolsConfig | 配置web_search和web_fetch |
| gateway | promptGatewayConfig | 配置网关参数 |
| channels | configureChannelsSection | 配置/移除渠道 |
| plugins | configurePluginConfig | 配置插件 |
| skills | setupSkills | 设置技能 |
| daemon | maybeInstallDaemon | 安装守护进程 |
| health | runGatewayHealthCheck | 运行网关健康检查 |

**Phase 3：完成**
1. 确保Control UI资源已构建
2. 探测网关可达性
3. 显示Web UI和Gateway WS链接
4. 输出"Configure complete."

---

## 7. 错误处理机制总结

| 模块 | 错误类型 | 处理策略 |
|---|---|---|
| doctor.ts | WizardCancelledError | 捕获后调用runtime.exit(1) |
| onboard-custom.ts | CustomApiError | 验证阶段抛出，调用方捕获处理 |
| sessions-cleanup.ts | 内部异常 | updateSessionStore内部处理 |
| health.ts | 网关调用错误 | 通过callGateway统一处理 |
| configure.wizard.ts | WizardCancelledError | 捕获后调用runtime.exit(1) |

---

## 8. 关键设计模式

1. **渐进式验证**：promptCustomApiConfig中，先收集数据再验证，验证失败可重试
2. **Dry-Run模式**：sessions-cleanup使用预览-执行两阶段设计
3. **动态导入**：buildSessionSummary使用await import()延迟加载
4. **配置快照**：configure.wizard读取配置快照，支持原子性配置更新
5. **健康探测**：通过网关RPC委托给网关进程执行
