# src/music-generation/ - 音乐生成Runtime详细分析

## 🏗️ 系统架构概述

OpenClaw的music-generation是**多Provider音乐生成系统**，与image-generation架构类似，支持自动fallback和参数归一化。

---

## 1. 核心模块结构

```
src/music-generation/
├── runtime.ts           # 主入口,核心generateMusic方法
├── runtime-types.ts     # Runtime参数和返回值类型
├── types.ts             # 核心类型定义(Provider/Result等)
├── normalization.ts     # 参数标准化逻辑
├── capabilities.ts      # Provider能力解析
├── provider-registry.ts # Provider注册与发现
├── model-ref.ts         # 模型引用解析
└── runtime.test.ts      # 测试文件
```

---

## 2. 核心类型定义

### 2.1 GenerateMusicParams (runtime-types.ts)

```typescript
type GenerateMusicParams = {
  cfg: OpenClawConfig                    // OpenClaw配置
  prompt: string                          // 音乐生成提示词
  agentDir?: string                       // Agent目录
  authStore?: AuthProfileStore            // 认证存储
  modelOverride?: string                   // 模型覆盖
  lyrics?: string                         // 歌词
  instrumental?: boolean                 // 是否纯音乐
  durationSeconds?: number               // 时长(秒)
  format?: "mp3" | "wav"                // 输出格式
  inputImages?: MusicGenerationSourceImage[] // 输入图像
}
```

### 2.2 GenerateMusicRuntimeResult (runtime-types.ts)

```typescript
type GenerateMusicRuntimeResult = {
  tracks: GeneratedMusicAsset[]        // 生成的音乐资产
  provider: string                       // 实际使用的provider ID
  model: string                          // 实际使用的模型
  attempts: FallbackAttempt[]           // 所有尝试记录
  lyrics?: string[]                      // 生成或使用的歌词
  normalization?: MusicGenerationNormalization // 归一化元数据
  metadata?: Record<string, unknown>     // 额外元数据
  ignoredOverrides: MusicGenerationIgnoredOverride[] // 被忽略的覆盖参数
}
```

### 2.3 MusicGenerationProvider (types.ts)

```typescript
type MusicGenerationProvider = {
  id: string
  aliases?: string[]
  label?: string
  defaultModel?: string
  models?: string[]
  capabilities: MusicGenerationProviderCapabilities
  isConfigured?: (ctx: MusicGenerationProviderConfiguredContext) => boolean
  generateMusic: (req: MusicGenerationRequest) => Promise<MusicGenerationResult>
}
```

---

## 3. 主入口方法 (runtime.ts)

### 3.1 generateMusic核心算法

```typescript
// 核心流程(与image-generation类似):
// 1. resolveCapabilityModelCandidates()解析候选模型
// 2. 验证候选模型数量(candidates.length === 0 → 抛出错误)
// 3. for each candidate (Fallback Loop):
//    a. getMusicGenerationProvider()获取provider实例
//    b. resolveMusicGenerationOverrides()参数标准化
//    c. provider.generateMusic()调用实际生成
//    d. 验证返回结果(tracks数组非空)
//    e. 成功 → 返回结果
//    f. 失败 → 记录attempt, continue到下一个candidate
// 4. 所有candidate失败 → throwCapabilityGenerationFailure()
```

### 3.2 generateMusic完整代码流程

```typescript
// 候选模型解析
const candidates = resolveCapabilityModelCandidates({
  cfg: params.cfg,
  modelConfig: params.cfg.agents?.defaults?.musicGenerationModel,
  modelOverride: params.modelOverride,
  parseModelRef: parseMusicGenerationModelRef,
  agentDir: params.agentDir,
  listProviders: listMusicGenerationProviders,
})

// 空检查
if (candidates.length === 0) {
  throw new Error(buildNoCapabilityModelConfiguredMessage({
    capabilityLabel: "music-generation",
    modelConfigKey: "musicGenerationModel",
    providers: listMusicGenerationProviders(params.cfg),
    fallbackSampleRef: "google/lyria-3-clip-preview",
  }))
}

// Fallback循环
for (const candidate of candidates) {
  const provider = getMusicGenerationProvider(candidate.provider, params.cfg)
  if (!provider) {
    // Provider不存在 → 记录错误,尝试下一个
    attempts.push({ provider, model, error: "No provider registered" })
    continue
  }
  
  try {
    // 参数标准化
    const sanitized = resolveMusicGenerationOverrides({
      provider,
      model: candidate.model,
      lyrics: params.lyrics,
      instrumental: params.instrumental,
      durationSeconds: params.durationSeconds,
      format: params.format,
      inputImages: params.inputImages,
    })
    
    // 调用provider生成
    const result = await provider.generateMusic({...})
    
    // 验证结果
    if (!Array.isArray(result.tracks) || result.tracks.length === 0) {
      throw new Error("Music generation provider returned no tracks.")
    }
    
    // 返回成功结果
    return {
      tracks: result.tracks,
      provider: candidate.provider,
      model: result.model ?? candidate.model,
      attempts,
      lyrics: result.lyrics,
      normalization: sanitized.normalization,
      metadata: {...result.metadata, ...buildMediaGenerationNormalizationMetadata({...})},
      ignoredOverrides: sanitized.ignoredOverrides,
    }
  } catch (err) {
    // 失败 → 记录attempt,继续下一个provider
    attempts.push({ provider, model, error: described?.message, ... })
  }
}

// 所有provider都失败
throwCapabilityGenerationFailure({...})
```

