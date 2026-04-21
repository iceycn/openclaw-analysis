# src/plugins/registry.ts - 插件注册表详细分析

## 文件概述

`src/plugins/registry.ts` 是 OpenClaw 插件系统的**核心注册中心**，负责管理所有插件的注册、生命周期和冲突检测。它提供了完整的插件注册功能，包括工具、钩子、网关方法、提供商等各种插件类型的统一管理。

---

## 方法详细分析

### `constrainLegacyPromptInjectionHook(handler: PluginHookHandlerMap["before_agent_start"]): PluginHookHandlerMap["before_agent_start"]`

**功能**: 约束旧版提示注入钩子，确保其返回结果中不包含提示突变字段

**参数**:

- `handler`: 插件钩子处理器函数

**返回值**: 被约束的处理器函数

**调用关系**: 被 `registerTypedHook` 调用

**关键逻辑**: 包装原始处理器，对其返回结果调用 `stripPromptMutationFieldsFromLegacyHookResult` 来移除提示突变字段

```typescript
const constrainLegacyPromptInjectionHook = (
  handler: PluginHookHandlerMap["before_agent_start"],
): PluginHookHandlerMap["before_agent_start"] => {
  return (event, ctx) => {
    const result = handler(event, ctx);
    if (result && typeof result === "object" && "then" in result) {
      return Promise.resolve(result).then((resolved) =>
        stripPromptMutationFieldsFromLegacyHookResult(resolved),
      );
    }
    return stripPromptMutationFieldsFromLegacyHookResult(result);
  };
};
```

---

### `createPluginRegistry(registryParams: PluginRegistryParams)`

**功能**: 创建插件注册表，管理所有插件的注册和生命周期

**参数**:

- `registryParams`: 插件注册表参数，包含核心网关处理器、日志记录器、运行时等

**返回值**: 插件注册表对象，包含注册表数据和创建API的方法

**调用关系**: 调用 `createEmptyPluginRegistry` 创建空注册表

**关键逻辑**: 初始化插件注册表，设置各种注册方法，处理插件冲突检测

```typescript
export function createPluginRegistry(registryParams: PluginRegistryParams) {
  const registry = createEmptyPluginRegistry();
  const coreGatewayMethods = new Set(Object.keys(registryParams.coreGatewayHandlers ?? {}));

  const pushDiagnostic = (diag: PluginDiagnostic) => {
    registry.diagnostics.push(diag);
  };
  // ... 更多初始化代码
}
```

---

### `registerTool(record: PluginRecord, tool: AnyAgentTool | OpenClawPluginToolFactory, opts?: { name?: string; names?: string[]; optional?: boolean })`

**功能**: 注册插件工具，将工具添加到注册表中

**参数**:

- `record`: 插件记录对象
- `tool`: 工具对象或工具工厂函数
- `opts`: 可选参数，包含工具名称和是否可选

**返回值**: 无

**调用关系**: 被 `createApi` 中的 API 处理器调用

**关键逻辑**: 标准化工具名称，处理工具工厂函数，将工具信息添加到注册表

```typescript
const registerTool = (
  record: PluginRecord,
  tool: AnyAgentTool | OpenClawPluginToolFactory,
  opts?: { name?: string; names?: string[]; optional?: boolean },
) => {
  const names = opts?.names ?? (opts?.name ? [opts.name] : []);
  const optional = opts?.optional === true;
  const factory: OpenClawPluginToolFactory =
    typeof tool === "function" ? tool : (_ctx: OpenClawPluginToolContext) => tool;

  if (typeof tool !== "function") {
    names.push(tool.name);
  }

  const normalized = names.map((name) => name.trim()).filter(Boolean);
  if (normalized.length > 0) {
    record.toolNames.push(...normalized);
  }
  registry.tools.push({
    pluginId: record.id,
    pluginName: record.name,
    factory,
    names: normalized,
    optional,
    source: record.source,
    rootDir: record.rootDir,
  });
};
```

---

### `registerHook(record: PluginRecord, events: string | string[], handler: Parameters<typeof registerInternalHook>[1], opts: OpenClawPluginHookOptions | undefined, config: OpenClawPluginApi["config"])`

**功能**: 注册插件钩子，将事件处理器绑定到系统事件

**参数**:

