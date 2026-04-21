# src/flows/ - 渠道设置和Provider流程详细分析

## 🏗️ 系统架构概述

OpenClaw的flows模块是**配置流程编排系统**，包含渠道设置、Provider配置、模型选择和健康检查等核心流程。

---

## 1. 核心模块结构

```
src/flows/
├── channel-setup.ts        # 渠道设置主入口
├── channel-setup.prompts.ts # 渠道设置的交互提示词
├── channel-setup.status.ts  # 渠道状态收集与展示
├── channel-setup.test.ts   # 渠道设置测试
├── doctor-health.ts        # 健康检查主入口
├── doctor-health-contributions.ts # 健康检查贡献点
├── model-picker.ts          # 模型选择器
├── provider-flow.ts         # Provider设置流程
├── provider-flow.test.ts    # Provider流程测试
├── search-setup.ts          # 搜索设置
└── types.ts                 # 共享类型定义
```

---

## 2. 渠道设置 (channel-setup.ts)

### 2.1 setupChannels 主入口

```typescript
// 核心流程:
// 1. 初始化配置副本(buildFileEntry/chunkMarkdown/cosineSimilarity等)
   - 构建scopedPluginsById Map缓存已解析插件
   - preloadConfiguredExternalPlugins()预加载已配置的外部插件

// 2. 状态收集
   - collectChannelStatus()获取所有渠道当前状态
   - 显示状态提示

// 3. 用户确认阶段
   - 询问是否配置渠道(可跳过)

// 4. 渠道选择阶段
   - 构建渠道列表(核心渠道+已安装插件+目录条目)
   - QuickStart单选模式 vs 循环选择模式
   - handleChannelChoice()处理每个选中渠道

// 5. 后处理
   - onSelection回调
   - maybeConfigureDmPolicies()配置DM策略
   - 返回更新后的配置
```

### 2.2 Hook收集器

```typescript
// createChannelOnboardingPostWriteHookCollector():
// - collect(hook) → 按${channel}:${accountId}存储
// - drain() → 取出所有hook并清空缓存

// runCollectedChannelOnboardingPostWriteHooks():
// - 遍历所有hook依次执行
// - 单个hook失败不影响其他
```

### 2.3 核心辅助函数

| 函数 | 作用 |
|------|------|
| loadScopedChannelPlugin | 加载指定channel的插件,支持快照加载 |
| getVisibleSetupFlowAdapter | 获取channel对应的setup flow adapter |
| preloadConfiguredExternalPlugins | 预加载已配置的外部插件 |
| configureChannel | 调用adapter.configure()执行渠道配置 |
| handleConfiguredChannel | 处理已配置渠道的更新/禁用/删除 |
| enableBundledPluginForSetup | 为指定channel启用内置插件 |
| applySetupResult | 应用配置结果,更新配置和account |
| getChannelEntries | 获取渠道设置条目和可安装目录 |
| refreshStatus | 刷新单个渠道的状态 |

---

## 3. 渠道状态 (channel-setup.status.ts)

### 3.1 collectChannelStatus

```typescript
// 并行收集所有已安装插件的状态:
// 1. Promise.all()并行获取adapter状态
// 2. 构建fallback状态(核心渠道中尚未有状态的)
// 3. 发现插件状态(已安装但未生成状态的目录条目)
// 4. 可安装目录状态(可安装但尚未安装的插件)
// 5. 合并去重(按channel去重)

// 返回: { installedPlugins, catalogEntries, statusByChannel }
```

### 3.2 noteChannelPrimer

```typescript
// 显示渠道引导说明:
// - DM安全策略(默认配对)
// - 配对码审批命令
// - 公开DMs配置要求
// - 多用户DMs会话隔离配置
// - 末尾列出所有可用渠道
```

### 3.3 resolveQuickstartDefault

```typescript
// 遍历所有渠道状态,找quickstartScore最高的渠道
// 返回得分最高的channel ID,无则返回undefined
```

---

## 4. 渠道提示词 (channel-setup.prompts.ts)

### 4.1 promptConfiguredAction

```typescript
// 已配置渠道操作选择
// 返回: "update" | "disable" | "delete" | "skip"
// 根据supportsDisable/supportsDelete动态构建选项
```

### 4.2 maybeConfigureDmPolicies

```typescript
// 1. 收集所有选中渠道的DM策略
// 2. 询问是否配置DM策略
// 3. 对每个策略提示选择(pairing/allowlist/open/disabled)
// 4. 对allowlist类型提示配置允许列表
```

---

## 5. Provider流程 (provider-flow.ts)

### 5.1 resolveProviderSetupFlowContributions

```typescript
// 核心逻辑:
// 1. resolveProviderWizardOptions()获取原始选项
// 2. 按scope过滤(默认scope为text-inference)
// 3. 为每个选项构建ProviderSetupFlowContribution
//    - 按groupId分组(provider级别)
//    - 附加provider的文档路径
//    - 按label排序
```

### 5.2 resolveProviderModelPickerFlowContributions

```typescript
// 1. resolveProviderModelPickerEntries()获取模型条目
// 2. 从provider-plugin:前缀中提取provider ID
// 3. 为每个条目构建贡献,附加provider文档
```

### 5.3 resolveProviderDocsById

```typescript
// 1. resolvePluginProviders()获取所有provider插件
// 2. 过滤有docsPath的provider
// 3. 返回providerId → docsPath的Map
```

---

## 6. 模型选择器 (model-picker.ts)

### 6.1 promptDefaultModel 核心算法

