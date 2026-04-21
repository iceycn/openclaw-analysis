# src/media-understanding/runner.ts - 媒体理解引擎详细分析

## 文件概述

`src/media-understanding/runner.ts` 是 OpenClaw 媒体理解系统的**核心执行引擎**，负责处理音频转录、图像描述、视频理解等多媒体内容的AI分析。它实现了智能的提供商选择、模型匹配、能力检测和错误处理机制。

---

## 方法详细分析

### `providerSupportsCapability(provider: MediaUnderstandingProvider | undefined, capability: MediaUnderstandingCapability): boolean`

**功能**: 检查提供商是否支持指定的媒体理解能力

**参数**:

- `provider`: 媒体理解提供商对象
- `capability`: 能力类型（"audio"、"image"、"video"）

**返回值**: 布尔值，表示是否支持该能力

**调用关系**: 被 `resolveConfiguredKeyProviderOrder` 调用

**关键逻辑**: 根据能力类型检查提供商对应的函数是否存在

```typescript
function providerSupportsCapability(
  provider: MediaUnderstandingProvider | undefined,
  capability: MediaUnderstandingCapability,
): boolean {
  if (!provider) {
    return false;
  }
  if (capability === "audio") {
    return Boolean(provider.transcribeAudio); // 检查是否有音频转录功能
  }
  if (capability === "image") {
    return Boolean(provider.describeImage); // 检查是否有图像描述功能
  }
  return Boolean(provider.describeVideo); // 检查是否有视频描述功能
}
```

---

### `resolveConfiguredKeyProviderOrder(params: { cfg: OpenClawConfig; providerRegistry: ProviderRegistry; capability: MediaUnderstandingCapability; fallbackProviders: readonly string[] }): string[]`

**功能**: 解析配置的关键提供商顺序

**参数**:

- `cfg`: OpenClaw 配置对象
- `providerRegistry`: 提供商注册表
- `capability`: 媒体理解能力
- `fallbackProviders`: 回退提供商列表

**返回值**: 提供商ID数组

**调用关系**: 被 `resolveKeyEntry` 调用

**关键逻辑**: 从配置中提取提供商，过滤支持指定能力的提供商，并合并回退提供商

```typescript
function resolveConfiguredKeyProviderOrder(params: {
  cfg: OpenClawConfig;
  providerRegistry: ProviderRegistry;
  capability: MediaUnderstandingCapability;
  fallbackProviders: readonly string[];
}): string[] {
  const configuredProviders = Object.keys(params.cfg.models?.providers ?? {})
    .map((providerId) => normalizeMediaProviderId(providerId)) // 标准化提供商ID
    .filter(Boolean) // 过滤掉空值
    .filter((providerId, index, values) => values.indexOf(providerId) === index) // 去重
    .filter((providerId) =>
      providerSupportsCapability(params.providerRegistry.get(providerId), params.capability),
    ); // 过滤支持指定能力的提供商

  return [...new Set([...configuredProviders, ...params.fallbackProviders])]; // 合并并去重
}
```

---

### `resolveConfiguredImageModelId(params: { cfg: OpenClawConfig; providerId: string }): string | undefined`

**功能**: 从配置中解析图像模型ID

**参数**:

- `cfg`: OpenClaw 配置对象
- `providerId`: 提供商ID

**返回值**: 模型ID或undefined

**调用关系**: 被 `resolveAutoImageModelId` 调用

**关键逻辑**: 在提供商配置中查找支持图像输入的模型

```typescript
function resolveConfiguredImageModelId(params: {
  cfg: OpenClawConfig;
  providerId: string;
}): string | undefined {
  const providerCfg = findNormalizedProviderValue(
    params.cfg.models?.providers,
    params.providerId,
  ) as
    | {
        models?: Array<{
          id?: string;
          input?: string[];
        }>;
      }
    | undefined;
  const configured = providerCfg?.models?.find((entry) => {
    const id = entry?.id?.trim();
    return Boolean(id) && entry?.input?.includes("image"); // 查找支持图像输入的模型
  });
  const id = configured?.id?.trim();
  return id || undefined;
}
```

---

### `resolveCatalogImageModelId(params: { providerId: string; catalog: Awaited<ReturnType<typeof loadModelCatalog>> }): string | undefined`

**功能**: 从模型目录中解析图像模型ID

**参数**:

- `providerId`: 提供商ID
- `catalog`: 模型目录

**返回值**: 模型ID或undefined

**调用逻辑**: 被 `resolveAutoImageModelId` 调用

