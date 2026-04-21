# MMR (Maximal Marginal Relevance) 算法系统详细分析

## 算法概述

MMR (Maximal Marginal Relevance) 是 OpenClaw 内存系统中实现的核心**智能文本相似度计算和多样性平衡算法**。该算法在信息检索中平衡**相关性**与**多样性**，确保搜索结果既相关又具有多样性。

**算法核心公式:**
```
MMR = λ × relevance - (1-λ) × max_similarity_to_selected
```

其中：
- **λ (lambda)**: 平衡参数，0 = 最大多样性，1 = 最大相关性，默认0.7
- **relevance**: 项目与查询的相关性得分
- **max_similarity_to_selected**: 与已选择项目的最大相似度

---

## 1. 多语言文本分词系统

### 1.1 `tokenize()` - 智能多语言分词

**方法签名:**
```typescript
export function tokenize(text: string): Set<string>
```

**功能说明:**
- 支持多语言文本的智能分词（ASCII + CJK字符）
- 针对中日韩字符的特殊处理（unigram + bigram）
- 保持原始文本中字符相邻关系的准确性
- 处理混合语言内容（如"我喜欢hello你好"）

详细的分词实现：
```typescript
export function tokenize(text: string): Set<string> {
    const lower = normalizeLowercaseStringOrEmpty(text);
    const ascii = lower.match(/[a-z0-9_]+/g) ?? [];

    // 跟踪CJK字符及其原始位置
    const chars = Array.from(lower);
    const cjkData: { char: string; index: number }[] = [];
    
    for (let i = 0; i < chars.length; i++) {
        if (CJK_RE.test(chars[i])) {
            cjkData.push({ char: chars[i], index: i });
        }
    }

    // 仅从原始相邻的CJK字符构建bigrams
    const bigrams: string[] = [];
    for (let i = 0; i < cjkData.length - 1; i++) {
        if (cjkData[i + 1].index === cjkData[i].index + 1) {
            bigrams.push(cjkData[i].char + cjkData[i + 1].char);
        }
    }

    const unigrams = cjkData.map((d) => d.char);
    return new Set([...ascii, ...bigrams, ...unigrams]);
}
```

**CJK字符范围定义:**
```typescript
/**
 * 匹配缺乏空格词边界的CJK族字符：
 * - CJK统一表意符号（中文汉字、日文汉字、韩文汉字）
 * - CJK扩展A区
 * - 平假名和片假名（日文）
 * - 韩文音节和字母（韩文）
 */
const CJK_RE = /[\u3040-\u309f\u30a0-\u30ff\u3400-\u4dbf\u4e00-\u9fff\uac00-\ud7af\u1100-\u11ff]/;
```

### 1.2 多语言支持特性

**ASCII字符处理:**
- 提取字母数字和下划线：`[a-z0-9_]+`
- 保持小写规范化
- 支持英文、数字、编程标识符

**CJK字符特殊处理:**
- **Unigrams**: 单个CJK字符作为token
- **Bigrams**: 相邻CJK字符对（保持原始相邻关系）
- **混合内容**: 正确处理"我喜欢hello你好"这类混合文本

**技术亮点:**
```typescript
// 正确处理混合语言：不会创建"欢你"这样的虚假bigram
// "我喜欢hello你好" → tokens: ["我", "喜", "欢", "hello", "你", "好", "喜欢", "你好"]
```

---

## 2. Jaccard相似度计算

### 2.1 `jaccardSimilarity()` - Jaccard相似度算法

**方法签名:**
```typescript
export function jaccardSimilarity(setA: Set<string>, setB: Set<string>): number
```

**算法原理:**
```
Jaccard(A,B) = |A ∩ B| / |A ∪ B|
```

**返回值范围:** [0, 1]，其中1表示完全相同

详细的Jaccard实现：
```typescript
export function jaccardSimilarity(setA: Set<string>, setB: Set<string>): number {
    // 边界情况处理
    if (setA.size === 0 && setB.size === 0) {
        return 1;  // 两个空集被认为是相同的
    }
    if (setA.size === 0 || setB.size === 0) {
        return 0;  // 一个空集与一个非空集的相似度为0
    }

    // 优化：遍历较小的集合
    let intersectionSize = 0;
    const smaller = setA.size <= setB.size ? setA : setB;
    const larger = setA.size <= setB.size ? setB : setA;

    for (const token of smaller) {
        if (larger.has(token)) {
            intersectionSize++;
        }
    }

    const unionSize = setA.size + setB.size - intersectionSize;
    return unionSize === 0 ? 0 : intersectionSize / unionSize;
}
```

### 2.2 `textSimilarity()` - 文本相似度计算

**方法签名:**
```typescript
export function textSimilarity(contentA: string, contentB: string): number
```

**功能说明:**
- 基于tokenize和Jaccard相似度的文本相似度计算
- 自动处理多语言混合内容
- 提供统一的文本相似度接口

实现：
```typescript
export function textSimilarity(contentA: string, contentB: string): number {
    return jaccardSimilarity(tokenize(contentA), tokenize(contentB));
}
```

---

## 3. MMR核心算法实现

