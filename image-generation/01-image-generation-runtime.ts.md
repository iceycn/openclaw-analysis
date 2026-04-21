# src/image-generation/ - 图像生成Runtime详细分析

## 🏗️ 系统架构概述

OpenClaw的image-generation是**多Provider图像生成系统**，支持自动fallback、参数归一化和编辑/生成双模式。

---

## 1. 核心模块结构

```
src/image-generation/
├── runtime.ts           # 主入口,核心generateImage方法
├── runtime-types.ts     # Runtime参数和返回值类型
├── types.ts             # 核心类型定义
├── normalization.ts     # 参数标准化逻辑
├── provider-registry.ts # Provider注册与发现
├── model-ref.ts         # 模型引用解析
└── runtime.test.ts      # 测试文件
```

---

## 2. 核心类型定义

### 2.1 GenerateImageParams

```typescript
type GenerateImageParams = {
  cfg: OpenClawConfig                    // OpenClaw配置
  prompt: string                         // 图像生成提示词
  agentDir?: string                     // Agent目录
  authStore?: AuthProfileStore           // 认证存储
  modelOverride?: string                 // 模型覆盖
  count?: number                         // 生成数量
  size?: string                          // 尺寸(如"1024x1024")
  aspectRatio?: string                   // 宽高比(如"16:9")
  resolution?: ImageGenerationResolution // 分辨率("1K"|"2K"|"4K")
  inputImages?: ImageGenerationSourceImage[] // 输入图像(用于编辑模式)
}
```

### 2.2 GenerateImageRuntimeResult

```typescript
type GenerateImageRuntimeResult = {
  images: GeneratedImageAsset[]        // 生成的图像资产
  provider: string                       // 实际使用的provider ID
  model: string                          // 实际使用的模型
  attempts: FallbackAttempt[]           // 所有尝试记录
  normalization?: ImageGenerationNormalization // 归一化元数据
  metadata?: Record<string, unknown>     // 额外元数据
  ignoredOverrides: ImageGenerationIgnoredOverride[] // 被忽略的覆盖参数
}
```

---

## 3. 主入口方法 (runtime.ts)

### 3.1 generateImage核心算法

```
1. resolveCapabilityModelCandidates()
   - 优先级: modelOverride > primary > fallback > autoProviderFallback
   - 去重: 按provider/model组合去重

2. 验证候选模型数量
   - candidates.length === 0 → 抛出无配置错误

3. for each candidate (Fallback Loop)
   a. getImageGenerationProvider() 获取provider实例
   b. resolveImageGenerationOverrides() 参数标准化
   c. provider.generateImage() 调用实际生成
   d. 验证返回结果(images数组非空)
   e. 成功 → 返回结果
   f. 失败 → 记录attempt, continue到下一个candidate

4. 所有candidate失败 → throwCapabilityGenerationFailure()
```

---

## 4. 多Provider Fallback机制

### 4.1 候选模型解析优先级

```
1. modelOverride - 用户明确指定的模型
2. primary - 主配置模型
3. fallback - 回退配置列表
4. autoProviderFallback - 自动发现的已配置provider
```

### 4.2 Fallback执行循环

```typescript
for (const candidate of candidates) {
  const provider = getImageGenerationProvider(candidate.provider, params.cfg)
  if (!provider) {
    // Provider不存在 → 记录错误,尝试下一个
    attempts.push({ provider, model, error: "No provider registered" })
    continue
  }
  
  try {
    const result = await provider.generateImage({...})
    if (!Array.isArray(result.images) || result.images.length === 0) {
      throw new Error("Provider returned no images.")
    }
    return { images, provider, model, attempts, ... }
  } catch (err) {
    // 失败 → 记录attempt,继续下一个provider
    attempts.push({ provider, model, error: described?.message, ... })
  }
}

throwCapabilityGenerationFailure({ capabilityLabel: "image generation", attempts, lastError })
```

---

## 5. 参数标准化处理 (normalization.ts)

### 5.1 resolveImageGenerationOverrides

```
Step 1: 确定当前模式
  - hasInputImages=true → 使用edit capabilities
  - hasInputImages=false → 使用generate capabilities

Step 2: Size标准化
  - 支持size的provider: resolveClosestSize()找最接近的尺寸
  - 不支持size但支持aspectRatio: 从size推导aspectRatio
  - 都不支持: 放入ignoredOverrides

Step 3: AspectRatio标准化
  - 支持aspectRatio的provider: resolveClosestAspectRatio()
  - 不支持aspectRatio但支持size: 从aspectRatio推导size
  - 都不支持: 放入ignoredOverrides

Step 4: Resolution标准化
  - 支持resolution的provider: resolveClosestResolution()
  - 不支持: 放入ignoredOverrides

Step 5: 清理不支持的参数

Step 6: 构建Normalization元数据
```

### 5.2 最近值解析算法

```typescript
// resolveClosestSize:
// - 计算分数: primary(纵横比差异) + secondary(面积差异) + tertiary(字符串排序)
// - 选择分数最低(最接近)的候选

// resolveClosestAspectRatio:
// - 使用对数尺度比较比例差异: Math.abs(Math.log(parsed.value / requested.value))
// - 三级评分机制

// resolveClosestResolution:
// - 按预定义顺序["1K","2K","4K"]计算索引距离
// - 选择索引差值最小的分辨率
```

---

## 6. Provider注册机制 (provider-registry.ts)

### 6.1 Provider注册流程

```typescript
// 1. 规范化Provider ID(normalizeProviderId)
// 2. 安全检查: 过滤__proto__、constructor、prototype等危险ID
// 3. 建立canonical和aliases两个Map
// 4. 遍历内置Provider + 插件Provider
```

### 6.2 获取Provider

```typescript
// 支持通过ID或别名获取
// 返回undefined表示Provider不存在或未配置
```

---

## 7. 完整流程时序图

```
Client调用generateImage(params)
         │
         ▼
resolveCapabilityModelCandidates()
  - modelOverride > primary > fallback > autoProviderFallback
  - 去重 + 按优先级排序
         │
         ▼ (candidates = [{provider, model}, ...])
         
for candidate in candidates:
  │
  ├─getImageGenerationProvider(provider)
  │  └─ Provider不存在? → 记录attempt, continue
  │
  ├─resolveImageGenerationOverrides()
  │  ├─ 检测inputImages判定模式(edit vs generate)
  │  ├─ Size/AspectRatio/Resolution标准化
  │  └─ 返回{ size, aspectRatio, resolution, ignoredOverrides, normalization }
  │
  ├─provider.generateImage()
  │  └─ Provider特定实现
  │
  ├─ 验证结果
  │  └─ images为空? → throw Error
  │
  └─ 成功 → 返回GenerateImageRuntimeResult

所有candidate失败
         │
         ▼
throwCapabilityGenerationFailure()
```

---

## 8. 关键设计亮点

| 特性 | 实现位置 | 说明 |
|------|----------|------|
| **Fallback自动切换** | runtime.ts:52-117 | 遍历candidates,失败自动切换下一个 |
| **参数归一化** | normalization.ts:34-204 | provider能力不同时自动转换/忽略参数 |
| **编辑/生成模式区分** | normalization.ts:41-44 | 根据是否有inputImages选择不同capabilities |
| **安全ID验证** | provider-registry.ts:18-20 | 过滤危险prototype keys |
| **去重机制** | runtime-shared.ts:148-159 | 按provider/model组合去重 |
| **渐进式失败** | runtime-shared.ts:454-474 | 单个失败直接抛,多个失败聚合信息 |