**关键逻辑**: 在模型目录中查找支持视觉的模型，优先选择"auto"模型

```typescript
function resolveCatalogImageModelId(params: {
  providerId: string;
  catalog: Awaited<ReturnType<typeof loadModelCatalog>>;
}): string | undefined {
  const matches = params.catalog.filter(
    (entry) =>
      normalizeMediaProviderId(entry.provider) === params.providerId && modelSupportsVision(entry), // 查找支持视觉的模型
  );
  if (matches.length === 0) {
    return undefined;
  }
  const autoEntry = matches.find((entry) => normalizeLowercaseStringOrEmpty(entry.id) === "auto");
  return normalizeOptionalString((autoEntry ?? matches[0])?.id); // 优先选择"auto"模型
}
```

---

### `resolveAutoImageModelId(params: { cfg: OpenClawConfig; providerId: string; explicitModel?: string }): Promise<string | undefined>`

**功能**: 自动解析图像模型ID

**参数**:

- `cfg`: OpenClaw 配置对象
- `providerId`: 提供商ID
- `explicitModel`: 显式指定的模型（可选）

**返回值**: 解析到的模型ID或undefined

**调用关系**: 被 `resolveKeyEntry`、`resolveActiveModelEntry` 调用

**关键逻辑**: 按优先级顺序解析模型：显式模型 → 配置模型 → 默认模型 → 目录模型

```typescript
async function resolveAutoImageModelId(params: {
  cfg: OpenClawConfig;
  providerId: string;
  explicitModel?: string;
}): Promise<string | undefined> {
  const explicit = normalizeOptionalString(params.explicitModel);
  if (explicit) {
    return explicit; // 优先使用显式指定的模型
  }
  const configuredModel = resolveConfiguredImageModelId(params);
  if (configuredModel) {
    return configuredModel; // 其次使用配置中的模型
  }
  const defaultModel = resolveDefaultMediaModel({
    cfg: params.cfg,
    providerId: params.providerId,
    capability: "image",
  });
  if (defaultModel) {
    return defaultModel; // 然后使用默认模型
  }
  const catalog = await loadModelCatalog({ config: params.cfg });
  return resolveCatalogImageModelId({
    providerId: params.providerId,
    catalog,
  }); // 最后从模型目录中查找
}
```

---

### `buildProviderRegistry(overrides?: Record<string, MediaUnderstandingProvider>, cfg?: OpenClawConfig): ProviderRegistry`

**功能**: 构建提供商注册表

**参数**:

- `overrides`: 提供商覆盖配置（可选）
- `cfg`: OpenClaw 配置对象（可选）

**返回值**: 提供商注册表（Map类型）

**调用关系**: 被 `resolveAutoImageModel` 调用

**关键逻辑**: 委托给 `buildMediaUnderstandingRegistry` 构建注册表

```typescript
export function buildProviderRegistry(
  overrides?: Record<string, MediaUnderstandingProvider>,
  cfg?: OpenClawConfig,
): ProviderRegistry {
  return buildMediaUnderstandingRegistry(overrides, cfg); // 委托给专门的注册表构建函数
}
```

---

### `resolveMediaAttachmentLocalRoots(params: { cfg: OpenClawConfig; ctx: MsgContext }): readonly string[]`

**功能**: 解析媒体附件的本地根路径

**参数**:

- `cfg`: OpenClaw 配置对象
- `ctx`: 消息上下文

**返回值**: 本地根路径数组

**调用关系**: 被外部模块调用

**关键逻辑**: 合并默认本地根路径和通道入站根路径

```typescript
export function resolveMediaAttachmentLocalRoots(params: {
  cfg: OpenClawConfig;
  ctx: MsgContext;
}): readonly string[] {
  return mergeInboundPathRoots(
    getDefaultMediaLocalRoots(), // 获取默认本地根路径
    resolveChannelInboundAttachmentRoots(params), // 解析通道入站根路径
  );
}
```

---

### `expandHomeDir(value: string): string`

**功能**: 展开路径中的home目录符号

**参数**:

- `value`: 路径字符串

**返回值**: 展开后的路径

**调用关系**: 被 `findBinary` 调用

**关键逻辑**: 将路径中的 `~` 替换为实际的home目录路径

```typescript
function expandHomeDir(value: string): string {
  if (!value.startsWith("~")) {
    return value; // 如果不是以~开头，直接返回
  }
  const home = os.homedir();
  if (value === "~") {
    return home; // 单独的~表示home目录
  }
  if (value.startsWith("~/")) {
    return path.join(home, value.slice(2)); // ~/path 格式
  }
  return value;
}
```