### 3.1 `mmrRerank()` - MMR重排序算法

**方法签名:**
```typescript
export function mmrRerank<T extends MMRItem>(
  items: T[], 
  config: Partial<MMRConfig> = {}
): T[]
```

**算法步骤:**
1. **参数验证**: 检查MMR启用状态和lambda参数
2. **预处理**: tokenize所有项目并构建缓存
3. **分数归一化**: 将相关性得分归一化到[0,1]范围
4. **迭代选择**: 贪心算法选择MMR得分最高的项目
5. **结果返回**: 返回重排序后的项目列表

详细的MMR算法实现：
```typescript
export function mmrRerank<T extends MMRItem>(items: T[], config: Partial<MMRConfig> = {}): T[] {
    const { enabled = DEFAULT_MMR_CONFIG.enabled, lambda = DEFAULT_MMR_CONFIG.lambda } = config;

    // 早期退出条件
    if (!enabled || items.length <= 1) {
        return [...items];
    }

    // 限制lambda到有效范围
    const clampedLambda = Math.max(0, Math.min(1, lambda));

    // 如果lambda为1，只按相关性排序（无多样性惩罚）
    if (clampedLambda === 1) {
        return [...items].toSorted((a, b) => b.score - a.score);
    }

    // 预tokenize所有项目以提高效率
    const tokenCache = new Map<string, Set<string>>();
    for (const item of items) {
        tokenCache.set(item.id, tokenize(item.content));
    }

    // 将分数归一化到[0,1]以进行公平比较
    const maxScore = Math.max(...items.map((i) => i.score));
    const minScore = Math.min(...items.map((i) => i.score));
    const scoreRange = maxScore - minScore;

    const normalizeScore = (score: number): number => {
        if (scoreRange === 0) {
            return 1;  // 所有分数相等
        }
        return (score - minScore) / scoreRange;
    };

    const selected: T[] = [];
    const remaining = new Set(items);

    // 迭代选择项目
    while (remaining.size > 0) {
        let bestItem: T | null = null;
        let bestMMRScore = -Infinity;

        for (const candidate of remaining) {
            const normalizedRelevance = normalizeScore(candidate.score);
            const maxSim = maxSimilarityToSelected(candidate, selected, tokenCache);
            const mmrScore = computeMMRScore(normalizedRelevance, maxSim, clampedLambda);

            // 使用原始分数作为平局决胜（越高越好）
            if (
                mmrScore > bestMMRScore ||
                (mmrScore === bestMMRScore && candidate.score > (bestItem?.score ?? -Infinity))
            ) {
                bestMMRScore = mmrScore;
                bestItem = candidate;
            }
        }

        if (bestItem) {
            selected.push(bestItem);
            remaining.delete(bestItem);
        } else {
            // 不应该发生，但安全退出
            break;
        }
    }

    return selected;
}
```

### 3.2 `computeMMRScore()` - MMR得分计算

**方法签名:**
```typescript
export function computeMMRScore(
  relevance: number, 
  maxSimilarity: number, 
  lambda: number
): number
```

**核心公式:**
```typescript
export function computeMMRScore(relevance: number, maxSimilarity: number, lambda: number): number {
    return lambda * relevance - (1 - lambda) * maxSimilarity;
}
```

### 3.3 `maxSimilarityToSelected()` - 最大相似度计算

**算法实现:**
```typescript
function maxSimilarityToSelected(
    item: MMRItem,
    selectedItems: MMRItem[],
    tokenCache: Map<string, Set<string>>,
): number {
    if (selectedItems.length === 0) {
        return 0;  // 没有已选择的项目
    }

    let maxSim = 0;
    const itemTokens = tokenCache.get(item.id) ?? tokenize(item.content);

    for (const selected of selectedItems) {
        const selectedTokens = tokenCache.get(selected.id) ?? tokenize(selected.content);
        const sim = jaccardSimilarity(itemTokens, selectedTokens);
        if (sim > maxSim) {
            maxSim = sim;
        }
    }

    return maxSim;
}
```

---

## 4. 混合搜索集成

### 4.1 `applyMMRToHybridResults()` - 混合搜索结果MMR应用

**方法签名:**
```typescript
export function applyMMRToHybridResults<
  T extends { score: number; snippet: string; path: string; startLine: number },
>(results: T[], config: Partial<MMRConfig> = {}): T[]
```

**功能说明:**
- 将MMR算法应用于混合搜索结果
- 适配OpenClaw的搜索结果格式
- 保持类型安全和原始数据结构

实现：
```typescript
export function applyMMRToHybridResults<
    T extends { score: number; snippet: string; path: string; startLine: number },
>(results: T[], config: Partial<MMRConfig> = {}): T[] {
    if (results.length === 0) {
        return results;
    }

    // 创建ID到原始项目的映射以保持类型安全
    const itemById = new Map<string, T>();

    // 创建MMR项目并生成唯一ID
    const mmrItems: MMRItem[] = results.map((r, index) => {
        const id = `${r.path}:${r.startLine}:${index}`;
        itemById.set(id, r);
        return {
            id,
            score: r.score,
            content: r.snippet,
        };
    });

    const reranked = mmrRerank(mmrItems, config);

    // 使用ID映射回原始项目
    return reranked.map((item) => itemById.get(item.id)!);
}
```

