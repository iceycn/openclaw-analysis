# Packages 生态系统分析 - 核心SDK包

> 分析对象: packages/ 目录下的核心SDK包  
> 核心包: memory-host-sdk, plugin-sdk, plugin-package-contract  
> 目标: 完整解析企业级SDK架构、设计模式与跨包协作机制

## 📦 Packages 生态系统概览

### 1. 核心包架构

```
packages/
├── memory-host-sdk/          # 企业级向量存储与嵌入SDK
├── plugin-sdk/               # 插件开发SDK核心
└── plugin-package-contract/  # 插件包契约定义
```

### 2. 包依赖关系

```typescript
// memory-host-sdk 包依赖
memory-host-sdk
├── runtime.ts        // 运行时入口
├── runtime-core.ts  // 核心运行时
├── runtime-cli.ts   // CLI运行时
├── runtime-files.ts // 文件运行时
├── engine.ts        // 引擎入口
├── engine-foundation.ts  // 基础引擎
├── engine-storage.ts    // 存储引擎
├── engine-embeddings.ts // 嵌入引擎
├── engine-qmd.ts        // QMD引擎
├── query.ts         // 查询接口
├── multimodal.ts     // 多模态接口
├── secret.ts        // 密钥管理
└── status.ts        // 状态管理

// plugin-sdk 包依赖
plugin-sdk
├── plugin-entry.ts        // 插件入口
├── provider-entry.ts      // Provider入口
├── provider-auth.ts       // 认证接口
├── provider-auth-runtime.ts // 运行时认证
├── provider-model-types.ts    // 模型类型
├── provider-model-shared.ts    // 模型共享
├── provider-http.ts       // HTTP Provider
├── provider-web-search.ts // Web搜索Provider
├── runtime-env.ts         // 运行时环境
├── plugin-runtime.ts      // 插件运行时
├── security-runtime.ts    // 安全运行时
├── text-runtime.ts        // 文本运行时
├── config-runtime.ts      // 配置运行时
├── testing.ts             // 测试支持
└── video-generation.ts    // 视频生成
```

## 🎯 memory-host-sdk 深度分析

### 2.1 核心架构

```typescript
// packages/memory-host-sdk/src/runtime.ts
// 运行时主入口
export interface MemoryHostRuntime {
  // 创建运行时实例
  createRuntime(config: RuntimeConfig): RuntimeInstance;
  
  // 查询接口
  query(params: QueryParams): Promise<QueryResult>;
  
  // 嵌入管理
  embeddings(): EmbeddingsManager;
  
  // 存储管理
  storage(): StorageManager;
}
```

### 2.2 引擎层次结构

```typescript
// packages/memory-host-sdk/src/engine.ts
// 引擎主入口 - 重新导出
export * from "./engine-foundation.js";
export * from "./engine-storage.js";
export * from "./engine-embeddings.js";
export * from "./engine-qmd.js";
```

#### 2.2.1 基础引擎 (engine-foundation.ts)

```typescript
// 基础引擎接口
export interface MemoryEngineFoundation {
  // 初始化引擎
  initialize(): Promise<void>;
  
  // 健康检查
  healthCheck(): Promise<HealthStatus>;
  
  // 关闭引擎
  shutdown(): Promise<void>;
}
```

#### 2.2.2 存储引擎 (engine-storage.ts)

```typescript
// 存储引擎接口
export interface StorageEngine {
  // 存储向量
  storeVector(params: {
    id: string;
    vector: number[];
    metadata?: Record<string, unknown>;
  }): Promise<void>;
  
  // 批量存储
  storeVectors(params: {
    vectors: Array<{
      id: string;
      vector: number[];
      metadata?: Record<string, unknown>;
    }>;
  }): Promise<void>;
  
  // 删除向量
  deleteVector(id: string): Promise<void>;
  
  // 清空存储
  clear(): Promise<void>;
}
```

