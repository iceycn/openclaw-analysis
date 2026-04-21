# src/memory-host-sdk/ - 向量存储和嵌入SDK详细分析

## 🏗️ 系统架构概述

OpenClaw的memory-host-sdk是**企业级向量存储和嵌入系统**，支持多种嵌入Provider、自动选择、多模态处理和SQLite向量存储。

---

## 1. 核心模块结构

```
src/memory-host-sdk/
├── host/
│   ├── embeddings.ts        # 嵌入Provider工厂(核心入口)
│   ├── batch-runner.ts      # 批量执行器
│   ├── embeddings.types.ts  # 类型定义
│   ├── batch-utils.ts      # 批量工具
│   ├── internal.ts          # 核心存储/分块工具
│   ├── memory-schema.ts     # 数据库Schema
│   ├── sqlite.ts           # SQLite加载
│   ├── sqlite-vec.ts       # 向量存储扩展
│   └── read-file.ts        # 文件读取
├── engine-storage.ts       # 存储引擎barrel导出
├── index.ts                # 主入口
└── types.ts                # 类型定义
```

---

## 2. 嵌入Provider工厂 (host/embeddings.ts)

### 2.1 核心方法

| 方法 | 签名 | 功能 |
|------|------|------|
| canAutoSelectLocal | (options) => boolean | 判断auto模式是否选择本地Provider |
| isMissingApiKeyError | (err) => boolean | 判断是否缺少API Key |
| createLocalEmbeddingProvider | (options) => Promise | 创建本地Provider(node-llama-cpp) |
| createEmbeddingProvider | (options) => Promise<EmbeddingProviderResult> | 主工厂方法(自动选择+回退) |
| isNodeLlamaCppMissing | (err) => boolean | 检测node-llama-cpp缺失 |
| formatLocalSetupError | (err) => string | 生成用户友好的本地错误信息 |

### 2.2 EmbeddingProviderResult类型

```typescript
type EmbeddingProviderResult = {
  provider: EmbeddingProvider | null  // 可能为null(降级到FTS模式)
  requestedProvider: EmbeddingProviderRequest
  fallbackFrom?: EmbeddingProviderId  // 记录原始Provider
  fallbackReason?: string
  providerUnavailableReason?: string
  // Provider实例
  openAi?: OpenAiEmbeddingClient
  gemini?: GeminiEmbeddingClient
  voyage?: VoyageEmbeddingClient
  mistral?: MistralEmbeddingClient
  ollama?: OllamaEmbeddingClient
  bedrock?: BedrockEmbeddingClient
  lmstudio?: LmstudioEmbeddingClient
}
```

### 2.3 createEmbeddingProvider 三层决策树

```
手动指定Provider (requestedProvider !== "auto")
  └── 尝试创建指定Provider
      └── 失败时尝试fallback Provider
          └── 都失败? 降级到FTS(null provider)

自动选择Provider (requestedProvider === "auto")
  ├── 尝试本地(如果canAutoSelectLocal返回true)
  ├── 遍历远程Provider列表(openai/gemini/voyage/mistral)
  ├── 有AWS凭证? 尝试Bedrock
  └── 都因缺少Key失败? 降级到FTS
```

### 2.4 canAutoSelectLocal核心逻辑

```typescript
// 1. 检查local?.modelPath是否存在且非空
// 2. HF/远程URL不自动选择(需要联网下载)
// 3. resolveUserPath()解析后statSync验证文件存在
// 4. 本地模型文件实际存在才返回true
```

### 2.5 createLocalEmbeddingProvider 核心逻辑

```typescript
// 延迟加载node-llama-cpp(避免不需要时增加启动开销)
// 双重检查锁定模式实现惰性初始化
// 初始化流程: 获取Llama实例 → 加载模型 → 创建EmbeddingContext
// 初始化失败时重置initPromise=null允许重试
```

---

## 3. 批量执行器 (host/batch-runner.ts)

### 3.1 EmbeddingBatchExecutionParams

```typescript
type EmbeddingBatchExecutionParams = {
  wait: boolean                    // 是否等待批次完成
  pollIntervalMs: number           // 轮询间隔
  timeoutMs: number                // 超时时间
  concurrency: number              // 并发限制
  debug?: (message, data) => void // 调试回调
}
```

### 3.2 runEmbeddingBatchGroups 核心算法

```typescript
// 1. 空请求检查 → 直接返回空Map
// 2. splitBatchRequests()将请求拆分为每组maxRequests的批次
// 3. 任务映射 → 包装为异步任务函数
// 4. runWithConcurrency()控制最大并发数
// 5. 共享byCustomId Map收集分组内结果索引
```

---

## 4. 存储引擎 (engine-storage.ts)

### 4.1 barrel导出结构

```typescript
// 所有存储引擎实现在host/internal.ts中
// 通过barrel文件对外暴露
export {
  buildFileEntry, chunkMarkdown, cosineSimilarity  // host/internal.js
  readMemoryFile                                      // host/read-file.js
  resolveMemoryBackendConfig                          // host/backend-config.js
  ensureMemoryIndexSchema                             // host/memory-schema.js
  loadSqliteVecExtension                              // host/sqlite-vec.js
  requireNodeSqlite                                    // host/sqlite.js
}
```

---

## 5. SQLite向量存储扩展 (host/sqlite-vec.ts)

### 5.1 loadSqliteVecExtension

