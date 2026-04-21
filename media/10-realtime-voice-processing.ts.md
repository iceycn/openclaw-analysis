# 实时语音处理与重采样算法详细分析

## 🏗️ 系统架构概述

OpenClaw的实时语音处理系统采用**电信级音频处理算法**，通过**31-tap Hann窗 FIR滤波器**实现高质量重采样，结合**G.711 μ-law编码**实现64kbps语音压缩，为实时通信提供低延迟、高质量的音频处理能力。

---

## 1. 核心DSP算法 - 31-tap Hann窗低通滤波器

**文件位置**：`extensions/voice-call/src/telephony-audio.ts:20-52`

### `sampleBandlimited()` - 核心重采样算法

```typescript
function sampleBandlimited(
  input: Buffer,
  inputSamples: number,
  srcPos: number,              // 浮点数位置，支持分数采样
  cutoffCyclesPerSample: number // 归一化截止频率
): number {
  // 滤波器参数
  const half = 15;  // 31-tap → 中心点15，左右各15个抽头
  let weighted = 0;
  let weightSum = 0;
  
  // 遍历所有抽头
  for (let tapIndex = -half; tapIndex <= half; tapIndex++) {
    const sampleIndex = Math.floor(srcPos) + tapIndex;
    
    // 边界检查：跳过无效采样
    if (sampleIndex < 0 || sampleIndex >= inputSamples) continue;
    
    // 计算归一化距离
    const distance = srcPos - (Math.floor(srcPos) + tapIndex); // 等于 srcPos - sampleIndex
    const x = distance * cutoffCyclesPerSample; // 归一化频率位置
    
    // sinc函数（理想低通滤波器响应）
    const sinc = x === 0 ? 1 : Math.sin(Math.PI * x) / (Math.PI * x);
    
    // Hann窗函数（减少振铃效应）
    const window = 0.5 - 0.5 * Math.cos((2 * Math.PI * tapIndex) / (31 - 1));
    
    // 滤波器系数
    const coeff = 2 * cutoffCyclesPerSample * sinc * window;
    
    // 加权累加
    weighted += input.readInt16LE(sampleIndex * 2) * coeff;
    weightSum += coeff;
  }
  
  // 归一化
  return weightSum !== 0 ? weighted / weightSum : 0;
}
```

### 算法图解

```
┌─────────────────────────────────────────────────────────────┐
│                    31-Tap Hann 窗低通滤波器                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  输入: srcPos = 3.7 (非整数位置，需插值)                        │
│                                                              │
│  ┌────┬────┬────┬────┬────┬────┬────┐                      │
│  │ 0  │ 1  │ 2  │ 3  │ 4  │ 5  │ 6  │  ← 输入样本索引    │
│  └────┴────┴────┴────┴────┴────┴────┘                      │
│              ↑                                              │
│         center=3, half=15                                  │
│         tap范围: [center-15, center+15] = [-12, 18]        │
│                                                              │
│  每个tap的权重计算:                                          │
│  1. lowPass = 2 × cutoff × sinc(2 × cutoff × distance)     │
│  2. window = 0.5 - 0.5 × cos(2π × tapIndex / 30) ← Hann窗 │
│  3. coeff = lowPass × window                               │
│                                                              │
│  输出: weightedSum / weightSum (归一化加权平均)               │
└─────────────────────────────────────────────────────────────┘
```

### Hann窗函数特性

| tapIndex | window值 | 作用 |
|----------|---------|------|
| 0 (边缘) | 0.0 | 边缘衰减，抑制高频旁瓣 |
| 15 (中心) | 1.0 | 中心位置，最大权重 |
| 30 (边缘) | 0.0 | 边缘衰减 |

---

## 2. 重采样到8kHz `resamplePcmTo8k()`

**文件位置**：`extensions/voice-call/src/telephony-audio.ts:57-82`

```typescript
function resamplePcmTo8k(input: Buffer, inputSampleRate: number): Buffer {
  // 快速路径：已经是8kHz直接返回
  if (inputSampleRate === TELEPHONY_SAMPLE_RATE) return input;
  
  // 计算重采样比
  const ratio = inputSampleRate / TELEPHONY_SAMPLE_RATE;  // 例如 48000/8000 = 6
  const outputSamples = Math.floor(inputSamples / ratio);
  
  // 计算截止频率（带保护系数）
  // 0.5是奈奎斯特频率(归一化)，0.94是保护系数
  const downsampleCutoff = ratio > 1 
    ? (0.5 * RESAMPLE_CUTOFF_GUARD) / ratio 
    : 0.5 * RESAMPLE_CUTOFF_GUARD;
  
  // 创建输出缓冲区
  const output = Buffer.alloc(outputSamples * 2);  // 16-bit = 2字节
  
  // 对每个输出样本进行重采样
  for (let i = 0; i < outputSamples; i++) {
    const srcPos = i * ratio;  // 逆映射
    const sample = sampleBandlimited(input, inputSamples, srcPos, downsampleCutoff);
    output.writeInt16LE(clamp16(Math.round(sample)), i * 2);
  }
  
  return output;
}
```

