# src/sessions/ - 会话管理系统详细分析

## 🏗️ 系统架构概述

OpenClaw的会话管理系统通过**发布/订阅模式**管理会话生命周期，提供会话ID解析、类型派生、发送策略等功能。

---

## 1. 核心模块结构

```
src/sessions/
├── session-lifecycle-events.ts   # 会话生命周期事件
├── session-id.ts                # Session ID验证
├── session-chat-type.ts         # 会话类型派生
├── session-chat-type-shared.ts  # 会话类型共享逻辑
├── send-policy.ts                # 发送策略决策
├── transcript-events.ts          # 会话记录事件
├── session-key-utils.ts          # 会话键解析工具
├── session-label.ts              # 会话标签解析
├── input-provenance.ts           # 输入来源追踪
├── session-id-resolution.ts      # Session ID匹配解析
├── model-overrides.ts            # 模型覆盖应用
└── level-overrides.ts            # 日志级别覆盖
```

---

## 2. 会话生命周期事件 (session-lifecycle-events.ts)

### 2.1 核心类型

```typescript
type SessionLifecycleEvent = {
  sessionKey: string           // 会话键（唯一标识）
  reason: string              // 触发原因
  parentSessionKey?: string   // 父会话键
  label?: string              // 会话标签
  displayName?: string        // 显示名称
}
```

### 2.2 方法

| 方法 | 签名 | 功能 |
|------|------|------|
| onSessionLifecycleEvent | (listener) => () => void | 注册监听器，返回取消订阅函数 |
| emitSessionLifecycleEvent | (event) => void | 广播事件，Best-effort模式 |

**设计模式**：Set存储监听器，O(1)插入/删除

---

## 3. Session ID验证 (session-id.ts)

### 3.1 looksLikeSessionId

```typescript
function looksLikeSessionId(value: string): boolean
// 正则: /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i
// 格式: UUID v4格式
```

---

## 4. 会话类型派生 (session-chat-type.ts)

### 4.1 核心类型

```typescript
type SessionKeyChatType = "direct" | "group" | "channel" | "unknown"
```

### 4.2 核心方法

```typescript
// 优先级：显式标记 → 内置Legacy模式 → 插件扩展
deriveSessionChatTypeFromScopedKey(scopedSessionKey, deriveLegacySessionChatTypes)
deriveBuiltInLegacySessionChatType(scopedSessionKey)
deriveSessionChatType(sessionKey)
deriveSessionChatTypeFromKey(sessionKey, deriveLegacySessionChatTypes)
```

**格式示例**：
| 格式 | 类型 |
|------|------|
| group:<id> | group |
| <number>@g.us | group |
| whatsapp:...@g.us | group |
| discord:...:guild-<id>:channel-<id> | channel |

---

## 5. 发送策略 (send-policy.ts)

### 5.1 核心类型

```typescript
type SessionSendPolicyDecision = "allow" | "deny"
```

### 5.2 resolveSendPolicy 优先级

```
1. 入口覆盖 (entry.sendPolicy)
2. 规则匹配 (遍历rules，首条deny生效)
3. 默认值 (policy.default 或 "allow")
```

**匹配维度**：
- channel: 渠道精确匹配
- chatType: 类型匹配
- keyPrefix: 小写前缀匹配
- rawKeyPrefix: 原始key前缀匹配

---

## 6. 会话记录事件 (transcript-events.ts)

### 6.1 核心类型

```typescript
type SessionTranscriptUpdate = {
  sessionFile: string
  sessionKey?: string
  message?: unknown
  messageId?: string
}
```

### 6.2 方法

| 方法 | 签名 | 功能 |
|------|------|------|
| onSessionTranscriptUpdate | (listener) => () => void | 注册监听器 |
| emitSessionTranscriptUpdate | (update) => void | 广播更新 |

---

## 7. 会话键解析工具 (session-key-utils.ts)

### 7.1 核心类型