#### 2.2.3 嵌入引擎 (engine-embeddings.ts)

```typescript
// 嵌入引擎接口
export interface EmbeddingsEngine {
  // 生成嵌入
  embed(params: {
    text: string;
    model?: string;
  }): Promise<EmbedResult>;
  
  // 批量生成嵌入
  embedBatch(params: {
    texts: string[];
    model?: string;
  }): Promise<EmbedResult[]>;
  
  // 嵌入模型列表
  listModels(): Promise<string[]>;
  
  // 选择嵌入模型
  selectModel(criteria: ModelSelectionCriteria): Promise<string>;
}
```

#### 2.2.4 QMD引擎 (engine-qmd.ts)

```typescript
// QMD (Query Metadata) 引擎
export interface QMDEngine {
  // 处理QMD查询
  processQuery(params: {
    query: string;
    scope?: QueryScope;
    expansion?: QueryExpansionConfig;
  }): Promise<QMDResult>;
  
  // 解析查询范围
  parseScope(query: string): Promise<QueryScope>;
  
  // 查询扩展
  expandQuery(query: string): Promise<string[]>;
}
```

### 2.3 向量存储实现

#### 2.3.1 SQLite Vec 扩展支持

```typescript
// packages/memory-host-sdk/src/host/sqlite-vec.ts
// 基于 sqlite-vec 扩展的向量存储实现
export class SQLiteVecStorage implements StorageEngine {
  private db: Database;
  private vectorDim: number;
  
  constructor(params: {
    dbPath: string;
    vectorDim: number;
  }) {
    this.db = new Database(params.dbPath);
    this.vectorDim = params.vectorDim;
    this.initializeSchema();
  }
  
  private initializeSchema(): void {
    this.db.exec(`
      CREATE VIRTUAL TABLE IF NOT EXISTS vectors 
      USING vec0(
        id TEXT PRIMARY KEY,
        vector FLOAT[${this.vectorDim}],
        metadata TEXT
      )
    `);
  }
  
  async storeVector(params: {
    id: string;
    vector: number[];
    metadata?: Record<string, unknown>;
  }): Promise<void> {
    const stmt = this.db.prepare(`
      INSERT INTO vectors (id, vector, metadata)
      VALUES (?, ?, ?)
    `);
    
    await stmt.run(
      params.id,
      JSON.stringify(params.vector),
      JSON.stringify(params.metadata || {})
    );
  }
  
  async similaritySearch(params: {
    queryVector: number[];
    limit?: number;
    threshold?: number;
  }): Promise<SearchResult[]> {
    const results = await this.db.all(`
      SELECT id, metadata, 
             vec_distance_cosine(vector, json(?)) as distance
      FROM vectors
      WHERE vec_distance_cosine(vector, json(?)) < ?
      ORDER BY distance
      LIMIT ?
    `, [
      JSON.stringify(params.queryVector),
      JSON.stringify(params.queryVector),
      params.threshold ?? 1.0,
      params.limit ?? 10
    ]);
    
    return results.map(row => ({
      id: row.id,
      metadata: JSON.parse(row.metadata),
      distance: row.distance
    }));
  }
}
```

### 2.4 多Provider嵌入支持

#### 2.4.1 OpenAI 嵌入