---

## 5. 多语言文本处理特性

### 5.1 CJK字符特殊处理

**支持的字符范围：**
- **平假名**: `\u3040-\u309f` (Hiragana)
- **片假名**: `\u30a0-\u30ff` (Katakana) 
- **CJK统一表意符号**: `\u3400-\u4dbf`, `\u4e00-\u9fff` (中文汉字、日文汉字、韩文汉字)
- **韩文音节**: `\uac00-\ud7af` (Hangul Syllables)
- **韩文字母**: `\u1100-\u11ff` (Hangul Jamo)

### 5.2 混合语言内容处理

**智能相邻关系检测：**
```typescript
// 示例：混合语言文本处理
const text = "我喜欢hello你好";
const tokens = tokenize(text);
// 结果：["我", "喜", "欢", "hello", "你", "好", "喜欢", "你好"]
// 注意：不会创建"欢你"这样的虚假bigram
```

### 5.3 性能优化

**算法优化策略：**
1. **预tokenize缓存**: 避免重复分词计算
2. **小集合优先**: 遍历较小的token集合
3. **归一化处理**: 分数归一化确保公平比较
4. **早期退出**: 边界情况的快速处理

---

## 6. 配置和参数调优

### 6.1 默认配置

**默认MMR配置：**
```typescript
export const DEFAULT_MMR_CONFIG: MMRConfig = {
    enabled: false,  // 默认禁用（opt-in）
    lambda: 0.7,     // 默认平衡参数
};
```

### 6.2 参数调优指南

**Lambda参数影响：**
- **λ = 0**: 最大多样性，完全忽略相关性
- **λ = 0.5**: 平衡相关性和多样性
- **λ = 0.7**: 默认设置，偏向相关性但仍考虑多样性
- **λ = 1**: 最大相关性，完全忽略多样性

**实际应用场景：**
- **搜索建议**: λ = 0.6-0.8 (需要相关性但也要多样性)
- **推荐系统**: λ = 0.5-0.7 (平衡探索和开发)
- **去重过滤**: λ = 0.3-0.5 (强调查重效果)

---

## 7. 性能优化和算法复杂度

### 7.1 时间复杂度

**MMR算法复杂度:**
- **最坏情况**: O(n² × m)，其中n是项目数量，m是平均token数量
- **实际表现**: 由于token缓存，接近O(n²)
- **优化策略**: 
  - 预tokenize所有项目
  - 使用Map缓存token集合
  - 小集合优先遍历

### 7.2 空间复杂度

**内存使用:**
- **Token缓存**: O(n × m)，每个项目的token集合
- **选择集合**: O(n)，最坏情况下存储所有项目
- **ID映射**: O(n)，用于结果映射的辅助结构

### 7.3 缓存策略

**智能缓存机制：**
```typescript
// 预tokenize所有项目以提高效率
const tokenCache = new Map<string, Set<string>>();
for (const item of items) {
    tokenCache.set(item.id, tokenize(item.content));
}

// 在相似度计算中重用缓存
const itemTokens = tokenCache.get(item.id) ?? tokenize(item.content);
const selectedTokens = tokenCache.get(selected.id) ?? tokenize(selected.content);
```

---

## 8. 实际应用和集成

### 8.1 在内存搜索中的应用

**混合搜索结果重排序：**
```typescript
// 将MMR应用于内存搜索结果
const searchResults = await memoryManager.search(query, options);
const mmrResults = applyMMRToHybridResults(searchResults, {
    enabled: true,
    lambda: 0.7,
});
```

### 8.2 配置集成

**与OpenClaw配置系统集成：**
```typescript
// MMR配置可以通过OpenClaw配置系统进行设置
const mmrConfig = {
    enabled: cfg.memory?.mmr?.enabled ?? false,
    lambda: cfg.memory?.mmr?.lambda ?? 0.7,
};
```

---

## 总结

MMR算法系统展现了**学术级信息检索算法**在现代AI系统中的实际应用：

### 🧠 **算法创新**
1. **多语言支持**: 独特的CJK字符处理，支持中日韩混合文本
2. **智能分词**: 保持原始相邻关系的bigram生成
3. **学术级实现**: 基于Carbonell & Goldstein (1998)的经典算法

### 🚀 **性能优势**
1. **高效缓存**: 预tokenize和智能缓存机制
2. **优化遍历**: 小集合优先的相似度计算
3. **内存友好**: 合理的空间复杂度设计

### 🌍 **多语言特色**
1. **CJK优化**: 专门针对中日韩字符的特殊处理
2. **混合内容**: 正确处理ASCII和CJK混合文本
3. **文化敏感**: 理解不同语言的文字边界特性

### 💡 **实用价值**
1. **搜索质量**: 提升内存搜索的多样性和相关性
2. **推荐系统**: 平衡探索和开发的推荐策略
3. **去重过滤**: 有效的内容去重和相似性检测

这个算法系统为OpenClaw提供了**智能、高效、多语言**的文本处理能力，是AI原生应用的核心技术基础。