### 多采样率支持

| 输入采样率 | ratio | 输出样本数 | 截止频率 |
|-----------|-------|-----------|---------|
| 8kHz | 1 | 不变 | 0.47 |
| 16kHz | 2 | 一半 | 0.235 |
| 44.1kHz | 5.5125 | 约1/5.5 | 0.085 |
| 48kHz | 6 | 约1/6 | 0.078 |

---

## 3. G.711 μ-law编码

**文件位置**：`extensions/voice-call/src/telephony-audio.ts:115-135`

### `linearToMulaw()` - μ-law压缩算法

```typescript
const BIAS = 132;   // μ-law偏置值
const CLIP = 32635; // 限幅阈值

function linearToMulaw(sample: number): number {
  // 1. 符号位处理
  const sign = sample < 0 ? 0x80 : 0;
  if (sample < 0) sample = -sample;
  if (sample > CLIP) sample = CLIP;  // 限幅
  
  // 2. 添加偏置
  sample += BIAS;
  
  // 3. 找到指数（最高有效位）
  let exponent = 7;
  for (let expMask = 0x4000; (sample & expMask) === 0 && exponent > 0; exponent--) {
    expMask >>= 1;
  }
  
  // 4. 提取尾码（指数后的4位）
  const mantissa = (sample >> (exponent + 3)) & 0x0f;
  
  // 5. μ-law编码：按位取反 + 组合格式
  return ~(sign | (exponent << 4) | mantissa) & 0xff;
}
```

### G.711 μ-law编码原理

```
┌────────────────────────────────────────────────────────────────┐
│                      μ-law 压缩算法 (ITU-T G.711)                 │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│   线性输入范围: [-32768, +32767]                                  │
│                        ↓                                        │
│   ┌──────────────────────────────────────┐                     │
│   │  1. 添加偏置 BIAS = 132                                     │ │
│   │  2. 找到最高有效位 (exponent)                                │ │
│   │  3. 提取4位尾码 (mantissa)                                  │ │
│   │  4. 组合: sign | (exponent << 4) | mantissa                 │ │
│   │  5. 按位取反 (μ-law特性)                                    │ │
│   └──────────────────────────────────────┘                     │
│                        ↓                                        │
│   μ-law输出范围: [0, 255] (8-bit)                               │
│                                                                │
│   压缩效果: 16:8 = 2:1 压缩比                                    │
│   动态范围: 约14-bit 有效精度                                   │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### 编码示例

| 线性输入 | 符号 | 指数 | 尾码 | μ-law输出 |
|---------|-----|------|-----|----------|
| +32767 | 0 | 7 | 0xF | 0x7F |
| +1000 | 0 | 4 | ... | 0xA5 |
| -1000 | 0x80 | 4 | ... | 0x25 |

---

## 4. 一站式处理流水线 `convertPcmToMulaw8k()`

```typescript
export function convertPcmToMulaw8k(pcm: Buffer, inputSampleRate: number): Buffer {
  const pcm8k = resamplePcmTo8k(pcm, inputSampleRate);  // 重采样到8kHz
  return pcmToMulaw(pcm8k);                              // μ-law编码
}
```

### 完整处理流水线

```
输入PCM → [resamplePcmTo8k] → 8kHz PCM → [pcmToMulaw] → μ-law字节流
  ↑                                                    ↑
  │                                                    │
48kHz/16kHz/44.1kHz                                  8-bit μ-law
                                                      64kbps 带宽