```typescript
// 1. 动态导入sqlite-vec包(延迟加载)
// 2. 路径解析:
//    - 指定extensionPath → 使用指定路径
//    - 否则 → sqliteVec.getLoadablePath()
// 3. 启用并加载扩展:
//    - enableLoadExtension(true)
//    - loadExtension(extensionPath) 或 sqliteVec.load(db)
// 4. Result模式返回{ok, extensionPath?, error?}
```

**设计亮点**: 使用Result模式而非抛出异常，让调用方决定如何处理加载失败。

---

## 6. 核心工具 (host/internal.ts)

### 6.1 chunkMarkdown - 分块算法

```typescript
// 两阶段分块:
// 1. 文本→行拆分(按\n)
// 2. 行→段落切片:
//    - 第一遍按maxChars粗切
//    - 第二遍CJK字符超预算时按tokens重切
//    - UTF-16代理对保护(避免在扩展B代理对中间切断)
// 3. 累积与flush:
//    - 累积行直到达到maxChars
//    - 触发flush()输出chunk
//    - carryOverlap()保留重叠内容

// 重叠机制:
// - 从当前块末尾向前计算overlapChars
// - 保留足够的行满足重叠要求
// - 保留的行作为下一个chunk的起始
```

### 6.2 cosineSimilarity - 向量相似度

```typescript
// O(n)计算:
// dot = Σ(a[i] * b[i])
// normA = Σ(a[i]^2), normB = Σ(b[i]^2)
// return dot / (sqrt(normA) * sqrt(normB))
// 空向量/零向量返回0，向量长度不同时取Math.min截断
```

### 6.3 listMemoryFiles - 三层扫描

```typescript
// 1. 根目录下的MEMORY.md和memory.md
// 2. memory/子目录(递归)
// 3. extraPaths配置的额外路径(递归)
// 4. 去重(符号链接和真实路径去重)
// 所有文件操作用空catch{}吞掉，确保一个文件错误不影响整体
```

### 6.4 buildFileEntry - 两种文件类型

```typescript
// 多模态文件:
// - 读取file buffer → MIME检测 → 生成多模态标签文本 → SHA-256数据哈希

// Markdown文件:
// - 直接读取文本 → SHA-256内容哈希
```

### 6.5 runWithConcurrency - 并发控制

```typescript
// 委托runTasksWithConcurrency({tasks, limit, errorMode: "stop"})
// stop模式: 任何一个任务失败就抛出第一个错误
```

---

## 7. 数据库Schema (host/memory-schema.ts)

### 7.1 ensureMemoryIndexSchema

```typescript
// 创建的数据库表:
// 1. meta - 键值存储(key TEXT PRIMARY KEY, value TEXT)
// 2. files - 记忆文件索引(path, source, hash, mtime, size)
// 3. chunks - 文本分块(id, path, source, start_line, end_line, hash, model, text, embedding, updated_at)
// 4. embeddingCacheTable(可选) - 嵌入缓存(复合主键: provider, model, provider_key, hash)
// 5. FTS5虚拟表(可选) - 全文搜索

// FTS5配置:
// - 分词器: unicode61(默认) 或 trigram
// - UNINDEXED: id, path, source, model, start_line, end_line
// - INDEXED: text
```

### 7.2 ensureColumn - 增量迁移

```typescript
// PRAGMA table_info()检查列是否存在
// 不存在时通过ALTER TABLE ADD COLUMN增量添加
```

---

## 8. 架构分层总结

```
createEmbeddingProvider()          ← 工厂入口
    ├── createLocalEmbeddingProvider()  ← node-llama-cpp本地模型
    ├── createOpenAiEmbeddingProvider() ← OpenAI API
    ├── createGeminiEmbeddingProvider() ← Google Gemini
    ├── createVoyageEmbeddingProvider() ← Voyage AI
    ├── createMistralEmbeddingProvider() ← Mistral AI
    ├── createBedrockEmbeddingProvider() ← AWS Bedrock
    ├── createLmstudioEmbeddingProvider() ← LM Studio
    └── createOllamaEmbeddingProvider()  ← Ollama

runEmbeddingBatchGroups()           ← 批处理调度
    ├── splitBatchRequests()        ← 请求分组
    └── runWithConcurrency()       ← 并发控制

ensureMemoryIndexSchema()           ← 数据库Schema
    ├── meta/files/chunks表
    ├── embedding cache表(可选)
    └── FTS5虚拟表(可选)

loadSqliteVecExtension()            ← 向量扩展加载

存储/分块工具:
    chunkMarkdown()  ← 基于token预算+重叠的Markdown分块
    cosineSimilarity() ← 向量相似度计算
    buildFileEntry() ← 文件元数据构建
    listMemoryFiles() ← 记忆文件扫描
```

---

## 9. 设计亮点

| 特性 | 实现 |
|------|------|
| **自动选择** | 三层决策树(本地→远程→云) |
| **延迟加载** | node-llama-cpp按需导入 |
| **双重检查锁定** | createLocalEmbeddingProvider惰性初始化 |
| **降级策略** | 所有Provider失败 → FTS模式(null provider) |
| **Result模式** | loadSqliteVecExtension返回{ok, ...}而非抛异常 |
| **防抖分块** | 75ms稳定写入后再触发 |
| **UTF-16保护** | CJK Extension B代理对中间不断裂 |
| **增量迁移** | ALTER TABLE ADD COLUMN保留数据 |