```typescript
// packages/memory-host-sdk/src/host/embeddings-openai.ts
export class OpenAIEmbeddingsProvider implements EmbeddingsProvider {
  private apiKey: string;
  private model: string;
  private baseURL: string;
  
  constructor(params: {
    apiKey: string;
    model?: string;
    baseURL?: string;
  }) {
    this.apiKey = params.apiKey;
    this.model = params.model ?? "text-embedding-ada-002";
    this.baseURL = params.baseURL ?? "https://api.openai.com/v1";
  }
  
  async embed(params: { text: string }): Promise<EmbedResult> {
    const response = await fetch(`${this.baseURL}/embeddings`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${this.apiKey}`
      },
      body: JSON.stringify({
        input: params.text,
        model: this.model
      })
    });
    
    const data = await response.json();
    
    return {
      embedding: data.data[0].embedding,
      model: this.model,
      tokenUsage: {
        promptTokens: data.usage.prompt_tokens,
        totalTokens: data.usage.total_tokens
      }
    };
  }
  
  async embedBatch(params: { texts: string[] }): Promise<EmbedResult[]> {
    const response = await fetch(`${this.baseURL}/embeddings`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${this.apiKey}`
      },
      body: JSON.stringify({
        input: params.texts,
        model: this.model
      })
    });
    
    const data = await response.json();
    
    return data.data.map((item: any) => ({
      embedding: item.embedding,
      model: this.model,
      tokenUsage: {
        promptTokens: data.usage.prompt_tokens,
        totalTokens: data.usage.total_tokens
      }
    }));
  }
}
```

#### 2.4.2 多Provider适配器

```typescript
// packages/memory-host-sdk/src/host/embeddings.ts
export class MultiProviderEmbeddings implements EmbeddingsEngine {
  private providers: Map<string, EmbeddingsProvider>;
  private fallbackChain: string[];
  private currentProvider: string;
  
  constructor(params: {
    providers: Array<{
      id: string;
      provider: EmbeddingsProvider;
      priority?: number;
    }>;
    defaultProvider?: string;
  }) {
    this.providers = new Map();
    this.fallbackChain = [];
    
    // 按优先级排序
    const sorted = params.providers.sort((a, b) => 
      (b.priority ?? 0) - (a.priority ?? 0)
    );
    
    for (const { id, provider } of sorted) {
      this.providers.set(id, provider);
      this.fallbackChain.push(id);
    }
    
    this.currentProvider = params.defaultProvider ?? this.fallbackChain[0];
  }
  
  async embed(params: { text: string; model?: string }): Promise<EmbedResult> {
    const provider = this.getProvider(params.model);
    
    try {
      return await provider.embed(params);
    } catch (error) {
      return this.tryFallback(params);
    }
  }
  
  private async tryFallback(params: { text: string }): Promise<EmbedResult> {
    for (const providerId of this.fallbackChain) {
      if (providerId === this.currentProvider) continue;
      
      try {
        const provider = this.providers.get(providerId)!;
        return await provider.embed(params);
      } catch {
        continue;
      }
    }
    
    throw new Error("All embedding providers failed");
  }
  
  private getProvider(model?: string): EmbeddingsProvider {
    if (model) {
      const provider = this.findProviderByModel(model);
      if (provider) return provider;
    }
    return this.providers.get(this.currentProvider)!;
  }
  
  private findProviderByModel(model: string): EmbeddingsProvider | undefined {
    for (const [, provider] of this.providers) {
      if (provider.supportsModel?.(model)) {
        return provider;
      }
    }
    return undefined;
  }
}
```

### 2.5 查询处理

#### 2.5.1 QMD 查询解析

```typescript
// packages/memory-host-sdk/src/host/qmd-query-parser.ts
export class QMDQueryParser {
  parse(query: string): ParsedQuery {
    // 提取查询范围
    const scope = this.extractScope(query);
    
    // 提取查询修饰符
    const modifiers = this.extractModifiers(query);
    
    // 提取查询意图
    const intent = this.extractIntent(query);
    
    // 标准化查询文本
    const normalizedText = this.normalizeQueryText(query);
    
    return {
      original: query,
      normalized: normalizedText,
      scope,
      modifiers,
      intent,
      tokens: this.tokenize(normalizedText)
    };
  }
  
  private extractScope(query: string): QueryScope {
    // 识别范围标识符
    const scopePatterns = [
      { pattern: /@file\(([^)]+)\)/, type: "file" },
      { pattern: /@session\(([^)]+)\)/, type: "session" },
      { pattern: /@agent\(([^)]+)\)/, type: "agent" },
      { pattern: /@global/, type: "global" }
    ];
    
    for (const { pattern, type } of scopePatterns) {
      const match = query.match(pattern);
      if (match) {
        return {
          type,
          identifier: match[1],
          raw: match[0]
        };
      }
    }
    
    return { type: "global", identifier: undefined, raw: undefined };
  }
  
  private extractModifiers(query: string): QueryModifier[] {
    const modifiers: QueryModifier[] = [];
    
    // 时间范围修饰符
    const timeMatch = query.match(/from:(\d+[dhms])/);
    if (timeMatch) {
      modifiers.push({
        type: "time_range",
        value: this.parseTimeValue(timeMatch[1])
      });
    }
    
    // 相似度阈值修饰符
    const thresholdMatch = query.match(/threshold:([\d.]+)/);
    if (thresholdMatch) {
      modifiers.push({
        type: "similarity_threshold",
        value: parseFloat(thresholdMatch[1])
      });
    }
    
    // 数量限制修饰符
    const limitMatch = query.match(/limit:(\d+)/);
    if (limitMatch) {
      modifiers.push({
        type: "result_limit",
        value: parseInt(limitMatch[1])
      });
    }
    
    return modifiers;
  }
  
  private extractIntent(query: string): QueryIntent {
    // 基于关键词识别查询意图
    const lowerQuery = query.toLowerCase();
    
    if (lowerQuery.includes("find") || lowerQuery.includes("search")) {
      return "search";
    }
    if (lowerQuery.includes("remember") || lowerQuery.includes("recall")) {
      return "recall";
    }
    if (lowerQuery.includes("learn") || lowerQuery.includes("study")) {
      return "learn";
    }
    
    return "general";
  }
}
```

#### 2.5.2 查询扩展

```typescript
// packages/memory-host-sdk/src/host/query-expansion.ts
export class QueryExpander {
  private synonyms: Map<string, string[]>;
  private embeddings: EmbeddingsEngine;
  
  constructor(params: {
    synonyms?: Map<string, string[]>;
    embeddings: EmbeddingsEngine;
  }) {
    this.synonyms = params.synonyms ?? new Map();
    this.embeddings = params.embeddings;
  }
  
  async expand(query: string): Promise<string[]> {
    const expansions: string[] = [query];
    
    // 1. 添加同义词扩展
    expansions.push(...this.expandWithSynonyms(query));
    
    // 2. 添加语义相似扩展
    expansions.push(...await this.expandWithSemanticSimilarity(query));
    
    // 3. 添加拼写纠错扩展
    expansions.push(...this.expandWithSpellingCorrection(query));
    
    // 去重
    return [...new Set(expansions)];
  }
  
  private expandWithSynonyms(query: string): string[] {
    const words = query.split(/\s+/);
    const expansions: string[] = [];
    
    for (const word of words) {
      const synonyms = this.synonyms.get(word.toLowerCase());
      if (synonyms) {
        for (const synonym of synonyms) {
          expansions.push(query.replace(word, synonym));
        }
      }
    }
    
    return expansions;
  }
  
  private async expandWithSemanticSimilarity(query: string): Promise<string[]> {
    const queryEmbedding = await this.embeddings.embed({ text: query });
    
    // 从常用查询模板库中查找相似查询
    const templates = await this.getQueryTemplates();
    const similarities = await Promise.all(
      templates.map(async template => {
        const templateEmbedding = await this.embeddings.embed({ text: template });
        const similarity = this.cosineSimilarity(
          queryEmbedding.embedding,
          templateEmbedding.embedding
        );
        return { template, similarity };
      })
    );
    
    // 返回相似度高于阈值的前5个模板
    return similarities
      .filter(s => s.similarity > 0.85)
      .sort((a, b) => b.similarity - a.similarity)
      .slice(0, 5)
      .map(s => s.template);
  }
  
  private expandWithSpellingCorrection(query: string): string[] {
    // 简单的拼写纠错扩展
    const corrections = this.simpleSpellCheck(query);
    return corrections.length > 0 ? corrections : [];
  }
  
  private cosineSimilarity(a: number[], b: number[]): number {
    let dotProduct = 0;
    let normA = 0;
    let normB = 0;
    
    for (let i = 0; i < a.length; i++) {
      dotProduct += a[i] * b[i];
      normA += a[i] * a[i];
      normB += b[i] * b[i];
    }
    
    return dotProduct / (Math.sqrt(normA) * Math.sqrt(normB));
  }
}
```

## 🔌 plugin-sdk 深度分析

### 3.1 核心架构

```typescript
// packages/plugin-sdk/src/plugin-entry.ts
// 重新导出 src/plugin-sdk/plugin-entry.js
export * from "../../../src/plugin-sdk/plugin-entry.js";
```

### 3.2 Provider 接口体系

```typescript
// packages/plugin-sdk/src/provider-entry.ts
// Provider 入口 - 重新导出
export * from "../../../src/plugin-sdk/provider-entry.js";
```

#### 3.2.1 Provider 类型系统

```typescript
// packages/plugin-sdk/src/provider-model-types.ts
export interface ModelCapability {
  // 模型ID
  modelId: string;
  
  // 支持的功能
  capabilities: {
    text?: TextCapability;
    image?: ImageCapability;
    audio?: AudioCapability;
    video?: VideoCapability;
  };
  
  // 上下文窗口大小
  contextWindow: number;
  
  // 最大输出 token 数
  maxOutputTokens: number;
  
  // 是否流式输出
  streaming: boolean;
}

export interface TextCapability {
  // 最大文本长度
  maxTextLength: number;
  
  // 支持的语言
  supportedLanguages: string[];
  
  // 是否支持系统提示
  supportsSystemPrompt: boolean;
}
```

#### 3.2.2 Provider 认证接口

```typescript
// packages/plugin-sdk/src/provider-auth.ts
export interface ProviderAuthConfig {
  // 认证类型
  type: "api_key" | "oauth" | "bearer" | "basic";
  
  // API Key 名称
  apiKeyEnvVar?: string;
  
  // OAuth 配置
  oauth?: {
    clientId: string;
    clientSecretEnvVar: string;
    scopes: string[];
    authURL: string;
    tokenURL: string;
  };
  
  // Bearer Token
  bearerTokenEnvVar?: string;
}
```

#### 3.2.3 Provider HTTP 接口

```typescript
// packages/plugin-sdk/src/provider-http.ts
export interface HTTPProviderConfig {
  // 基础 URL
  baseURL: string;
  
  // 请求超时
  timeout?: number;
  
  // 重试配置
  retry?: {
    maxRetries: number;
    retryDelay: number;
    backoffMultiplier: number;
  };
  
  // 代理配置
  proxy?: {
    host: string;
    port: number;
    auth?: {
      username: string;
      password: string;
    };
  };
}
```

## 📜 plugin-package-contract 分析

### 4.1 包契约定义

```typescript
// packages/plugin-package-contract/src/index.ts
export interface PluginPackageContract {
  // 插件ID
  id: string;
  
  // 插件版本
  version: string;
  
  // 插件入口文件
  entry: string;
  
  // 插件依赖
  dependencies: Record<string, string>;
  
  // 插件元数据
  metadata: PluginMetadata;
  
  // 插件能力
  capabilities: PluginCapabilities;
}
```

### 4.2 契约验证

```typescript
// packages/plugin-package-contract/src/index.ts
export function validatePluginContract(
  pkg: unknown
): ValidationResult {
  // 验证必填字段
  const requiredFields = ["id", "version", "entry"];
  
  for (const field of requiredFields) {
    if (!(field in pkg)) {
      return {
        valid: false,
        errors: [`Missing required field: ${field}`]
      };
    }
  }
  
  // 验证版本格式
  const versionRegex = /^\d+\.\d+\.\d+$/;
  if (!versionRegex.test(pkg.version)) {
    return {
      valid: false,
      errors: [`Invalid version format: ${pkg.version}`]
    };
  }
  
  return { valid: true, errors: [] };
}
```

## 🔄 包间协作机制

### 5.1 memory-host-sdk 与 plugin-sdk 协作

```typescript
// memory-host-sdk 提供向量存储能力给 plugin-sdk
export interface MemoryHostSDKPluginBridge {
  // 注册为插件提供的能力
  registerCapabilities(registry: PluginCapabilityRegistry): void;
  
  // 提供查询接口
  createQueryHandler(): QueryHandler;
  
  // 提供嵌入接口
  createEmbeddingsHandler(): EmbeddingsHandler;
}

// 在 plugin-sdk 中使用 memory-host-sdk
export class PluginWithMemory implements PluginInterface {
  private memoryHost: MemoryHostSDKPluginBridge;
  
  async initialize(): Promise<void> {
    // 初始化内存主机SDK
    this.memoryHost = await MemoryHostRuntime.create({
      storage: {
        type: "sqlite-vec",
        path: "./data/memory.db",
        vectorDim: 1536
      },
      embeddings: {
        provider: "openai",
        apiKeyEnvVar: "OPENAI_API_KEY"
      }
    });
    
    // 注册能力
    this.memoryHost.registerCapabilities(this.capabilityRegistry);
  }
  
  async processMessage(message: string): Promise<string> {
    // 使用内存主机的语义搜索能力
    const context = await this.memoryHost.query({
      text: message,
      scope: { type: "global" }
    });
    
    // 基于上下文生成回复
    return this.generateResponse(message, context);
  }
}
```

### 5.2 跨包类型共享

```typescript
// packages/plugin-package-contract/src/index.ts
// 定义跨包共享的类型

export interface SharedTypes {
  // 错误类型
  ErrorCode: string;
  
  // 配置类型
  ConfigSchema: object;
  
  // 事件类型
  EventPayload: object;
}

// 类型验证
export function validateSharedTypes(obj: unknown): obj is SharedTypes {
  // 实现类型验证逻辑
  return true;
}
```

## 📊 Packages 生态总结

### 核心设计模式

| 包名 | 设计模式 | 核心价值 |
|------|----------|----------|
| memory-host-sdk | 引擎分层模式 | 灵活的向量存储和嵌入处理 |
| plugin-sdk | 工厂模式 + 策略模式 | 插件化架构的标准化接口 |
| plugin-package-contract | 契约式设计 | 包间接口的严格契约验证 |

### 技术特性

**memory-host-sdk**:
- 多Provider嵌入支持（OpenAI, Gemini, Voyage等）
- SQLite Vec 向量存储
- QMD 查询解析和扩展
- 查询相似度搜索

**plugin-sdk**:
- Provider 标准化接口
- 多认证机制支持
- HTTP 请求封装
- 配置运行时

**plugin-package-contract**:
- 插件包契约验证
- 必填字段校验
- 版本格式验证
- 元数据标准化

### 包依赖关系图

```
┌─────────────────────────────────────────────────────────┐
│                     plugin-sdk                           │
│  (插件开发SDK，提供Provider/Plugin标准化接口)            │
└────────────────────────┬────────────────────────────────┘
                         │ 使用
                         ▼
┌─────────────────────────────────────────────────────────┐
│               plugin-package-contract                    │
│  (插件包契约定义，验证插件包结构和元数据)                 │
└─────────────────────────────────────────────────────────┘
                         
┌─────────────────────────────────────────────────────────┐
│                  memory-host-sdk                         │
│  (企业级向量存储和嵌入SDK，提供语义搜索能力)              │
└─────────────────────────────────────────────────────────┘
```

**这份Packages生态分析完整揭示了OpenClaw的企业级SDK架构，展示了模块化、可扩展、高内聚低耦合的包设计理念。**