```

---

## 5. 实时流处理 `chunkAudio()`

**文件位置**：`extensions/voice-call/src/telephony-audio.ts:107-113`

```typescript
export function chunkAudio(audio: Buffer, chunkSize = 160): Generator<Buffer, void, unknown> {
  return (function* () {
    for (let i = 0; i < audio.length; i += chunkSize) {
      yield audio.subarray(i, Math.min(i + chunkSize, audio.length));
    }
  })();
}
```

### 20ms帧原理

```typescript
// 8kHz采样率下：
// 帧大小 = 8000 samples/sec × 0.020 sec = 160 samples
// 每帧字节 = 160 samples × 1 byte/sample = 160 bytes (μ-law)
```

### RTP传输关键参数

| 参数 | 值 | 说明 |
|------|-----|------|
| 采样率 | 8kHz | 电话标准 |
| 帧长 | 20ms | 延迟与效率平衡 |
| 帧大小 | 160字节 | μ-law编码后 |
| 比特率 | 64kbps | G.711标准 |
| RTP timestamp增量 | 160 | 每帧增量 |

---

## 6. 核心技术亮点

### 🏆 **DSP算法亮点**

1. **31-tap FIR滤波器**：
   - 固定长度滤波器，恒定O(1)计算复杂度
   - Hann窗函数减少振铃效应
   - 抗混叠滤波确保高质量重采样

2. **归一化截止频率**：
   - `cutoffCyclesPerSample` = 0.5 / ratio
   - 保护系数0.94避免混叠
   - 适配任意输入采样率

3. **分数采样插值**：
   - `srcPos`支持浮点数
   - sinc函数实现精确分数采样
   - 加权平均实现平滑过渡

### ⚡ **性能优化亮点**

1. **快速路径**：
   - 8kHz输入直接返回
   - 避免不必要的计算

2. **边界预检查**：
   - `sampleIndex < 0 || sampleIndex >= inputSamples` 跳过
   - 减少分支预测失败

3. **Generator流式处理**：
   - 惰性计算，无需预加载完整音频
   - 内存高效，适合长时间通话

### 🛡️ **电信级标准**

1. **G.711 μ-law**：
   - ITU-T G.711国际标准
   - 64kbps语音压缩
   - 广泛兼容电话系统

2. **8kHz采样率**：
   - 语音信息保留完整（0-4kHz）
   - 带宽节省
   - 延迟低

---

## 7. 音频处理流水线总览

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        OpenClaw 实时语音处理流水线                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  输入源 (麦克风/文件)                                                         │
│       │                                                                    │
│       ▼                                                                    │
│  ┌─────────────────────────────────────────┐                                │
│  │         输入PCM (16-bit LE)              │                                │
│  │    任意采样率: 48kHz/44.1kHz/16kHz        │                                │
│  └─────────────────────────────────────────┘                                │
│                      │                                                       │
│                      ▼                                                       │
│  ┌─────────────────────────────────────────┐                                │
│  │      resamplePcmTo8k()                   │                                │
│  │  ┌───────────────────────────────────┐  │                                │
│  │  │ 31-tap Hann窗低通 FIR滤波器        │  │                                │
│  │  │ • 抗混叠滤波                       │  │                                │
│  │  │ • 分数采样插值                     │  │                                │
│  │  │ • 归一化加权求和                   │  │                                │
│  │  └───────────────────────────────────┘  │                                │
│  └─────────────────────────────────────────┘                                │
│                      │                                                       │
│                      ▼                                                       │
│  ┌─────────────────────────────────────────┐                                │
│  │         8kHz PCM (16-bit LE)            │                                │
│  └─────────────────────────────────────────┘                                │
│                      │                                                       │
│                      ▼                                                       │
│  ┌─────────────────────────────────────────┐                                │
│  │         linearToMulaw()                  │                                │
│  │  ┌───────────────────────────────────┐  │                                │
│  │  │ G.711 μ-law 压缩                   │  │                                │
│  │  │ • 16:8 压缩比                       │  │                                │
│  │  │ • BIAS偏置 + 指数编码               │  │                                │
│  │  │ • 动态范围 ~14-bit                  │  │                                │
│  │  └───────────────────────────────────┘  │                                │
│  └─────────────────────────────────────────┘                                │
│                      │                                                       │
│                      ▼                                                       │
│  ┌─────────────────────────────────────────┐                                │
│  │         μ-law 音频流 (8-bit)            │                                │
│  │         64 kbps 带宽                     │                                │
│  └─────────────────────────────────────────┘                                │
│                      │                                                       │
│                      ▼                                                       │
│  ┌─────────────────────────────────────────┐                                │
│  │         chunkAudio()                    │                                │
│  │  ┌───────────────────────────────────┐  │                                │
│  │  │ 20ms 分帧 (160 bytes/帧)           │  │                                │
│  │  │ Generator 流式输出                 │  │                                │
│  │  │ RTP-ready 分片                      │  │                                │
│  │  └───────────────────────────────────┘  │                                │
│  └─────────────────────────────────────────┘                                │
│                      │                                                       │
│                      ▼                                                       │
│              RTP传输 / 存储                                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 8. 总结

OpenClaw的实时语音处理系统是**电信级音频处理的典范**，展现了：

1. **高质量DSP算法**：31-tap Hann窗FIR滤波器实现精确重采样
2. **国际标准兼容**：G.711 μ-law编码，64kbps语音压缩
3. **实时流处理**：Generator分帧，低延迟传输
4. **纯JavaScript实现**：无Native依赖，跨平台兼容
5. **性能优化**：快速路径、边界预检查、O(1)复杂度

这是**现代实时通信系统**的优秀实践，为构建**高质量语音通话**提供了完整的技术解决方案。🏆