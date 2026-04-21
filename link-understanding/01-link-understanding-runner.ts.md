# src/link-understanding/ - 链接理解详细分析

## 🏗️ 系统架构概述

OpenClaw的link-understanding模块通过**CLI命令执行**方式，检测和提取链接内容，实现URL内容理解功能。

---

## 1. 核心模块结构

```
src/link-understanding/
├── runner.ts          # 链接处理运行器(150行)
├── detect.ts          # 链接检测
├── defaults.ts        # 默认值
└── types.ts           # 类型定义
```

---

## 2. 链接处理运行器 (runner.ts)

### 2.1 LinkUnderstandingResult

```typescript
export type LinkUnderstandingResult = {
  urls: string[];       // 检测到的URL列表
  outputs: string[];    // 各URL的输出内容
}
```

---

### 2.2 resolveScopeDecision

```typescript
function resolveScopeDecision(params: {
  config?: LinkToolsConfig
  ctx: MsgContext
}): "allow" | "deny"
```

**功能**：根据scope策略决定链接理解作用域

**核心逻辑**：
- 调用resolveMediaUnderstandingScope
- 检查sessionKey、channel、chatType

---

### 2.3 resolveTimeoutMsFromConfig

```typescript
function resolveTimeoutMsFromConfig(params: {
  config?: LinkToolsConfig
  entry: LinkModelConfig
}): number
```

**功能**：从配置解析超时时间

**优先级**：
1. entry.timeoutSeconds
2. config.timeoutSeconds
3. DEFAULT_LINK_TIMEOUT_SECONDS(120秒)

---

### 2.4 runCliEntry

```typescript
async function runCliEntry(params: {
  entry: LinkModelConfig
  ctx: MsgContext
  url: string
  config?: LinkToolsConfig
}): Promise<string | null>
```

**功能**：通过CLI执行链接内容提取

**核心算法**：
1. 检查entry.type为cli
2. 获取command和args
3. 模板化替换参数(LinkUrl等)
4. 调用runExec执行
5. 返回trim后的stdout

**模板变量**：
- LinkUrl: 链接URL

---

### 2.5 runLinkEntries

```typescript
async function runLinkEntries(params: {
  entries: LinkModelConfig[]
  ctx: MsgContext
  url: string
  config?: LinkToolsConfig
}): Promise<string | null>
```

**功能**：遍历所有entry尝试获取链接内容

**Fallback逻辑**：
1. 遍历entries
2. 每个entry调用runCliEntry
3. 成功返回则停止
4. 失败则记录错误继续
5. 所有失败返回null

---

### 2.6 runLinkUnderstanding

```typescript
export async function runLinkUnderstanding(params: {
  cfg: OpenClawConfig
  ctx: MsgContext
  message?: string
}): Promise<LinkUnderstandingResult>
```

**功能**：链接理解主入口

**核心算法**：
1. 检查config.enabled(显式false则禁用)
2. resolveScopeDecision检查作用域
3. 如果deny返回空结果
4. 检查model/providers至少一个配置
5. 从message中提取URLs
6. 对每个URL调用runLinkEntries
7. 收集outputs
8. 返回urls和outputs

**错误处理**：
- 作用域deny → 返回空结果
- 无配置 → 返回空结果
- URL处理失败 → 继续其他URL

---

## 3. 链接检测 (detect.ts)

### 3.1 extractLinksFromMessage

```typescript
export function extractLinksFromMessage(message: string): string[]
```

**功能**：从消息中提取URL链接

**核心算法**：
- 使用正则匹配URL模式
- 支持http/https协议
- 去重返回

---

## 4. 设计亮点

| 特性 | 实现 | 说明 |
|------|------|------|
| **CLI执行** | runExec | 通过外部CLI工具提取内容 |
| **fallback** | runLinkEntries遍历 | 多个entry失败自动切换 |
| **模板化** | applyTemplate | 支持参数模板替换 |
| **作用域控制** | resolveScopeDecision | channel/session级别的控制 |
| **超时配置** | resolveTimeoutMs | entry级别超时配置 |
| **批量处理** | 遍历URLs | 支持消息中多个链接 |