---

### `findBinary(name: string): Promise<string | null>`

**功能**: 在系统中查找二进制文件

**参数**:

- `name`: 二进制文件名称

**返回值**: 找到的二进制文件完整路径或null

**调用关系**: 被 `hasBinary`、`probeGeminiCli` 等调用

**关键逻辑**: 先在直接路径中查找，然后在PATH环境变量指定的路径中查找

```typescript
async function findBinary(name: string): Promise<string | null> {
  const cached = binaryCache.get(name);
  if (cached) {
    return cached; // 使用缓存结果
  }
  const resolved = (async () => {
    const direct = expandHomeDir(name.trim());
    if (direct && hasPathSeparator(direct)) {
      for (const candidate of candidateBinaryNames(direct)) {
        if (await isExecutable(candidate)) {
          return candidate; // 在直接路径中找到可执行文件
        }
      }
    }

    const searchName = name.trim();
    if (!searchName) {
      return null;
    }
    const pathEntries = (process.env.PATH ?? "").split(path.delimiter);
    const candidates = candidateBinaryNames(searchName);
    for (const entryRaw of pathEntries) {
      const entry = expandHomeDir(entryRaw.trim().replace(/^"(.*)"$/, "$1"));
      if (!entry) {
        continue;
      }
      for (const candidate of candidates) {
        const fullPath = path.join(entry, candidate);
        if (await isExecutable(fullPath)) {
          return fullPath; // 在PATH路径中找到可执行文件
        }
      }
    }

    return null;
  })();
  binaryCache.set(name, resolved);
  return resolved;
}
```

---

### `resolveLocalWhisperEntry(): Promise<MediaUnderstandingModelConfig | null>`

**功能**: 解析本地Whisper音频处理条目

**参数**: 无

**返回值**: 媒体理解模型配置或null

**调用关系**: 被 `resolveLocalAudioEntry` 调用

**关键逻辑**: 检查whisper命令是否存在，如果存在则返回相应的配置

```typescript
async function resolveLocalWhisperEntry(): Promise<MediaUnderstandingModelConfig | null> {
  if (!(await hasBinary("whisper"))) {
    return null; // 如果whisper命令不存在，返回null
  }
  return {
    type: "cli",
    command: "whisper",
    args: [
      "--model",
      "turbo",
      "--output_format",
      "txt",
      "--output_dir",
      "{{OutputDir}}",
      "--verbose",
      "False",
      "{{MediaPath}}",
    ], // Whisper命令参数配置
  };
}
```

---

### `resolveKeyEntry(params: { cfg: OpenClawConfig; agentDir?: string; providerRegistry: ProviderRegistry; capability: MediaUnderstandingCapability; activeModel?: ActiveMediaModel }): Promise<MediaUnderstandingModelConfig | null>`

**功能**: 解析关键提供商条目

**参数**:

- `cfg`: OpenClaw 配置对象
- `agentDir`: 代理目录（可选）
- `providerRegistry`: 提供商注册表
- `capability`: 媒体理解能力
- `activeModel`: 活跃模型（可选）

**返回值**: 媒体理解模型配置或null

**调用关系**: 被 `resolveAutoEntries`、`resolveAutoImageModel` 调用

**关键逻辑**: 按照配置的提供商顺序检查，找到第一个可用的提供商

```typescript
async function resolveKeyEntry(params: {
  cfg: OpenClawConfig;
  agentDir?: string;
  providerRegistry: ProviderRegistry;
  capability: MediaUnderstandingCapability;
  activeModel?: ActiveMediaModel;
}): Promise<MediaUnderstandingModelConfig | null> {
  const { cfg, agentDir, providerRegistry, capability } = params;
  const checkProvider = async (
    providerId: string,
    model?: string,
  ): Promise<MediaUnderstandingModelConfig | null> => {
    const provider = getMediaUnderstandingProvider(providerId, providerRegistry);
    if (!provider) {
      return null; // 提供商不存在
    }
    if (capability === "audio" && !provider.transcribeAudio) {
      return null; // 不支持音频能力
    }
    if (capability === "image" && !provider.describeImage) {
      return null; // 不支持图像能力
    }
    if (capability === "video" && !provider.describeVideo) {
      return null; // 不支持视频能力
    }
    if (
      !(await hasAvailableAuthForProvider({
        provider: providerId,
        cfg,
        agentDir,
      }))
    ) {
      return null; // 没有可用的认证
    }
    const resolvedModel =
      capability === "image"
        ? await resolveAutoImageModelId({ cfg, providerId, explicitModel: model })
        : model;
    if (capability === "image" && !resolvedModel) {
      return null; // 图像能力需要模型
    }
    return { type: "provider" as const, provider: providerId, model: resolvedModel };
  };

  // 优先检查活跃模型提供商
  const activeProvider = params.activeModel?.provider?.trim();
  if (activeProvider) {
    const activeEntry = await checkProvider(activeProvider, params.activeModel?.model);
    if (activeEntry) {
      return activeEntry;
    }
  }
  
  // 按照配置的提供商顺序检查
  for (const providerId of resolveConfiguredKeyProviderOrder({
    cfg,
    providerRegistry,
    capability,
    fallbackProviders: resolveAutoMediaKeyProviders({
      cfg,
      capability,
      providerRegistry,
    }),
  })) {
    const entry = await checkProvider(providerId, undefined);
    if (entry) {
      return entry; // 返回第一个可用的提供商
    }
  }
  return null;
}
```