```typescript
type ParsedAgentSessionKey = { agentId: string; rest: string }
type ParsedThreadSessionSuffix = { baseSessionKey?: string; threadId?: string }
type RawSessionConversationRef = { channel: string; kind: "group" | "channel"; rawId: string; prefix: string }
```

### 7.2 核心方法

| 方法 | 功能 |
|------|------|
| parseAgentSessionKey | 解析agent:<id>:<rest>格式 |
| isCronRunSessionKey | 检查是否是cron run会话 |
| isSubagentSessionKey | 检查是否是subagent会话 |
| getSubagentDepth | 计算嵌套深度 |
| parseThreadSessionSuffix | 解析:thread:后缀 |
| parseRawSessionConversationRef | 解析原始会话引用 |
| resolveThreadParentSessionKey | 获取线程父会话键 |

---

## 8. 会话标签 (session-label.ts)

### 8.1 parseSessionLabel

```typescript
// 约束：
// 1. 必须是字符串
// 2. 非空
// 3. ≤ 512字符
// 返回：{ ok: true, label } | { ok: false, error }
```

---

## 9. 输入来源追踪 (input-provenance.ts)

### 9.1 核心类型

```typescript
type InputProvenance = {
  kind: "external_user" | "inter_session" | "internal_system"
  originSessionId?: string
  sourceSessionKey?: string
  sourceChannel?: string
  sourceTool?: string
}
```

### 9.2 方法

| 方法 | 功能 |
|------|------|
| normalizeInputProvenance | 归一化输入来源 |
| applyInputProvenanceToUserMessage | 应用来源到用户消息 |
| isInterSessionInputProvenance | 检查是否是会话间来源 |
| hasInterSessionUserProvenance | 检查消息是否有会话间用户来源 |

---

## 10. Session ID匹配解析 (session-id-resolution.ts)

### 10.1 核心类型

```typescript
type SessionIdMatchSelection =
  | { kind: "none" }
  | { kind: "ambiguous"; sessionKeys: string[] }
  | { kind: "selected"; sessionKey: string }
```

### 10.2 解析优先级

```
1. none: 无匹配
2. selected: 单个canonical匹配
3. selected: 单个structural匹配（严格最新）
4. ambiguous: 多个structural匹配
5. selected: 单个canonical匹配（严格最新）
6. ambiguous: 其他情况
```

**去重策略**：
1. 最新updatedAt
2. 规范Key优先
3. 字母序

---

## 11. 模型覆盖 (model-overrides.ts)

### 11.1 applyModelOverrideToSessionEntry

```typescript
// 覆盖阶段：
// 1. Provider/Model Override
// 2. 运行时字段清理
// 3. Auth Profile Override
// 4. 回退通知清理
// 5. 时间戳更新
```

---

## 12. 日志级别覆盖 (level-overrides.ts)

### 12.1 方法

| 方法 | 功能 |
|------|------|
| parseVerboseOverride | 解析verbose级别 |
| applyVerboseOverride | 应用verbose覆盖 |
| parseTraceOverride | 解析trace级别 |
| applyTraceOverride | 应用trace覆盖 |

---

## 13. 架构设计模式

| 模式 | 应用场景 |
|------|----------|
| 发布/订阅 | session-lifecycle-events, transcript-events |
| Result Type | session-label, level-overrides |
| 策略模式 | send-policy规则匹配 |
| 递增解析 | session-id-resolution多阶段筛选 |
| 类型派生日历 | session-chat-type插件扩展点 |
| 空值安全 | 所有方法使用normalize*函数 |

---

## 14. 总结

| 能力 | 说明 |
|------|------|
| **生命周期管理** | 发布/订阅模式 |
| **会话类型派生** | 多层级类型派生 |
| **发送策略** | 规则匹配+优先级 |
| **会话键解析** | Agent/Thread/Subagent支持 |
| **输入来源追踪** | 跨会话来源记录 |
| **匹配解析** | 去重+优先级选择 |
| **配置覆盖** | Model/Level覆盖 |