- `record`: 插件记录对象
- `events`: 事件名称或事件名称数组
- `handler`: 事件处理器函数
- `opts`: 钩子选项
- `config`: 插件配置

**返回值**: 无

**调用关系**: 调用 `registerInternalHook`，管理活动钩子注册

**关键逻辑**: 处理事件名称标准化，检查钩子名称冲突，注册内部钩子，管理钩子生命周期

```typescript
const registerHook = (
  record: PluginRecord,
  events: string | string[],
  handler: Parameters<typeof registerInternalHook>[1],
  opts: OpenClawPluginHookOptions | undefined,
  config: OpenClawPluginApi["config"],
) => {
  const eventList = Array.isArray(events) ? events : [events];
  const normalizedEvents = eventList.map((event) => event.trim()).filter(Boolean);
  const entry = opts?.entry ?? null;
  const name = entry?.hook.name ?? opts?.name?.trim();
  if (!name) {
    pushDiagnostic({
      level: "warn",
      pluginId: record.id,
      source: record.source,
      message: "hook registration missing name",
    });
    return;
  }
  // ... 更多注册逻辑
};
```

---

### `registerGatewayMethod(record: PluginRecord, method: string, handler: GatewayRequestHandler, opts?: { scope?: OperatorScope })`

**功能**: 注册网关注册方法，将处理器绑定到特定的网关方法

**参数**:

- `record`: 插件记录对象
- `method`: 网关方法名称
- `handler`: 网关请求处理器
- `opts`: 可选参数，包含操作符作用域

**返回值**: 无

**调用关系**: 被 `createApi` 中的 API 处理器调用

**关键逻辑**: 检查方法名称冲突，标准化作用域，记录网关注册信息

```typescript
const registerGatewayMethod = (
  record: PluginRecord,
  method: string,
  handler: GatewayRequestHandler,
  opts?: { scope?: OperatorScope },
) => {
  const trimmed = method.trim();
  if (!trimmed) {
    return;
  }
  if (coreGatewayMethods.has(trimmed) || registry.gatewayHandlers[trimmed]) {
    pushDiagnostic({
      level: "error",
      pluginId: record.id,
      source: record.source,
      message: `gateway method already registered: ${trimmed}`,
    });
    return;
  }
  registry.gatewayHandlers[trimmed] = handler;
  // ... 更多作用域处理逻辑
};
```

---

### `registerUniqueProviderLike<T extends { id: string }, R extends PluginOwnedProviderRegistration<T>>(params: { record: PluginRecord; provider: T; kindLabel: string; registrations: R[]; ownedIds: string[] })`

**功能**: 通用的唯一提供商注册方法，用于注册各种类型的提供商

**参数**:

- `params`: 包含插件记录、提供商对象、类型标签、注册数组和拥有ID数组的对象

**返回值**: 无

**调用关系**: 被各种提供商注册方法调用

**关键逻辑**: 检查提供商ID，处理提供商冲突，记录提供商注册信息

```typescript
const registerUniqueProviderLike = <
  T extends { id: string },
  R extends PluginOwnedProviderRegistration<T>,
>(params: {
  record: PluginRecord;
  provider: T;
  kindLabel: string;
  registrations: R[];
  ownedIds: string[];
}) => {
  const id = params.provider.id.trim();
  const { record, kindLabel } = params;
  const missingLabel = `${kindLabel} registration missing id`;
  const duplicateLabel = `${kindLabel} already registered: ${id}`;
  if (!id) {
    pushDiagnostic({
      level: "error",
      pluginId: record.id,
      source: record.source,
      message: missingLabel,
    });
    return;
  }
  // ... 更多通用提供商注册逻辑
};
```

---

### `registerProvider(record: PluginRecord, provider: ProviderPlugin)`

**功能**: 注册提供商插件，管理AI模型提供商

**参数**:

- `record`: 插件记录对象
- `provider`: 提供商插件对象

**返回值**: 无

**调用关系**: 调用 `normalizeRegisteredProvider`

**关键逻辑**: 标准化提供商信息，检查提供商冲突，记录提供商注册信息