---

### `runCapability(params: { capability: MediaUnderstandingCapability; cfg: OpenClawConfig; ctx: MsgContext; attachments: MediaAttachmentCache; media: MediaAttachment[]; agentDir?: string; providerRegistry: ProviderRegistry; config?: MediaUnderstandingConfig; activeModel?: ActiveMediaModel }): Promise<RunCapabilityResult>`

**功能**: 运行媒体理解能力（这是核心方法）

**参数**:

- `capability`: 媒体理解能力
- `cfg`: OpenClaw 配置对象
- `ctx`: 消息上下文
- `attachments`: 媒体附件缓存
- `media`: 媒体附件数组
- `agentDir`: 代理目录（可选）
- `providerRegistry`: 提供商注册表
- `config`: 媒体理解配置（可选）
- `activeModel`: 活跃模型（可选）

**返回值**: 运行结果对象，包含输出和决策信息

**调用关系**: 被外部模块调用

**关键逻辑**: 完整的媒体理解处理流程，包括附件选择、作用域检查、提供商选择、执行处理等

```typescript
export async function runCapability(params: {
  capability: MediaUnderstandingCapability;
  cfg: OpenClawConfig;
  ctx: MsgContext;
  attachments: MediaAttachmentCache;
  media: MediaAttachment[];
  agentDir?: string;
  providerRegistry: ProviderRegistry;
  config?: MediaUnderstandingConfig;
  activeModel?: ActiveMediaModel;
}): Promise<RunCapabilityResult> {
  const { capability, cfg, ctx } = params;
  const config = params.config ?? cfg.tools?.media?.[capability];
  if (config?.enabled === false) {
    return {
      outputs: [],
      decision: { capability, outcome: "disabled", attachments: [] }, // 能力被禁用
    };
  }

  const attachmentPolicy = config?.attachments;
  const selected = selectAttachments({
    capability,
    attachments: params.media,
    policy: attachmentPolicy,
  }); // 选择要处理的附件
  if (selected.length === 0) {
    return {
      outputs: [],
      decision: { capability, outcome: "no-attachment", attachments: [] }, // 没有合适的附件
    };
  }

  const scopeDecision = resolveScopeDecision({ scope: config?.scope, ctx });
  if (scopeDecision === "deny") {
    if (shouldLogVerbose()) {
      logVerbose(`${capability} understanding disabled by scope policy.`);
    }
    return {
      outputs: [],
      decision: {
        capability,
        outcome: "scope-deny",
        attachments: selected.map((item) => ({ attachmentIndex: item.index, attempts: [] })),
      }, // 作用域策略拒绝
    };
  }

  // 当主模型原生支持视觉时跳过图像理解
  const activeProvider = params.activeModel?.provider?.trim();
  if (capability === "image" && activeProvider) {
    const catalog = await loadModelCatalog({ config: cfg });
    const entry = findModelInCatalog(catalog, activeProvider, params.activeModel?.model ?? "");
    if (modelSupportsVision(entry)) {
      if (shouldLogVerbose()) {
        logVerbose("Skipping image understanding: primary model supports vision natively");
      }
      const model = params.activeModel?.model?.trim();
      const reason = "primary model supports vision natively";
      return {
        outputs: [],
        decision: {
          capability,
          outcome: "skipped",
          attachments: selected.map((item) => {
            const attempt = {
              type: "provider" as const,
              provider: activeProvider,
              model: model || undefined,
              outcome: "skipped" as const,
              reason,
            };
            return {
              attachmentIndex: item.index,
              attempts: [attempt],
              chosen: attempt,
            };
          }),
        },
      }; // 主模型支持视觉，直接跳过
    }
  }

  const entries = resolveModelEntries({
    cfg,
    capability,
    config,
    providerRegistry: params.providerRegistry,
  }); // 解析模型条目
  let resolvedEntries = entries;
  if (resolvedEntries.length === 0) {
    resolvedEntries = await resolveAutoEntries({
      cfg,
      agentDir: params.agentDir,
      providerRegistry: params.providerRegistry,
      capability,
      activeModel: params.activeModel,
    }); // 如果没有找到条目，尝试自动解析
  }
  if (resolvedEntries.length === 0) {
    return {
      outputs: [],
      decision: {
        capability,
        outcome: "skipped",
        attachments: selected.map((item) => ({ attachmentIndex: item.index, attempts: [] })),
      }, // 没有找到可用的处理条目
    };
  }

  const outputs: MediaUnderstandingOutput[] = [];
  const attachmentDecisions: MediaUnderstandingDecision["attachments"] = [];
  for (const attachment of selected) {
    const { output, attempts } = await runAttachmentEntries({
      capability,
      cfg,
      ctx,
      attachmentIndex: attachment.index,
      agentDir: params.agentDir,
      providerRegistry: params.providerRegistry,
      cache: params.attachments,
      entries: resolvedEntries,
      config,
    }); // 对每个附件运行处理条目
    if (output) {
      outputs.push(output);
    }
    attachmentDecisions.push({
      attachmentIndex: attachment.index,
      attempts,
      chosen: attempts.find((attempt) => attempt.outcome === "success"),
    });
  }
  const decision: MediaUnderstandingDecision = {
    capability,
    outcome:
      outputs.length > 0
        ? "success"
        : hasFailedMediaAttempt(attachmentDecisions)
          ? "failed"
          : "skipped",
    attachments: attachmentDecisions,
  }; // 根据处理结果确定决策结果
  if (decision.outcome === "failed") {
    logWarn(`media-understanding: ${formatDecisionSummary(decision)}`);
  } else if (shouldLogVerbose()) {
    logVerbose(`Media understanding ${formatDecisionSummary(decision)}`);
  }
  return {
    outputs,
    decision,
  };
}
```

