# OpenClaw 插件系统架构分析

## 一、核心目录结构

```
src/plugins/           # 核心插件加载、发现、注册机制
src/plugin-sdk/        # SDK 定义，插件的公共入口
extensions/            # 100个bundled插件的workspace树
```

---

## 二、插件发现与加载机制

### 2.1 发现流程 (`src/plugins/discovery.ts`)

插件发现是由 `discoverOpenClawPlugins()` 函数执行的：

- **扫描路径优先级**：`config` > `workspace` > `global` > `bundled`
- **缓存策略**：1000ms 缓存窗口，collapse bursty reloads
- **忽略目录**：`.git`, `node_modules`, `dist`, `build`, `coverage` 等
- **插件候选文件格式**：`.ts`, `.js`, `.mts`, `.cts`, `.mjs`, `.cjs`

**关键类型** `PluginCandidate`:

```typescript
export type PluginCandidate = {
  idHint: string;
  source: string;        // 插件入口路径
  setupSource?: string;  // 可选的setup-only入口
  rootDir: string;
  origin: PluginOrigin;  // "config" | "workspace" | "global" | "bundled"
  format?: PluginFormat;
  bundleFormat?: PluginBundleFormat;
  packageName?: string;
  packageVersion?: string;
  bundledManifest?: PluginManifest;
};
```

---

### 2.2 Manifest 注册表 (`src/plugins/manifest-registry.ts`)

`loadPluginManifestRegistry()` 是核心入口函数，它：

1. 调用 `discoverOpenClawPlugins()` 收集所有候选
2. 对每个候选调用 `loadPluginManifest()` 解析 `openclaw.plugin.json`
3. 按 `PLUGIN_ORIGIN_RANK` 优先级去重（config最高，bundled最低）
4. 合并 `configSchema`、`channelConfigs` 等

**PluginManifestRecord** 是最终解析结果的标准化形式：

```typescript
export type PluginManifestRecord = {
  id: string;
  name?: string;
  description?: string;
  version?: string;
  enabledByDefault?: boolean;
  autoEnableWhenConfiguredProviders?: string[];
  legacyPluginIds?: string[];
  channels: string[];      // 支持的channel能力列表
  providers: string[];       // 提供商ID列表
  modelSupport?: PluginManifestModelSupport;  // 模型前缀匹配
  cliBackends: string[];
  contracts?: PluginManifestContracts;  // 能力契约
  configSchema?: Record<string, unknown>;
  origin: PluginOrigin;
  rootDir: string;
  manifestPath: string;
  // ...
};
```

---

## 三、Manifest 机制 (`openclaw.plugin.json`)

每个插件根目录必须有 `openclaw.plugin.json` 文件。

以 `extensions/openai/openclaw.plugin.json` 为例：

```json
{
  "id": "openai",
  "enabledByDefault": true,
  "providers": ["openai", "openai-codex"],
  "modelSupport": {
    "modelPrefixes": ["gpt-", "o1", "o3", "o4"]
  },
  "cliBackends": ["codex-cli"],
  "providerAuthEnvVars": {
    "openai": ["OPENAI_API_KEY"]
  },
  "providerAuthChoices": [
    {
      "provider": "openai-codex",
      "method": "oauth",
      "choiceId": "openai-codex",
      "choiceLabel": "OpenAI Codex (ChatGPT OAuth)",
      "groupId": "openai",
      "groupLabel": "OpenAI"
    },
    {
      "provider": "openai",
      "method": "api-key",
      "choiceId": "openai-api-key",
      "optionKey": "openaiApiKey",
      "cliFlag": "--openai-api-key",
      "cliDescription": "OpenAI API key"
    }
  ],
  "contracts": {
    "speechProviders": ["openai"],
    "realtimeTranscriptionProviders": ["openai"],
    "realtimeVoiceProviders": ["openai"],
    "mediaUnderstandingProviders": ["openai", "openai-codex"],
    "imageGenerationProviders": ["openai"],
    "videoGenerationProviders": ["openai"]
  },
  "configSchema": { "type": "object", "properties": { ... } }
}
```

**关键字段说明**：

- `id`: 插件唯一标识符
- `enabledByDefault`: 是否默认启用
- `autoEnableWhenConfiguredProviders`: 配置了某些provider时自动启用
- `providers`: 该插件提供的Provider ID列表
- `modelSupport.modelPrefixes`: 模型ID前缀，用于路由
- `contracts`: 该插件声明的能力契约（speech/realtime-voice/media-understanding等）
- `providerAuthChoices`: 该插件的认证方式定义

---

## 四、Plugin SDK 入口点 (`src/plugin-sdk/`)

### 4.1 核心入口函数

`**definePluginEntry()`** (`plugin-entry.ts:181`)：
用于非Channel插件（Provider、Tool、Command、Service等）