```typescript
const registerProvider = (record: PluginRecord, provider: ProviderPlugin) => {
  const normalizedProvider = normalizeRegisteredProvider({
    pluginId: record.id,
    source: record.source,
    provider,
    pushDiagnostic,
  });
  if (!normalizedProvider) {
    return;
  }
  // ... 更多提供商注册逻辑
};
```

---

### `registerService(record: PluginRecord, service: OpenClawPluginService)`

**功能**: 注册插件服务

**参数**:

- `record`: 插件记录对象
- `service`: 插件服务对象

**返回值**: 无

**调用关系**: 被 `createApi` 中的 API 处理器调用

**关键逻辑**: 检查服务ID，处理服务冲突（幂等性），记录服务信息

```typescript
const registerService = (record: PluginRecord, service: OpenClawPluginService) => {
  const id = service.id.trim();
  if (!id) {
    return;
  }
  const existing = registry.services.find((entry) => entry.service.id === id);
  if (existing) {
    // Idempotent: the same plugin can hit registration twice across snapshot vs
    // activating loads (see #62033). Keep the first registration.
    if (existing.pluginId === record.id) {
      return;
    }
    // ... 更多服务冲突处理逻辑
  }
  // ... 更多服务注册逻辑
};
```

---

### `registerCommand(record: PluginRecord, command: OpenClawPluginCommandDefinition)`

**功能**: 注册插件命令

**参数**:

- `record`: 插件记录对象
- `command`: 插件命令定义对象

**返回值**: 无

**调用关系**: 调用 `registerPluginCommand` 或 `validatePluginCommandDefinition`

**关键逻辑**: 检查命令名称，根据是否激活全局副作用选择不同的注册路径

```typescript
const registerCommand = (record: PluginRecord, command: OpenClawPluginCommandDefinition) => {
  const name = command.name.trim();
  if (!name) {
    pushDiagnostic({
      level: "error",
      pluginId: record.id,
      source: record.source,
      message: "command registration missing name",
    });
    return;
  }

  // For snapshot (non-activating) loads, record the command locally without touching the
  // global plugin command registry so running gateway commands stay intact.
  // We still validate the command definition so diagnostics match the real activation path.
  // NOTE: cross-plugin duplicate command detection is intentionally skipped here because
  // snapshot registries are isolated and never write to the global command table. Conflicts
  // will surface when the plugin is loaded via the normal activation path at gateway startup.
  if (!registryParams.activateGlobalSideEffects) {
    const validationError = validatePluginCommandDefinition(command);
    if (validationError) {
      pushDiagnostic({
        level: "error",
        pluginId: record.id,
        source: record.source,
        message: `command registration failed: ${validationError}`,
      });
      return;
    }
  } else {
    const result = registerPluginCommand(record.id, command, {
      pluginName: record.name,
      pluginRoot: record.rootDir,
    });
    if (!result.ok) {
      pushDiagnostic({
        level: "error",
        pluginId: record.id,
        source: record.source,
        message: `command registration failed: ${result.error}`,
      });
      return;
    }
  }
  // ... 更多命令注册逻辑
};
```

---

### `registerTypedHook<K extends PluginHookName>(record: PluginRecord, hookName: K, handler: PluginHookHandlerMap[K], opts?: { priority?: number }, policy?: PluginTypedHookPolicy)`

**功能**: 注册类型化钩子

**参数**:

- `record`: 插件记录对象
- `hookName`: 钩子名称
- `handler`: 钩子处理器函数
- `opts`: 可选参数，包含优先级
- `policy`: 钩子策略，包含是否允许提示注入

**返回值**: 无

**调用关系**: 调用 `constrainLegacyPromptInjectionHook`

**关键逻辑**: 检查钩子名称有效性，根据策略约束处理器，记录类型化钩子信息

```typescript
const registerTypedHook = <K extends PluginHookName>(
  record: PluginRecord,
  hookName: K,
  handler: PluginHookHandlerMap[K],
  opts?: { priority?: number },
  policy?: PluginTypedHookPolicy,
) => {
  if (!isPluginHookName(hookName)) {
    pushDiagnostic({
      level: "warn",
      pluginId: record.id,
      source: record.source,
      message: `unknown typed hook "${String(hookName)}" ignored`,
    });
    return;
  }
  let effectiveHandler = handler;
  if (policy?.allowPromptInjection === false && isPromptInjectionHookName(hookName)) {
    // ... 更多提示注入约束逻辑
  }
  // ... 更多类型化钩子注册逻辑
};
```

