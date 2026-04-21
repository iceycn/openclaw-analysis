# src/media-understanding/ - 媒体理解管道详细分析

## 🏗️ 系统架构概述

OpenClaw的media-understanding是**多模态媒体理解管道**，支持图像描述、音频转写、视频理解，通过Provider API或本地CLI执行媒体理解任务。

---

## 1. 核心模块结构

```
src/media-understanding/
├── runner.ts                    # 媒体理解核心运行器
├── runner.entries.ts            # 条目级运行逻辑
├── apply.ts                     # 应用层逻辑
├── attachments.cache.ts         # 附件缓存
├── audio-transcription-runner.ts # 音频转录运行器
├── openai-compatible-audio.ts   # OpenAI兼容音频层
├── image.ts                     # 图像处理
├── detect.ts                    # 媒体类型检测
└── types.ts                     # 类型定义
```

---

## 2. 核心运行器 (runner.ts)

### 2.1 辅助函数

| 函数 | 功能 |
|------|------|
| providerSupportsCapability | 判断Provider是否支持特定媒体能力 |
| resolveConfiguredKeyProviderOrder | 解析配置中的Provider顺序 |
| resolveConfiguredImageModelId | 从配置中查找图像模型ID |
| resolveCatalogImageModelId | 从模型目录中查找Vision模型 |
| resolveAutoImageModelId | 智能解析图像模型ID |
| buildProviderRegistry | 构建Provider注册表 |

---

### 2.2 本地CLI检测

| 函数 | 功能 | 说明 |
|------|------|------|
| findBinary / hasBinary | 在系统PATH中查找可执行文件 | Windows兼容PATHEXT |
| probeGeminiCli | 探测gemini CLI是否可用 | 超时8000ms |
| resolveLocalWhisperCppEntry | 解析本地whisper.cpp配置 | 离线语音识别 |
| resolveLocalWhisperEntry | 解析本地whisper配置 | |
| resolveSherpaOnnxEntry | 解析sherpa-onnx配置 | |
| resolveLocalAudioEntry | 按优先级解析本地音频CLI | sherpa > whisper-cli > whisper |

---

### 2.3 resolveKeyEntry

```typescript
async function resolveKeyEntry(params: {
  cfg: OpenClawConfig
  agentDir?: string
  providerRegistry: ProviderRegistry
  capability: MediaUnderstandingCapability
  activeModel?: ActiveMediaModel
}): Promise<MediaUnderstandingModelConfig | null>
```

**功能**：解析API Key方式（Provider）的模型配置

**核心逻辑**：
- 优先使用activeModel
- 遍历配置的Provider顺序，查找第一个可用的

---

### 2.4 resolveAutoEntries

```typescript
async function resolveAutoEntries(params: {
  cfg: OpenClawConfig
  agentDir?: string
  providerRegistry: ProviderRegistry
  capability: MediaUnderstandingCapability
  activeModel?: ActiveMediaModel
}): Promise<MediaUnderstandingModelConfig[]>
```

**功能**：解析自动模式的模型配置列表

**优先级（audio）**：
1. activeModel
2. 本地CLI
3. gemini CLI
4. Key Provider

**优先级（image）**：
1. activeModel
2. Agent默认
3. gemini CLI
4. Key Provider

---

### 2.5 runAttachmentEntries

```typescript
async function runAttachmentEntries(params: {
  capability: MediaUnderstandingCapability
  cfg: OpenClawConfig
  ctx: MsgContext
  attachmentIndex: number
  agentDir?: string
  providerRegistry: ProviderRegistry
  cache: MediaAttachmentCache
  entries: MediaUnderstandingModelConfig[]
  config?: MediaUnderstandingConfig
}): Promise<{
  output: MediaUnderstandingOutput | null
  attempts: MediaUnderstandingModelDecision[]
}>
```

**功能**：对单个附件运行所有模型条目

**错误处理**：
- MediaUnderstandingSkipError → 记录为skipped，继续尝试下一个
- 其他错误 → 记录为failed
- 成功 → 返回output并停止迭代

---

### 2.6 runCapability - 核心方法

