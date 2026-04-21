# src/wizard/ - 设置向导系统详细分析

## 🏗️ 系统架构概述

OpenClaw的设置向导系统是**用户首次配置的核心入口**，通过分步流程引导用户完成Gateway、通道、插件等关键配置。

---

## 1. 核心模块结构

```
src/wizard/
├── setup.ts                  # 设置向导主入口
├── session.ts               # 向导会话状态管理
├── setup.gateway-config.ts  # Gateway配置向导
├── setup.plugin-config.ts   # 插件配置向导
├── clack-prompter.ts        # 命令行交互层
├── prompts.ts               # 向导提示器接口定义
├── setup.finalize.ts        # 向导完成处理
├── setup.completion.ts      # Shell自动补全
├── setup.secret-input.ts    # 密钥输入处理
└── setup.types.ts          # 类型定义
```

---

## 2. 设置向导主流程 (setup.ts)

### 2.1 runSetupWizard - 主入口方法

```typescript
export async function runSetupWizard(opts, runtime, prompter)
// 参数：
// - opts: OnboardOptions - 向导选项
// - runtime: RuntimeEnv - 运行时环境
// - prompter: WizardPrompter - 提示器接口

// 核心流程：
// 1. 风险确认 requireRiskAcknowledgement
// 2. 配置加载与验证
// 3. 流选择 QuickStart/Advanced
// 4. 现有配置处理 Keep/Modify/Reset
// 5. 认证选择
// 6. Gateway配置 configureGatewayForSetup
// 7. 通道设置 setupChannels
// 8. 搜索设置 setupSearch
// 9. 技能设置 setupSkills
// 10. 插件配置 setupPluginConfig
// 11. 完成处理 finalizeSetupWizard
```

### 2.2 核心方法

| 方法 | 功能 |
|------|------|
| resolveAuthChoiceModelSelectionPolicy | 认证选择模型策略解析 |
| requireRiskAcknowledgement | 风险确认 |
| resolveAuthChoiceProvider | 认证选择提供商解析 |
| configureGatewayForSetup | 配置Gateway |
| setupChannels | 设置通道 |
| setupSearch | 设置搜索 |
| setupSkills | 设置技能 |
| finalizeSetupWizard | 完成向导 |

---

## 3. 会话状态管理 (session.ts)

### 3.1 WizardSession 核心类

```typescript
class WizardSession {
  private currentStep: WizardStep | null;
  private stepDeferred: Deferred | null;
  private pendingTerminalResolution = false;
  private answerDeferred = new Map();
  private status: WizardSessionStatus;
  private error: string | undefined;

  // 核心方法
  async next(): Promise<WizardNextResult>  // 获取下一个步骤
  async answer(stepId: string, value: unknown): Promise<void>  // 提交答案
  cancel(): void  // 取消会话
  pushStep(step: WizardStep): void  // 推送步骤
  async awaitAnswer(step: WizardStep): Promise<unknown>  // 等待输入
  getStatus(): WizardSessionStatus  // 获取状态
  getError(): string | undefined  // 获取错误
}
```

### 3.2 状态流转

```
running → done (正常完成)
       → cancelled (用户取消)
       → error (发生错误)
```

### 3.3 WizardSessionPrompter 实现

将 WizardPrompter 接口适配到 WizardSession，实现所有提示方法。

---

## 4. Gateway配置向导 (setup.gateway-config.ts)

### 4.1 configureGatewayForSetup

```typescript
export async function configureGatewayForSetup(opts): Promise<ConfigureGatewayResult>
// 配置项：
// - port: 端口
// - bind: 绑定模式 (loopback/lan/auto/custom/tailnet)
// - authMode: 认证模式 (token/password)
// - tailscaleMode: Tailscale模式 (off/serve/funnel)
// - gatewayToken: 网关令牌

// 约束逻辑：
// - Tailscale需要loopback绑定
// - Funnel需要密码认证
// - 危险命令默认拒绝
```

### 4.2 关键约束

| 约束 | 条件 | 处理 |
|------|------|------|
| Tailscale安全 | tailscaleMode !== "off" | 强制bind="loopback" |
| Funnel安全 | tailscaleMode === "funnel" | 强制authMode="password" |
| 危险命令 | 新Gateway | 默认拒绝高危命令 |

---