---

### `resolvePluginRuntime(pluginId: string): PluginRuntime`

**功能**: 解析插件运行时对象，为特定插件ID创建代理运行时

**参数**:

- `pluginId`: 插件ID

**返回值**: 插件运行时对象

**调用关系**: 被 `createApi` 调用

**关键逻辑**: 使用代理模式包装运行时，确保子代理调用在插件ID作用域内执行

```typescript
const resolvePluginRuntime = (pluginId: string): PluginRuntime => {
  const cached = pluginRuntimeById.get(pluginId);
  if (cached) {
    return cached;
  }
  const runtime = new Proxy(registryParams.runtime, {
    get(target, prop, receiver) {
      if (prop !== "subagent") {
        return Reflect.get(target, prop, receiver);
      }
      const subagent = Reflect.get(target, prop, receiver);
      return {
        run: (params) => withPluginRuntimePluginIdScope(pluginId, () => subagent.run(params)),
        waitForRun: (params) =>
          withPluginRuntimePluginIdScope(pluginId, () => subagent.waitForRun(params)),
        getSessionMessages: (params) =>
          withPluginRuntimePluginIdScope(pluginId, () => subagent.getSessionMessages(params)),
        getSession: (params) =>
          withPluginRuntimePluginIdScope(pluginId, () => subagent.getSession(params)),
        deleteSession: (params) =>
          withPluginRuntimePluginIdScope(pluginId, () => subagent.deleteSession(params)),
      } satisfies PluginRuntime["subagent"];
    },
  });
  pluginRuntimeById.set(pluginId, runtime);
  return runtime;
};
```

---

### `createApi(record: PluginRecord, params: { config: OpenClawPluginApi["config"]; pluginConfig?: Record<string, unknown>; hookPolicy?: PluginTypedHookPolicy; registrationMode?: PluginRegistrationMode }): OpenClawPluginApi`

**功能**: 创建插件API对象，为插件提供注册功能

**参数**:

- `record`: 插件记录对象
- `params`: API创建参数，包含配置、插件配置、钩子策略和注册模式

**返回值**: 插件API对象

**调用关系**: 调用 `buildPluginApi`，使用所有注册方法

**关键逻辑**: 根据注册模式提供不同的API功能，集成所有注册处理器

```typescript
const createApi = (
  record: PluginRecord,
  params: {
    config: OpenClawPluginApi["config"];
    pluginConfig?: Record<string, unknown>;
    hookPolicy?: PluginTypedHookPolicy;
    registrationMode?: PluginRegistrationMode;
  },
): OpenClawPluginApi => {
  const registrationMode = params.registrationMode ?? "full";
  return buildPluginApi({
    id: record.id,
    name: record.name,
    version: record.version,
    description: record.description,
    source: record.source,
    rootDir: record.rootDir,
    registrationMode,
    config: params.config,
    pluginConfig: params.pluginConfig,
    runtime: resolvePluginRuntime(record.id),
    logger: normalizeLogger(registryParams.logger),
    resolvePath: (input: string) => resolveUserPath(input),
    handlers: {
      // ... 根据注册模式提供不同的处理器
    },
  });
};
```

---

## 错误处理机制

该文件实现了完善的错误处理机制：

### 1. 诊断系统

使用 `pushDiagnostic` 方法记录所有注册过程中的问题和冲突

```typescript
const pushDiagnostic = (diag: PluginDiagnostic) => {
  registry.diagnostics.push(diag);
};
```

### 2. 冲突检测

每个注册方法都会检查ID冲突、名称冲突等

```typescript
if (coreGatewayMethods.has(trimmed) || registry.gatewayHandlers[trimmed]) {
  pushDiagnostic({
    level: "error",
    pluginId: record.id,
    source: record.source,
    message: `gateway method already registered: ${trimmed}`,
  });
  return;
}
```

### 3. 输入验证

对所有输入参数进行标准化和验证

```typescript
const id = params.provider.id.trim();
const missingLabel = `${kindLabel} registration missing id`;
if (!id) {
  pushDiagnostic({
    level: "error",
    pluginId: record.id,
    source: record.source,
    message: missingLabel,
  });
  return;
}
```