```typescript
export function definePluginEntry({
  id, name, description, kind, configSchema,
  reload, nodeHostCommands, securityAuditCollectors,
  register,
}: DefinePluginEntryOptions): DefinedPluginEntry
```

`**defineChannelPluginEntry()**` (`core.ts:365`)：
用于Channel插件，继承channel capability wiring

```typescript
export function defineChannelPluginEntry({
  id, name, description, plugin, configSchema,
  setRuntime, registerCliMetadata, registerFull,
}: DefineChannelPluginEntryOptions): DefinedChannelPluginEntry
```

---

### 4.2 Provider Entry 辅助函数

`src/plugin-sdk/provider-entry.ts` 提供了 `defineSingleProviderPlugin()` 简化Provider插件定义：

```typescript
export type SingleProviderPluginOptions = {
  id: string;
  name: string;
  description: string;
  configSchema?: OpenClawPluginConfigSchema | (() => OpenClawPluginConfigSchema);
  provider?: {
    id?: string;
    label: string;
    docsPath: string;
    aliases?: string[];
    envVars?: string[];
    auth?: SingleProviderPluginApiKeyAuthOptions[];
    catalog: SingleProviderPluginCatalogOptions;
  } & Omit<ProviderPlugin, "id" | "label" | "docsPath" | "aliases" | "envVars" | "auth" | "catalog">;
  register?: (api: OpenClawPluginApi) => void;
};
```

---

## 五、OpenClawPluginApi —— 插件注册API

`src/plugins/types.ts:1869` 定义了插件可用的完整API：

```typescript
export type OpenClawPluginApi = {
  id: string;
  name: string;
  version?: string;
  description?: string;
  source: string;
  registrationMode: PluginRegistrationMode;  // "full" | "setup-only" | "setup-runtime" | "cli-metadata"
  config: OpenClawConfig;
  runtime: PluginRuntime;  // 受信任的进程内运行时助手

  // 注册能力
  registerTool(tool, opts?): void;
  registerHook(events, handler, opts?): void;
  registerHttpRoute(params): void;
  registerChannel(registration): void;       // 频道插件
  registerGatewayMethod(method, handler, opts?): void;
  registerCli(registrar, opts?): void;
  registerService(service): void;

  // Provider注册
  registerProvider(provider): void;             // 文本推理Provider
  registerSpeechProvider(provider): void;       // 语音合成Provider
  registerRealtimeTranscriptionProvider(provider): void;  // 实时转录Provider
  registerRealtimeVoiceProvider(provider): void;  // 实时语音Provider
  registerMediaUnderstandingProvider(provider): void;
  registerImageGenerationProvider(provider): void;
  registerVideoGenerationProvider(provider): void;
  registerMusicGenerationProvider(provider): void;
  registerWebFetchProvider(provider): void;
  registerWebSearchProvider(provider): void;

  // 内存/上下文引擎
  registerMemoryCapability(capability): void;
  registerContextEngine(id, factory): void;

  // 命令和交互
  registerCommand(command): void;
  registerInteractiveHandler(registration): void;

  // Hook系统
  on<K extends PluginHookName>(hookName, handler, opts?): void;

  resolvePath(input: string): string;
};
```

---

## 六、Provider 系统完整分析

### 6.1 Provider 是什么

Provider 是插件注册的一种**文本推理能力**。每个Provider定义了：

1. **认证方式** (`auth`): API Key / OAuth / CLI / Token 等
2. **模型目录** (`catalog`): 支持的模型列表
3. **一系列Hooks**: 参与模型解析、传输、认证、replay等生命周期

---

### 6.2 ProviderPlugin 类型 (`src/plugins/types.ts:1051`)