```typescript
// 1. 模型目录加载(loadModelCatalog())
// 2. 模型过滤:
//    - 构建模型别名索引buildModelAliasIndex()
//    - 根据allowlist过滤(buildAllowedModelSet())
//    - maybeFilterModelsByProvider()过滤provider
// 3. 选项构建:
//    - "Keep current"选项(如果allowKeep)
//    - "Enter model manually"选项(如果includeManual)
//    - provider plugin setup选项
//    - 遍历过滤后的模型添加选项,包含auth缺失提示
// 4. 初始值确定:
//    - 默认保持当前配置
//    - 首选provider且当前模型不属于首选 → 选择该provider第一个模型
// 5. 选择处理:
//    - "Keep" → 返回空对象
//    - "Manual" → promptManualModel()
//    - "provider-plugin:" → maybeHandleProviderPluginSelection()
//    - 普通模型 → runProviderModelSelectedHook()
```

### 6.2 promptModelAllowlist

```typescript
// 1. 目录为空且无允许键时 → 直接文本输入
// 2. 否则多选模式构建选项
// 3. 补充不在目录中但已配置的键
// 4. 支持清明白名单确认
```

### 6.3 applyModelAllowlist/applyModelFallbacksFromSelection

```typescript
// applyModelAllowlist:
// - 清空模型列表时删除agents.defaults.models键
// - 否则保留现有模型的alias配置,只更新键列表

// applyModelFallbacksFromSelection:
// - 模型数量≤1时直接返回原配置
// - 检查primary model是否在选择列表中
// - 将选择列表(除primary外)作为fallbacks设置
```

---

## 7. 健康检查 (doctor-health.ts + doctor-health-contributions.ts)

### 7.1 doctorCommand 主流程

```typescript
// 1. 创建doctor prompter,打印wizard头
// 2. resolveOpenClawPackageRoot()解析包根目录
// 3. maybeOfferUpdateBeforeDoctor()检查更新
// 4. 平台修复: UI协议新鲜度修复,源码安装问题记录
// 5. loadAndMaybeMigrateDoctorConfig()加载/迁移配置
// 6. runDoctorHealthContributions(ctx)执行所有检查
```

### 7.2 27个健康检查项

| ID | 标签 | 核心检查内容 |
|----|------|-------------|
| doctor:gateway-config | Gateway config | gateway.mode设置;auth mode模糊 |
| doctor:auth-profiles | Auth profiles | OAuth profile ID修复;健康检查 |
| doctor:claude-cli | Claude CLI | Claude CLI健康状态 |
| doctor:gateway-auth | Gateway auth | token auth配置;生成token提议 |
| doctor:legacy-state | Legacy state | 旧状态迁移检测和执行 |
| doctor:legacy-plugin-manifests | Legacy plugin manifests | 插件清单合约修复 |
| doctor:bundled-plugin-runtime-deps | Bundled plugin runtime deps | 内置插件运行时依赖检查 |
| doctor:state-integrity | State integrity | 状态完整性检查 |
| doctor:session-locks | Session locks | 会话锁健康检查 |
| doctor:legacy-cron | Legacy cron | 旧cron store修复 |
| doctor:sandbox | Sandbox | 沙箱镜像修复;范围警告 |
| doctor:gateway-services | Gateway services | 额外服务扫描;服务配置修复 |
| doctor:startup-channel-maintenance | Startup channel maintenance | 渠道插件启动维护 |
| doctor:security | Security | 安全警告 |
| doctor:browser | Browser | Chrome MCP浏览器就绪状态 |
| doctor:oauth-tls | OAuth TLS | OpenAI OAuth TLS前置条件 |
| doctor:hooks-model | Hooks model | hooks.gmail.model有效性验证 |
| doctor:systemd-linger | systemd linger | systemd linger配置(仅Linux local) |
| doctor:workspace-status | Workspace status | 工作区状态 |
| doctor:bootstrap-size | Bootstrap size | 引导文件大小 |
| doctor:shell-completion | Shell completion | Shell补全 |
| doctor:gateway-health | Gateway health | Gateway健康探测;内存探测 |
| doctor:memory-search | Memory search | 记忆召回/搜索健康 |
| doctor:gateway-daemon | Gateway daemon | Gateway守护进程修复 |
| doctor:write-config | Write config | 配置写入 |
| doctor:workspace-suggestions | Workspace suggestions | 工作区备份提示;记忆系统建议 |
| doctor:final-config-validation | Final config validation | 最终配置校验 |

---

## 8. 类型系统 (types.ts)

### 8.1 核心类型

```typescript
FlowContributionKind = "channel" | "core" | "provider" | "search"
FlowContributionSurface = "auth-choice" | "health" | "model-picker" | "setup"
```

### 8.2 辅助函数

| 函数 | 功能 |
|------|------|
| mergeFlowContributions | 贡献合并,primary为主,fallbacks补充 |
| sortFlowContributionsByLabel | 按option.label排序,再按option.value |

---

## 9. 架构特点

| 特点 | 实现 |
|------|------|
| **闭包封装状态** | setupChannels()将所有内部状态封装在单次调用 |
| **贡献点模式** | doctor-health-contributions.ts使用贡献点注册 |
| **懒加载runtime** | createLazyRuntimeSurface懒加载重量级模块 |
| **并行+顺序混合** | 状态收集Promise.all并行,整体流程顺序 |
| **容错设计** | 健康检查单项失败不影响整体 |
| **类型安全** | FlowContribution泛型约束kind和surface组合 |