### 4. 保留系统命令

防止插件覆盖核心的节点主机命令

```typescript
const reserved = getReservedNodeHostCommandIds();
if (reserved.has(command)) {
  pushDiagnostic({
    level: "error",
    pluginId: record.id,
    source: record.source,
    message: `node host command "${command}" is reserved by the system`,
  });
  return;
}
```

### 5. 幂等性

某些操作（如服务注册）支持幂等性，避免重复注册错误

```typescript
if (existing) {
  // Idempotent: the same plugin can hit registration twice across snapshot vs
  // activating loads (see #62033). Keep the first registration.
  if (existing.pluginId === record.id) {
    return;
  }
  // ... 更多服务冲突处理逻辑
}
```

### 6. 策略控制

通过策略对象控制钩子和功能的访问权限

```typescript
if (policy?.allowPromptInjection === false && isPromptInjectionHookName(hookName)) {
  effectiveHandler = constrainLegacyPromptInjectionHook(effectiveHandler);
}
```

---

## 方法间的调用关系

```
createPluginRegistry
├── createEmptyPluginRegistry
├── pushDiagnostic (内部工具方法)
├── registerTool ← createApi.handlers.registerTool
├── registerHook ← createApi.handlers.registerHook
├── registerGatewayMethod ← createApi.handlers.registerGatewayMethod
├── registerHttpRoute ← createApi.handlers.registerHttpRoute
├── registerChannel ← createApi.handlers.registerChannel
├── registerProvider ← createApi.handlers.registerProvider
├── registerAgentHarness ← createApi.handlers.registerAgentHarness
├── registerCliBackend ← createApi.handlers.registerCliBackend
├── registerTextTransforms ← createApi.handlers.registerTextTransforms
├── registerSpeechProvider ← createApi.handlers.registerSpeechProvider
├── registerRealtimeTranscriptionProvider ← createApi.handlers.registerRealtimeTranscriptionProvider
├── registerRealtimeVoiceProvider ← createApi.handlers.registerRealtimeVoiceProvider
├── registerMediaUnderstandingProvider ← createApi.handlers.registerMediaUnderstandingProvider
├── registerImageGenerationProvider ← createApi.handlers.registerImageGenerationProvider
├── registerVideoGenerationProvider ← createApi.handlers.registerVideoGenerationProvider
├── registerMusicGenerationProvider ← createApi.handlers.registerMusicGenerationProvider
├── registerWebFetchProvider ← createApi.handlers.registerWebFetchProvider
├── registerWebSearchProvider ← createApi.handlers.registerWebSearchProvider
├── registerCli ← createApi.handlers.registerCli
├── registerReload ← createApi.handlers.registerReload
├── registerNodeHostCommand ← createApi.handlers.registerNodeHostCommand
├── registerSecurityAuditCollector ← createApi.handlers.registerSecurityAuditCollector
├── registerService ← createApi.handlers.registerService
├── registerCommand ← createApi.handlers.registerCommand
├── registerTypedHook ← createApi.handlers.on
├── registerConversationBindingResolvedHandler ← createApi.handlers.onConversationBindingResolved
├── normalizeLogger (内部工具方法)
├── resolvePluginRuntime (内部工具方法)
└── createApi (返回给调用者)
```

---

## 支持的插件类型

### 1. 工具插件 (`tools`)

- Agent 可用的工具函数
- 支持工厂模式和直接实例

### 2. 钩子插件 (`hooks`)

- 系统事件监听器
- 支持同步和异步处理

### 3. 网关方法插件 (`gatewayHandlers`)

- 自定义 RPC 方法
- 支持操作符权限控制

### 4. HTTP路由插件 (`httpRoutes`)

- REST API 端点
- 支持路径参数和认证

### 5. 通道插件 (`channels`)

- 消息平台集成
- 支持完整的消息生命周期

### 6. 提供商插件 (`providers`)

- AI 模型提供商
- 语音、图像、视频等专项能力

### 7. 其他专项插件

- Agent 工具套 (`agentHarnesses`)
- CLI 后端 (`cliBackends`)
- 文本转换 (`textTransforms`)
- 安全审计 (`securityAuditCollectors`)
- 服务 (`services`)
- 命令 (`commands`)

---

*分析完成时间: 2026-04-16*