```typescript
export type ProviderPlugin = {
  id: string;
  pluginId?: string;
  label: string;
  docsPath?: string;
  aliases?: string[];           // 用户可见的别名
  hookAliases?: string[];       // 仅内部hook查找用
  envVars?: string[];

  // 认证
  auth: ProviderAuthMethod[];

  // 模型目录
  catalog?: ProviderPluginCatalog;  // 动态catalog
  discovery?: ProviderPluginDiscovery;  // 旧版catalog别名

  // 模型解析Hooks
  resolveDynamicModel?(ctx): ProviderRuntimeModel | null;
  prepareDynamicModel?(ctx): Promise<void>;  // async预热
  normalizeModelId?(ctx): string | null;
  normalizeResolvedModel?(ctx): ProviderRuntimeModel | null;
  normalizeTransport?(ctx): { api?; baseUrl? } | null;
  normalizeConfig?(ctx): ModelProviderConfig | null;

  // Replay/Compaction策略
  buildReplayPolicy?(ctx): ProviderReplayPolicy | null;
  sanitizeReplayHistory?(ctx): AgentMessage[] | null;
  validateReplayTurns?(ctx): AgentMessage[] | null;
  normalizeToolSchemas?(ctx): AnyAgentTool[] | null;
  inspectToolSchemas?(ctx): ProviderToolSchemaDiagnostic[] | null;

  // 推理Hooks
  prepareExtraParams?(ctx): Record<string, unknown> | null;
  createStreamFn?(ctx): StreamFn | null;  // 自定义传输
  wrapStreamFn?(ctx): StreamFn | null;    // 包装器

  // 运行时认证
  prepareRuntimeAuth?(ctx): ProviderPreparedRuntimeAuth | null;
  resolveUsageAuth?(ctx): ProviderResolvedUsageAuth | null;
  fetchUsageSnapshot?(ctx): ProviderUsageSnapshot | null;

  // Thinking策略
  isBinaryThinking?(ctx): boolean;
  supportsXHighThinking?(ctx): boolean;
  resolveDefaultThinkingLevel?(ctx): "off" | "minimal" | "low" | "medium" | "high" | "xhigh" | "adaptive" | null;

  // 错误处理
  matchesContextOverflowError?(ctx): boolean;
  classifyFailoverReason?(ctx): FailoverReason | null;

  // 目录增强
  augmentModelCatalog?(ctx): ModelCatalogEntry[] | null;
  suppressBuiltInModel?(ctx): ProviderBuiltInModelSuppressionResult | null;

  // 系统提示
  resolveSystemPromptContribution?(ctx): ProviderSystemPromptContribution | null;
  transformSystemPrompt?(ctx): string | null;

  // 文本转换
  textTransforms?: PluginTextTransforms;

  // 配置默认值
  applyConfigDefaults?(ctx): OpenClawConfig | null;

  // 其他
  wizard?: ProviderPluginWizard;
  formatApiKey?(cred): string;
  deprecatedProfileIds?: string[];
  refreshOAuth?(cred): Promise<OAuthCredential>;
  resolveSyntheticAuth?(ctx): ProviderSyntheticAuthResult | null;
  // ... 还有很多
};
```

---

### 6.3 Provider 认证方法

`ProviderAuthMethod` 定义在 `src/plugins/types.ts:316`：

```typescript
export type ProviderAuthMethod = {
  id: string;
  label: string;
  hint?: string;
  kind: ProviderAuthKind;  // "oauth" | "api_key" | "token" | "device_code" | "custom"
  wizard?: ProviderPluginWizardSetup;  // onboarding元数据
  run: (ctx: ProviderAuthContext) => Promise<ProviderAuthResult>;
  runNonInteractive?: (ctx: ProviderAuthMethodNonInteractiveContext) => Promise<OpenClawConfig | null>;
};
```

---

### 6.4 OpenAI Provider 实例

`extensions/openai/openai-provider.ts` 展示了完整Provider实现：

```typescript
export function buildOpenAIProvider(): ProviderPlugin {
  return {
    id: "openai",
    label: "OpenAI",
    hookAliases: ["azure-openai", "azure-openai-responses"],  // 内部别名
    docsPath: "/providers/models",
    envVars: ["OPENAI_API_KEY"],
    auth: [
      createProviderApiKeyAuthMethod({
        providerId: "openai",
        methodId: "api-key",
        label: "OpenAI API key",
        envVar: "OPENAI_API_KEY",
        defaultModel: "gpt-5.2",
        // ...
      }),
    ],
    resolveDynamicModel: (ctx) => resolveOpenAIGpt54ForwardCompatModel(ctx),
    normalizeResolvedModel: (ctx) => normalizeOpenAITransport(ctx.model),
    buildReplayPolicy: buildOpenAIReplayPolicy,
    prepareExtraParams: (ctx) => { /* 设置默认transport */ },
    matchesContextOverflowError: ({ errorMessage }) => /content_filter.*too long/i.test(errorMessage),
    resolveTransportTurnState: (ctx) => resolveOpenAITransportTurnState(ctx),
    resolveWebSocketSessionPolicy: (ctx) => resolveOpenAIWebSocketSessionPolicy(ctx),
    resolveReasoningOutputMode: () => "native",
    supportsXHighThinking: ({ modelId }) => matchesExactOrPrefix(modelId, ["gpt-5.4", ...]),
    isModernModelRef: ({ modelId }) => matchesExactOrPrefix(modelId, ["gpt-5.4", ...]),
    augmentModelCatalog: (ctx) => [/* gpt-5.4合成目录条目 */],
    // ...
  };
}
```

---

## 七、Bundled Plugin 结构

### 7.1 Provider型插件 (如 openai)