---

## 架构特点

### 1. 智能提供商选择

- **能力匹配**: 根据媒体类型选择支持对应能力的提供商
- **认证检查**: 确保提供商有可用的认证信息
- **模型解析**: 智能解析和匹配最适合的模型
- **回退机制**: 配置优先级和自动回退策略

### 2. 多层次错误处理

- **能力禁用**: 检测配置中的禁用设置
- **附件过滤**: 根据策略选择合适的附件
- **作用域检查**: 验证操作是否符合安全策略
- **视觉能力检测**: 避免重复处理（主模型已支持视觉）

### 3. 性能优化

- **缓存机制**: 二进制文件查找结果缓存
- **早期退出**: 多种条件触发早期返回
- **并行处理**: 支持多个附件的并发处理
- **智能跳过**: 避免不必要的处理步骤

### 4. 可观测性

- **详细日志**: 处理过程的详细日志记录
- **决策跟踪**: 完整的决策路径记录
- **错误汇总**: 失败的详细原因分析
- **性能监控**: 处理结果的统计信息

---

## 支持的媒体理解能力


| 能力        | 处理类型 | 提供商要求                |
| --------- | ---- | -------------------- |
| **audio** | 音频转录 | `transcribeAudio` 函数 |
| **image** | 图像描述 | `describeImage` 函数   |
| **video** | 视频理解 | `describeVideo` 函数   |


---

## 模型选择优先级

1. **显式指定**: 用户明确指定的模型
2. **配置模型**: 提供商配置中的模型
3. **默认模型**: 系统默认推荐的模型
4. **目录模型**: 从模型目录中自动选择

---

## 错误处理机制

### 1. 跳过错误处理

使用 `isMediaUnderstandingSkipError` 检查特定类型的跳过错误

### 2. 提供商检查

在使用提供商前检查其存在性和能力支持

### 3. 认证检查

检查提供商是否有可用的认证

### 4. 模型解析失败处理

当无法解析到合适的模型时返回null或undefined

### 5. 二进制文件查找失败

当找不到所需的二进制文件时返回null

### 6. 执行错误捕获

在运行处理条目时捕获并记录错误

### 7. 缓存机制

使用缓存避免重复的错误检查

整个系统采用了分层错误处理策略，能够优雅地处理各种异常情况，并提供详细的错误信息用于调试。

---

*分析完成时间: 2026-04-16*