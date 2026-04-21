# src/video-generation/runtime.ts - 视频生成运行时详细分析

## 🏗️ 系统架构概述

OpenClaw的视频生成运行时是**AI视频生成的核心引擎**，通过**能力检测**、**多Provider回退**、**参数归一化**等设计，实现可靠、多Provider适配的视频生成能力。

---

## 1. 核心方法 - validateProviderOptionsAgainstDeclaration()

### 1.1 方法签名

```typescript
function validateProviderOptionsAgainstDeclaration(params: {
  providerId: string;
  model: string;
  providerOptions: Record<string, unknown>;
  declaration: Readonly<Record<string, VideoGenerationProviderOptionType>> | undefined;
}): string | undefined
```

### 1.2 核心逻辑

| 场景 | 处理方式 |
|------|---------|
| 无schema(undefined) | 放行，向后兼容旧Provider |
| 空schema({}) | 拒绝所有options |
| 有schema | 逐key校验类型 |

**返回**: `string`表示跳过原因，`undefined`表示验证通过

---

## 2. 核心方法 - generateVideo()

### 2.1 方法签名

```typescript
export async function generateVideo(params: GenerateVideoParams): Promise<GenerateVideoRuntimeResult>
```

### 2.2 GenerateVideoParams类型

```typescript
{
  cfg: OpenClawConfig;
  prompt: string;
  agentDir?: string;
  authStore?: AuthProfileStore;
  modelOverride?: string;
  size?: string;
  aspectRatio?: string;
  resolution?: VideoGenerationResolution;
  durationSeconds?: number;
  audio?: boolean;
  watermark?: boolean;
  inputImages?: VideoGenerationSourceAsset[];
  inputVideos?: VideoGenerationSourceAsset[];
  inputAudios?: VideoGenerationSourceAsset[];
  providerOptions?: Record<string, unknown>;
}
```

---

## 3. 候选者解析 - resolveCapabilityModelCandidates()

### 3.1 优先级顺序

| 优先级 | 来源 | 说明 |
|--------|------|------|
| 1 | modelOverride | Agent显式指定的模型 |
| 2 | modelConfig.primary | 用户配置的主模型 |
| 3 | modelConfig.fallback[] | 用户配置的备选模型 |
| 4 | 自动回退 | 已配置且可用的Provider默认模型 |

### 3.2 去重机制

```typescript
const candidates = resolveCapabilityModelCandidates({...});
// 使用Set基于provider/model键去重
```

---

## 4. 能力检测Guard

### 4.1 输入音频数量检查

```typescript
if (inputAudioCount > 0) {
  const { capabilities: candCaps } = resolveVideoGenerationModeCapabilities({...});
  const maxAudio = candCaps?.maxInputAudios ?? provider.capabilities.maxInputAudios ?? 0;
  if (inputAudioCount > maxAudio) {
    // 跳过此Provider
    continue;
  }
}
```

**核心逻辑**：
- 基于输入类型解析对应模式的capabilities
- 避免静默丢弃音频引用

### 4.2 ProviderOptions Schema校验

```typescript
const declaredOptions = optCaps?.providerOptions ?? provider.capabilities.providerOptions ?? undefined;
const mismatch = validateProviderOptionsAgainstDeclaration({...});
if (mismatch) {
  continue; // 跳过此Provider
}
```

### 4.3 时长上限检查

```typescript
if (!supportedDurations && typeof maxDuration === "number" && requestedDuration > maxDuration) {
  // 跳过此Provider
  continue;
}
```

---

## 5. 回退机制流程图

```
generateVideo(params)
    │
    ▼
resolveCapabilityModelCandidates() ──► [provider/model]列表
    │
    ▼
for candidate in candidates ◄─────────────────┘
    │
    ├──► Provider注册检查 ──► skip + error attempt
    │
    ├──► 输入音频能力检查 ──► skip + warn (首次)
    │
    ├──► ProviderOptions检查 ──► skip + warn (首次)
    │
    ├──► 时长上限检查 ──► skip + warn (首次)
    │
    └──► provider.generateVideo()
            │
            ├──► 成功 ──► 验证videos[] ──► return result
            │
            └──► 失败 ──► 捕获err ──► describeFailoverError ──► continue
                            │
                            ▼
                    所有candidate失败
                            │
                            ▼
                throwCapabilityGenerationFailure()
```

---

## 6. 结果验证

```typescript
if (!Array.isArray(result.videos) || result.videos.length === 0) {
  throw new Error("Video generation provider returned no videos.");
}
for (const [index, video] of result.videos.entries()) {
  if (!video.buffer && !video.url) {
    throw new Error(`Video at index ${index} has neither buffer nor url.`);
  }
}
```

---

## 7. 错误处理 - FailoverError

```typescript
catch (err) {
  lastError = err;
  const described = isFailoverError(err) ? describeFailoverError(err) : undefined;
  attempts.push({
    provider: candidate.provider,
    model: candidate.model,
    error: described?.message ?? formatErrorMessage(err),
    reason: described?.reason,
    status: described?.status,
    code: described?.code,
  });
}
```

**核心逻辑**：
- 捕获Provider抛出的异常
- 如果是FailoverError类型，提取结构化的reason/status/code字段
- 记录到attempts数组用于最终汇总

---

## 8. 能力类型结构

```typescript
VideoGenerationProviderCapabilities
├── generate?: VideoGenerationModeCapabilities        // 文字生视频
├── imageToVideo?: VideoGenerationTransformCapabilities  // 图生视频
└── videoToVideo?: VideoGenerationTransformCapabilities  // 视频生视频

VideoGenerationModeCapabilities
├── maxInputImages, maxInputVideos, maxInputAudios
├── maxDurationSeconds, supportedDurationSeconds[]
├── sizes[], aspectRatios[], resolutions[]
├── supportsSize, supportsAspectRatio, supportsResolution
├── supportsAudio, supportsWatermark
└── providerOptions?: Record<string, "number"|"boolean"|"string">
```

---

## 9. 核心技术亮点

### 🏆 **架构设计亮点**

1. **多Provider回退**：按优先级尝试多个Provider
2. **能力检测Guard**：防止无效参数静默传递
3. **参数归一化**：resolveVideoGenerationOverrides自动snap到有效值

### ⚡ **性能优化亮点**

1. **Skip Warn优化**：首个skip记录warn，后续记录debug
2. **FailoverError结构化**：提取reason/code/status用于编程式处理

---

## 10. 总结

| 能力 | 说明 |
|------|------|
| **多Provider回退** | 按优先级尝试多个Provider/模型 |
| **能力检测** | 输入数量、Options Schema、时长上限 |
| **参数归一化** | 自动snap到Provider支持的值 |
| **结果验证** | 确保返回有效视频资产 |
| **错误汇总** | throwCapabilityGenerationFailure生成友好错误 |