```typescript
export async function runCapability(params: {
  capability: MediaUnderstandingCapability
  cfg: OpenClawConfig
  ctx: MsgContext
  attachments: MediaAttachmentCache
  media: MediaAttachment[]
  agentDir?: string
  providerRegistry: ProviderRegistry
  config?: MediaUnderstandingConfig
  activeModel?: ActiveMediaModel
}): Promise<RunCapabilityResult>
```

**功能**：执行特定媒体能力的完整理解流程

**核心算法**：
1. 检查config.enabled === false → 返回disabled
2. 根据policy选择附件 → 无附件返回no-attachment
3. 解析scope决策 → deny返回scope-deny
4. **Vision原生跳过**：如果主模型支持Vision，直接跳过图像理解
5. 解析模型条目 → 无条目则自动解析
6. 遍历附件执行runAttachmentEntries()
7. 汇总决策（success/failed/skipped）

---

## 3. 条目级运行逻辑 (runner.entries.ts)

### 3.1 buildModelDecision

```typescript
export function buildModelDecision(params: {
  entry: MediaUnderstandingModelConfig
  entryType: "provider" | "cli"
  outcome: MediaUnderstandingModelDecision["outcome"]
  reason?: string
}): MediaUnderstandingModelDecision
```

**功能**：构建标准化的模型决策对象

**区分类型**：cli用command作为provider；provider用providerId

---

### 3.2 runProviderEntry - 核心方法

```typescript
export async function runProviderEntry(params: {
  capability: MediaUnderstandingCapability
  entry: MediaUnderstandingModelConfig
  cfg: OpenClawConfig
  ctx: MsgContext
  attachmentIndex: number
  cache: MediaAttachmentCache
  agentDir?: string
  providerRegistry: ProviderRegistry
  config?: MediaUnderstandingConfig
}): Promise<MediaUnderstandingOutput | null>
```

**功能**：通过Provider API执行媒体理解

**三种能力处理**：

| 能力 | 调用方法 | 输出类型 |
|------|---------|---------|
| image | provider.describeImage | image.description |
| audio | provider.transcribeAudio | audio.transcription |
| video | provider.describeVideo | video.description |

**核心逻辑**：
- 图像理解：使用describeImageWithModel作为fallback
- 音频转写：支持API Key轮换
- 视频理解：校验base64编码大小是否超限

---

### 3.3 runCliEntry

```typescript
export async function runCliEntry(params: {
  capability: MediaUnderstandingCapability
  entry: MediaUnderstandingModelConfig
  cfg: OpenClawConfig
  ctx: MsgContext
  attachmentIndex: number
  cache: MediaAttachmentCache
  config?: MediaUnderstandingConfig
}): Promise<MediaUnderstandingOutput | null>
```

**功能**：通过本地CLI执行媒体理解

**核心算法**：
1. 获取媒体路径（可能需要ffmpeg转换）
2. 模板化替换参数（{{MediaPath}}, {{Prompt}}, {{OutputDir}}等）
3. 执行CLI命令
4. 解析输出（文件输出/stdout）
5. **清理**：临时目录在finally块删除

**支持的CLI**：whisper-cli, whisper, parakeet-mlx, gemini, sherpa-onnx-offline

---

## 4. 应用层逻辑 (apply.ts)

### 4.1 extractFileBlocks

```typescript
async function extractFileBlocks(params: {
  attachments: ReturnType<typeof normalizeMediaAttachments>
  cache: ReturnType<typeof createMediaAttachmentCache>
  limits: ReturnType<typeof resolveFileLimits>
  skipAttachmentIndexes?: Set<number>
}): Promise<string[]>
```

**功能**：从附件中提取可文本化的内容块

**支持的文件类型**：
- CSV, TSV, TXT, MD, JSON, YAML等文本文件
- XML/YAML/JavaScript等MIME类型
- PDF（通过extractFileContentFromSource）

**文本检测逻辑**：
1. UTF-16 BOM检测
2. UTF-8解码尝试
3. 可打印字符比例>85%判断为文本
4. CP1252遗留编码处理

---

### 4.2 applyMediaUnderstanding - 核心方法