```
extensions/openai/
├── openclaw.plugin.json   # Manifest
├── index.ts               # 入口：definePluginEntry({ id, name, register })
├── openai-provider.ts     # Provider实现
├── openai-codex-provider.ts
├── speech-provider.ts
├── realtime-voice-provider.ts
├── realtime-transcription-provider.ts
├── image-generation-provider.ts
├── video-generation-provider.ts
├── media-understanding-provider.ts
├── cli-backend.ts         # CLI后端
├── api.ts                 # 本地公共API barrel
├── runtime-api.ts         # 运行时API
└── package.json
```

**入口示例** (`extensions/openai/index.ts`):

```typescript
export default definePluginEntry({
  id: "openai",
  name: "OpenAI Provider",
  description: "Bundled OpenAI provider plugins",
  register(api) {
    api.registerCliBackend(buildOpenAICodexCliBackend());
    api.registerProvider(buildProviderWithPromptContribution(buildOpenAIProvider()));
    api.registerProvider(buildProviderWithPromptContribution(buildOpenAICodexProviderPlugin()));
    api.registerImageGenerationProvider(buildOpenAIImageGenerationProvider());
    api.registerSpeechProvider(buildOpenAISpeechProvider());
    // ... 更多能力
  },
});
```

---

### 7.2 Channel型插件 (如 telegram)

```
extensions/telegram/
├── openclaw.plugin.json   # Manifest
├── index.ts               # 入口：defineBundledChannelEntry({ id, plugin, secrets, runtime })
├── channel-plugin-api.ts  # 导出的ChannelPlugin
├── secret-contract-api.ts
├── runtime-api.ts
└── package.json
```

**入口示例** (`extensions/telegram/index.ts`):

```typescript
export default defineBundledChannelEntry({
  id: "telegram",
  name: "Telegram",
  description: "Telegram channel plugin",
  importMetaUrl: import.meta.url,
  plugin: {
    specifier: "./channel-plugin-api.js",
    exportName: "telegramPlugin",
  },
  secrets: {
    specifier: "./secret-contract-api.js",
    exportName: "channelSecrets",
  },
  runtime: {
    specifier: "./runtime-api.js",
    exportName: "setTelegramRuntime",
  },
});
```

---

## 八、插件加载流程总览

```
┌─────────────────────────────────────────────────────┐
│  1. 启动 / Plugin Runtime 初始化                      │
│     loadPluginManifestRegistry()                      │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  2. 发现阶段 (discovery.ts)                          │
│     discoverOpenClawPlugins()                        │
│     - 扫描 config/global/workspace/bundled 路径       │
│     - 查找 openclaw.plugin.json                       │
│     - 缓存1000ms                                      │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  3. Manifest解析 (manifest.ts)                        │
│     loadPluginManifest()                             │
│     - 解析 openclaw.plugin.json                       │
│     - 验证 schema/version/compatibility               │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  4. Manifest注册表 (manifest-registry.ts)              │
│     loadPluginManifestRegistry()                     │
│     - 按origin优先级去重                               │
│     - 合并configSchema                                │
│     - 生成 PluginManifestRecord[]                     │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  5. 插件运行时加载 (runtime-*.ts)                     │
│     - 按需加载 index.js (jiti)                         │
│     - 调用 definePluginEntry() / defineChannelEntry()  │
│     - 传入 OpenClawPluginApi 执行 register()          │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  6. Provider注册                                      │
│     api.registerProvider(providerPlugin)             │
│     - 放入 providers registry                         │
│     - 关联 manifest 的 providerAuthChoices            │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  7. 运行时调用                                        │
│     - 模型解析: catalog / resolveDynamicModel hooks   │
│     - 认证流程: auth[].run()                          │
│     - 推理循环: prepareExtraParams / createStreamFn   │
│     - Replay: buildReplayPolicy / sanitizeReplayHistory│
└─────────────────────────────────────────────────────┘
```

---

## 九、关键设计原则

1. **Manifest-first**: 所有插件必须声明 `openclaw.plugin.json`，Core通过manifest metadata驱动控制平面，不直接import插件内部代码
2. **能力契约 (`contracts`)**: 插件通过 `contracts` 字段声明自己提供的可选能力（speechProviders、mediaUnderstandingProviders等），Core按需查询
3. **分层注册API**: `OpenClawPluginApi` 统一所有注册入口，`registrationMode` 区分 "full" / "setup-only" / "cli-metadata" 等模式
4. **Provider Hook生命周期**: Provider通过大量hooks参与模型解析、传输、认证、replay的各个环节，Core提供默认行为，Provider按需override
5. **bundled插件隔离**: `extensions/` 是workspace packages，每个是独立npm包，通过 `openclaw/plugin-sdk/`* 公共路径导入Core功能，不直接 `import from "src/**"`
6. **版本兼容性**: `checkMinHostVersion()` 确保插件声明的最低Host版本与当前运行时兼容