## 5. 插件配置向导 (setup.plugin-config.ts)

### 5.1 核心方法

| 方法 | 功能 |
|------|------|
| discoverConfigurablePlugins | 发现可配置插件 |
| discoverUnconfiguredPlugins | 发现未配置插件 |
| promptPluginFields | 提示插件字段配置 |
| setupPluginConfig | Onboard插件配置入口 |
| configurePluginConfig | Configure插件配置入口 |

### 5.2 字段类型处理

| Schema类型 | UI组件 | 处理逻辑 |
|------------|--------|---------|
| enum | select | 下拉选择 |
| boolean | confirm | 确认框 |
| array | text | 逗号分隔输入 |
| string/number | text | 文本输入 |
| sensitive | note | 跳过，提示用命令行 |

---

## 6. 命令行交互层 (clack-prompter.ts)

### 6.1 createClackPrompter

将 WizardPrompter 接口适配到 @clack/prompts 库：

```typescript
select: async (params) => guardCancel(await select({...}))
multiselect: async (params) => {
  if (params.searchable) {
    // 可搜索多选
    return guardCancel(await autocompleteMultiselect({...}))
  }
  return guardCancel(await multiselect({...}))
}
progress: (label) => {
  const spin = spinner()
  return {
    update: (message) => spin.message(...),
    stop: (message) => spin.stop(...),
  }
}
```

### 6.2 辅助函数

| 函数 | 功能 |
|------|------|
| guardCancel | 取消守卫，将Cancel转为WizardCancelledError |
| tokenizedOptionFilter | 令牌化搜索过滤 |

---

## 7. 向导提示器接口 (prompts.ts)

### 7.1 核心接口

```typescript
type WizardPrompter = {
  intro: (title: string) => Promise<void>
  outro: (message: string) => Promise<void>
  note: (message: string, title?: string) => Promise<void>
  select: <T>(params) => Promise<T>
  multiselect: <T>(params) => Promise<T[]>
  text: (params) => Promise<string>
  confirm: (params) => Promise<boolean>
  progress: (label: string) => WizardProgress
}
```

### 7.2 WizardCancelledError

```typescript
class WizardCancelledError extends Error {
  constructor(message = "wizard cancelled") {
    super(message)
    this.name = "WizardCancelledError"
  }
}
```

---

## 8. 完成处理 (setup.finalize.ts)

### 8.1 finalizeSetupWizard 流程

```
1. Systemd检查 (Linux)
2. Gateway服务安装
3. 健康检查 (15秒超时)
4. Control UI准备
5. 启动选项 (TUI/Web UI/Later)
6. Web Search配置总结
```

### 8.2 启动选项

| 选项 | 说明 |
|------|------|
| TUI启动 | 调用runTui启动终端UI |
| Web UI启动 | 调用openUrl打开浏览器 |
| Later | 稍后启动 |

---

## 9. Shell自动补全 (setup.completion.ts)

### 9.1 setupWizardShellCompletion

```typescript
// 处理场景：
// - 慢速动态模式 → 自动升级到缓存版本
// - Profile有但缓存无 → 自动生成缓存
// - 无补全 → QuickStart自动安装
// - 已有补全和缓存 → 无操作
```

---

## 10. 架构设计模式

### 🏆 设计模式

1. **策略模式**：QuickStart vs Advanced流通过WizardFlow区分
2. **迭代器模式**：WizardSession使用Deferred实现步骤迭代
3. **适配器模式**：WizardSessionPrompter适配WizardPrompter到WizardSession
4. **装饰器模式**：clack-prompter为@clack/prompts添加样式装饰

### ⚡ 错误处理机制

| 错误类型 | 处理方式 |
|---------|---------|
| 用户取消 | WizardCancelledError → 清理状态 |
| 配置无效 | 显示问题列表 + 建议doctor |
| 密钥解析失败 | 显示友好错误信息 |
| Gateway不可达 | 根据安装选项提示后续步骤 |

---

## 11. 总结

| 能力 | 说明 |
|------|------|
| **双流模式** | QuickStart/Advanced |
| **会话管理** | 状态机驱动步骤 |
| **Gateway配置** | 跨平台服务管理 |
| **插件配置** | UI提示+字段验证 |
| **Shell补全** | 自动安装配置 |
| **密钥管理** | SecretRef引用支持 |