---

## 4. 参数标准化处理 (normalization.ts)

### 4.1 resolveMusicGenerationOverrides

```typescript
// 核心逻辑:
// 1. resolveMusicGenerationModeCapabilities()获取当前模式的能力
// 2. 根据capabilities处理每个参数:

// lyrics处理:
// - 如果lyrics不为空但不支持 → 放入ignoredOverrides

// instrumental处理:
// - 如果instrumental为boolean但不支持 → 放入ignoredOverrides

// durationSeconds处理:
// - 不支持duration → 放入ignoredOverrides
// - 支持duration → normalizeDurationToClosestMax()归一化

// format处理:
// - 不支持format → 放入ignoredOverrides
// - 如果有supportedFormatsByModel → 检查model特定的格式
// - 否则检查通用的supportedFormats
// - 如果格式不在列表中 → 放入ignoredOverrides

// 返回: { lyrics, instrumental, durationSeconds, format, ignoredOverrides, normalization }
```

---

## 5. Provider注册机制 (provider-registry.ts)

### 5.1 Provider注册流程

```typescript
// 1. normalizeMusicGenerationProviderId()规范化ID
// 2. 安全检查: isSafeMusicGenerationProviderId过滤危险ID
// 3. 建立canonical和aliases两个Map
// 4. BUILTIN_MUSIC_GENERATION_PROVIDERS(当前为空) + 插件Provider
```

### 5.2 安全ID验证

```typescript
// 危险ID列表: __proto__, constructor, prototype
// UNSAFE_PROVIDER_IDS = new Set(["__proto__", "constructor", "prototype"])
```

---

## 6. 核心类型详解 (types.ts)

### 6.1 输出格式

```typescript
type MusicGenerationOutputFormat = "mp3" | "wav"
```

### 6.2 生成的音乐资产

```typescript
type GeneratedMusicAsset = {
  buffer: Buffer                       // 音频数据
  mimeType: string                    // MIME类型
  fileName?: string                   // 文件名
  metadata?: Record<string, unknown>  // 元数据
}
```

### 6.3 音乐生成模式

```typescript
type MusicGenerationMode = "generate" | "edit"
```

### 6.4 能力定义

```typescript
type MusicGenerationModeCapabilities = {
  maxTracks?: number
  maxDurationSeconds?: number
  supportsLyrics?: boolean
  supportsInstrumental?: boolean
  supportsDuration?: boolean
  supportsFormat?: boolean
  supportedFormats?: readonly MusicGenerationOutputFormat[]
  supportedFormatsByModel?: Readonly<Record<string, readonly MusicGenerationOutputFormat[]>>
}

type MusicGenerationEditCapabilities = MusicGenerationModeCapabilities & {
  enabled: boolean
  maxInputImages?: number
}
```

---

## 7. 完整流程时序图

```
Client调用generateMusic(params)
         │
         ▼
resolveCapabilityModelCandidates()
  - modelOverride > primary > fallback > autoProviderFallback
  - 去重 + 按优先级排序
         │
         ▼ (candidates = [{provider, model}, ...])
         
for candidate in candidates:
  │
  ├─getMusicGenerationProvider(provider)
  │  └─ Provider不存在? → 记录attempt, continue
  │
  ├─resolveMusicGenerationOverrides()
  │  ├─ 检测inputImages数量选择模式(generate vs edit)
  │  ├─ lyrics处理(不支持则忽略)
  │  ├─ instrumental处理(不支持则忽略)
  │  ├─ durationSeconds归一化(按maxDurationSeconds)
  │  └─ format处理(检查supportedFormats列表)
  │
  ├─provider.generateMusic()
  │  └─ Provider特定实现
  │
  ├─ 验证结果
  │  └─ tracks为空? → throw Error
  │
  └─ 成功 → 返回GenerateMusicRuntimeResult

所有candidate失败
         │
         ▼
throwCapabilityGenerationFailure()
```

---

## 8. 与image-generation的对比

| 特性 | image-generation | music-generation |
|------|------------------|------------------|
| **生成内容** | 图像 | 音乐 |
| **尺寸参数** | size, aspectRatio, resolution | durationSeconds |
| **编辑模式** | inputImages支持编辑 | inputImages支持编辑 |
| **输出格式** | 多种图片格式 | mp3/wav |
| **Fallback机制** | ✅ 完整支持 | ✅ 完整支持 |
| **参数归一化** | ✅ 完整支持 | ✅ 完整支持 |
| **Provider注册** | ✅ 完整支持 | ✅ 完整支持 |
| **内置Provider** | 有 | 空(BUILTIN为空) |

---

## 9. 关键设计亮点

| 特性 | 实现位置 | 说明 |
|------|----------|------|
| **Fallback自动切换** | runtime.ts:51-118 | 遍历candidates,失败自动切换下一个 |
| **参数归一化** | normalization.ts:23-105 | provider能力不同时自动转换/忽略参数 |
| **模式选择** | capabilities.ts | 根据inputImages数量选择generate/edit模式 |
| **安全ID验证** | provider-registry.ts:8,18-20 | 过滤危险prototype keys |
| **Format按Model** | normalization.ts:84-92 | 支持按model指定不同的format列表 |
| **Duration归一化** | normalization.ts:66-80 | 按maxDurationSeconds归一化时长 |