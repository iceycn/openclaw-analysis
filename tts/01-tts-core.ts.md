# src/tts/ - 文字转语音系统详细分析

## 🏗️ 系统架构概述

OpenClaw的tts模块是**文字转语音(TTS)系统**，提供文本摘要、语言规范化、TTS配置管理等功能。

---

## 1. 核心模块结构

```
src/tts/
├── tts-core.ts          # TTS核心逻辑(211行)
├── tts.ts               # TTS主入口
├── provider-registry.ts # Provider注册表
├── provider-types.ts    # Provider类型定义
├── status-config.ts     # 状态配置
├── directives.ts        # TTS指令
└── ...其他辅助文件
```

---

## 2. TTS核心 (tts-core.ts)

### 2.1 核心常量

```typescript
const TEMP_FILE_CLEANUP_DELAY_MS = 5 * 60 * 1000;  // 5分钟临时文件清理延迟
```

---

### 2.2 参数规范化函数

#### requireInRange
```typescript
export function requireInRange(value: number, min: number, max: number, label: string): void
```
**功能**：验证数值是否在指定范围内
**错误**：抛出Error，提示范围要求

#### normalizeLanguageCode
```typescript
export function normalizeLanguageCode(code?: string): string | undefined
```
**功能**：规范化语言代码
**验证**：必须是2字母ISO 639-1代码(如en, de, fr)
**错误**：无效格式抛出Error

#### normalizeApplyTextNormalization
```typescript
export function normalizeApplyTextNormalization(mode?: string): "auto" | "on" | "off" | undefined
```
**功能**：规范化文本规范化模式
**有效值**："auto", "on", "off"

#### normalizeSeed
```typescript
export function normalizeSeed(seed?: number): number | undefined
```
**功能**：规范化随机种子
**范围**：0 到 4294967295
**处理**：向下取整

---

### 2.3 resolveSummaryModelRef

```typescript
function resolveSummaryModelRef(cfg: OpenClawConfig, config: ResolvedTtsConfig): SummaryModelSelection
```

**功能**：解析摘要模型引用

**优先级**：
1. 检查config.summaryModel覆盖
2. 有覆盖则使用aliasIndex解析
3. 无覆盖或解析失败则使用default模型

**返回值**：
```typescript
type SummaryModelSelection = {
  ref: ModelRef;           // 模型引用
  source: "summaryModel" | "default";  // 来源
}
```

---

### 2.4 summarizeText

```typescript
export async function summarizeText(
  params: {
    text: string;           // 待摘要文本
    targetLength: number;   // 目标长度
    cfg: OpenClawConfig;    // 配置
    config: ResolvedTtsConfig;  // TTS配置
    timeoutMs: number;      // 超时时间
  },
  deps: SummarizeTextDeps = resolveDefaultSummarizeTextDeps(),
): Promise<SummarizeResult>
```

**功能**：使用AI模型对长文本进行摘要

**核心算法**：
1. 验证targetLength范围(100-10000)
2. 解析摘要模型引用
3. 解析模型配置
4. 准备模型完成请求
5. 获取API Key
6. 设置超时控制(AbortController)
7. 调用completeSimple执行摘要
8. 验证和截断结果
9. 返回摘要结果

**超时处理**：
- 使用AbortController
- 超时后中止请求
- 清理定时器

**结果处理**：
- 只取第一个text类型的内容块
- 如果过长则截断提示

**返回值**：
```typescript
type SummarizeResult = {
  summary: string;        // 摘要文本
  latencyMs: number;      // 延迟毫秒
  inputLength: number;    // 输入长度
  outputLength: number;   // 输出长度
}
```

---

## 3. TTS Provider系统

### 3.1 Provider注册表

```typescript
// 提供TTS服务的Provider注册和管理
// 支持多种TTS Provider(如OpenAI, ElevenLabs等)
```

### 3.2 Provider类型

```typescript
type TtsProvider = {
  id: string;                    // Provider ID
  label?: string;                // 显示名称
  generateSpeech: (params: TtsRequest) => Promise<TtsResult>;
  isConfigured?: (ctx: TtsContext) => boolean;
}
```

---

## 4. TTS流程

```
输入文本
    ↓
文本摘要(如果需要)
    ↓
语言检测/规范化
    ↓
选择Provider
    ↓
调用Provider.generateSpeech
    ↓
返回音频数据(Buffer)
```

---

## 5. 设计亮点

| 特性 | 实现 | 说明 |
|------|------|------|
| **参数验证** | requireInRange/normalize* | 全面的参数规范化 |
| **模型选择** | resolveSummaryModelRef | 支持配置覆盖和默认回退 |
| **超时控制** | AbortController | 可控制的执行超时 |
| **依赖注入** | SummarizeTextDeps | 测试友好的依赖注入 |
| **临时文件** | TEMP_FILE_CLEANUP_DELAY_MS | 延迟清理避免竞争 |
| **语言支持** | ISO 639-1 | 标准语言代码支持 |