```typescript
export async function applyMediaUnderstanding(params: {
  ctx: MsgContext
  cfg: OpenClawConfig
  agentDir?: string
  providers?: Record<string, MediaUnderstandingProvider>
  activeModel?: ActiveMediaModel
}): Promise<ApplyMediaUnderstandingResult>
```

**功能**：媒体理解的主入口，协调所有媒体能力

**执行顺序**：image → audio → video（按CAPABILITY_ORDER）

**并发控制**：通过runWithConcurrency控制并发数

**输出处理**：
1. 收集所有outputs和decisions
2. 格式化body
3. 音频转写：更新ctx.CommandBody/ctx.RawBody，可选echo
4. 提取文件文本块并追加到body
5. 调用finalizeInboundContext标记已处理

---

## 5. 附件缓存 (attachments.cache.ts)

### 5.1 MediaAttachmentCache类

#### getBuffer

```typescript
async getBuffer(params: {
  attachmentIndex: number
  maxBytes: number
  timeoutMs: number
}): Promise<MediaBufferResult>
```

**功能**：获取附件的二进制内容

**缓存层级**：
1. 已缓存buffer → 直接返回
2. 已解析路径 → 读取本地文件
3. URL → 远程获取

**错误处理**：
- maxBytes超限 → MediaUnderstandingSkipError("maxBytes")
- 超时 → MediaUnderstandingSkipError("timeout")
- 路径不允许 → MediaUnderstandingSkipError("blocked")

---

#### getPath

```typescript
async getPath(params: {
  attachmentIndex: number
  maxBytes?: number
  timeoutMs: number
}): Promise<MediaPathResult>
```

**功能**：获取附件的本地路径

**策略**：
1. 已有resolvedPath → 返回
2. 已有tempPath → 返回
3. 都无 → 获取buffer，写入临时文件

---

#### cleanup

```typescript
async cleanup(): Promise<void>
```

**功能**：清理所有临时文件

---

## 6. 图像处理 (image.ts)

### 6.1 describeImagesWithModel

```typescript
export async function describeImagesWithModel(
  params: ImagesDescriptionRequest
): Promise<ImagesDescriptionResult>
```

**功能**：使用模型描述多张图像

**核心算法**：
1. 尝试使用主模型（Pi模型发现运行时）
2. 如果是MiniMax VLM模型且报错Unknown model，fallback到MiniMax API
3. 构建Pi-AI context（base64编码图像）
4. 调用complete()获取描述

---

### 6.2 describeImageWithModel

```typescript
export async function describeImageWithModel(
  params: ImageDescriptionRequest
): Promise<ImageDescriptionResult>
```

**功能**：单张图像描述的便捷封装，调用describeImagesWithModel

---

### 6.3 describeImagesWithMinimax

```typescript
async function describeImagesWithMinimax(params: {
  apiKey: string
  modelId: string
  modelBaseUrl?: string
  prompt: string
  images: Array<{ buffer: Buffer; mime?: string }>
}): Promise<ImagesDescriptionResult>
```

**功能**：MiniMax VLM图像理解专用方法

**多图处理**：逐张调用，拼接到响应文本

---

## 7. 错误处理机制总结

| 错误类型 | 来源 | 处理策略 |
|---------|------|---------|
| MediaUnderstandingSkipError | 附件缓存/大小/权限 | 记录为skipped，尝试下一个模型 |
| MediaFetchError | 远程获取超限 | 转换为SkipError |
| Unknown model | Provider模型不存在 | MiniMax专用fallback |
| API Key错误 | Provider认证失败 | API Key轮换重试 |

---

## 8. 类型导出摘要

```typescript
// 主要输出类型
type MediaUnderstandingOutput = 
  | { kind: "image.description"; attachmentIndex: number; text: string; provider: string; model: string }
  | { kind: "audio.transcription"; attachmentIndex: number; text: string; provider: string; model: string }
  | { kind: "video.description"; attachmentIndex: number; text: string; provider: string; model: string }

type MediaUnderstandingDecision = {
  capability: MediaUnderstandingCapability
  outcome: "success" | "failed" | "skipped" | "disabled" | "no-attachment" | "scope-deny"
  attachments: Array<{
    attachmentIndex: number
    attempts: MediaUnderstandingModelDecision[]
    chosen?: MediaUnderstandingModelDecision
  }>
}
```
