# src/logging/ - 日志系统详细分析

## 🏗️ 系统架构概述

OpenClaw的日志系统是**企业级日志基础设施**，提供TsLog封装、文件滚动、敏感信息脱敏、诊断监控等功能。

---

## 1. 核心模块结构

```
src/logging/
├── logger.ts           # 日志记录核心(TsLog封装)
├── config.ts           # 日志配置管理
├── levels.ts           # 日志级别定义
├── redact.ts           # 敏感信息脱敏
├── diagnostic.ts       # 诊断日志
├── diagnostic-runtime.ts  # 运行时诊断
├── diagnostic-session-state.ts  # Session状态诊断
├── subsystem.ts        # 子系统日志
├── redact-bounded.ts   # 边界安全正则替换
├── redact-identifier.ts # 标识符脱敏
└── console.ts          # Console输出管理
```

---

## 2. 日志记录核心 (logger.ts)

### 2.1 核心方法

| 方法 | 签名 | 功能 |
|------|------|------|
| getLogger | () => TsLogger | 获取全局单例 |
| getChildLogger | (bindings?, opts?) => TsLogger | 创建子logger |
| buildLogger | (settings) => TsLogger | 构建完整logger |
| resolveSettings | () => ResolvedSettings | 解析日志配置 |
| attachExternalTransport | (logger, transport) => void | 附加外部传输 |
| registerLogTransport | (transport) => () => void | 注册外部传输 |
| toPinoLikeLogger | (logger, level) => PinoLikeLogger | 适配Baileys |

### 2.2 getLogger 核心算法

```
1. 调用resolveSettings()获取配置
2. 检查缓存logger是否需要重建
3. 配置变更时调用buildLogger()重建
4. 缓存至loggingState.cachedLogger
```

### 2.3 buildLogger 核心算法

```
1. 创建TsLog实例
2. silent级别快速路径(跳过文件系统操作)
3. 正常路径:
   - 创建日志目录
   - 清理过期滚动日志
   - 获取当前文件大小
   - 附加文件Transport
   - 文件大小上限检查(500MB)
```

**关键常量**：MAX_FILE_BYTES = 500MB

---

## 3. 日志配置管理 (config.ts)

### 3.1 readLoggingConfig

```typescript
// 优先级：
// 1. 检查是否跳过(config schema/validate命令)
// 2. 动态加载config.js
// 3. 获取logging配置段
// 4. 类型守卫确保非空对象
```

### 3.2 shouldSkipMutatingLoggingConfigRead

```typescript
// 判断是否为config schema/validate命令
// 避免触发配置加载的副作用
```

---

## 4. 日志级别 (levels.ts)

### 4.1 核心方法

| 方法 | 功能 |
|------|------|
| tryParseLogLevel | 解析日志级别字符串 |
| normalizeLogLevel | 标准化日志级别 |
| levelToMinLevel | 转换为TsLog内部数值 |

### 4.2 日志级别映射

| LogLevel | TsLog minLevel |
|----------|---------------|
| trace    | 1             |
| debug    | 2             |
| info     | 3             |
| warn     | 4             |
| error    | 5             |
| fatal    | 6             |
| silent   | +∞            |

---

## 5. 敏感信息脱敏 (redact.ts)

### 5.1 核心方法

| 方法 | 功能 |
|------|------|
| redactSensitiveText | 核心脱敏函数 |
| redactToolDetail | 工具详情脱敏 |
| redactSensitiveLines | 批量行脱敏 |
| maskToken | Token遮蔽 |
| redactPemBlock | PEM私钥块脱敏 |

### 5.2 脱敏模式

| 模式 | 说明 |
|------|------|
| "off" | 不脱敏 |
| "tools" | 仅工具相关 |

### 5.3 默认脱敏正则

20+种敏感信息：
- ENV风格: KEY/TOKEN/SECRET/PASSWORD赋值
- JSON字段: apiKey, token, secret, password
- CLI参数: --api-key, --token
- Authorization Bearer Token
- PEM私钥块
- 常见API Key前缀: sk-, ghp_, github_pat_, xoxb-, gsk_, AIza, pplx-, npm_

### 5.4 maskToken规则

```
- 长度 < 18: 直接替换为 ***
- 长度 >= 18: 前6...后4 (如 sk-abcde...1234)
```

---

## 6. 诊断日志 (diagnostic.ts)

### 6.1 Webhook诊断

| 方法 | 功能 |
|------|------|
| logWebhookReceived | 记录Webhook接收 |
| logWebhookProcessed | 记录Webhook处理完成 |
| logWebhookError | 记录Webhook错误(总是error级别) |

### 6.2 消息队列诊断

| 方法 | 功能 |
|------|------|
| logMessageQueued | 记录消息入队 |
| logMessageProcessed | 记录消息处理结果 |

### 6.3 Session状态诊断

| 方法 | 功能 |
|------|------|
| logSessionStateChange | 记录Session状态转换 |
| logSessionStuck | 记录Session卡住警告 |

### 6.4 心跳机制

```typescript
// startDiagnosticHeartbeat:
// 1. 防重入(全局heartbeatInterval)
// 2. 动态配置获取
// 3. 剪枝旧session状态
// 4. 统计计算
// 5. 静默检测
// 6. 心跳日志
// 7. 过期轮询清理
// 8. 卡住检测
// 9. unref()允许进程正常退出

// 配置：
// - 心跳间隔: 30秒
// - Session保留: 30分钟idle
// - 上限: 2000个session
```

---

## 7. 子系统日志 (subsystem.ts)

### 7.1 createSubsystemLogger

```typescript
// 创建子系统日志记录器
// 返回SubsystemLogger:
{
  subsystem: string
  isEnabled: (level, target?) => boolean
  trace: (message, meta?) => void
  debug: (message, meta?) => void
  info: (message, meta?) => void
  warn: (message, meta?) => void
  error: (message, meta?) => void
  fatal: (message, meta?) => void
  raw: (message) => void
  child: (name) => SubsystemLogger
}
```

### 7.2 格式化函数

| 函数 | 功能 |
|------|------|
| pickSubsystemColor | 基于哈希分配颜色(6色轮换) |
| formatSubsystemForConsole | 简化subsystem显示名 |
| stripRedundantSubsystemPrefixForConsole | 去除重复前缀 |

---

## 8. 辅助工具

### 8.1 redact-bounded.ts

```typescript
// 边界安全正则替换
// 超长文本(>32768)分段处理(16384字符/块)
// 防止正则注入/过度回溯
```

### 8.2 redact-identifier.ts

```typescript
// 标识符脱敏
// 返回: sha256:{12位hash}
```

### 8.3 console.ts

| 函数 | 功能 |
|------|------|
| getConsoleSettings | 解析控制台日志级别和样式 |
| enableConsoleCapture | 劫持console.*方法 |
| shouldLogSubsystemToConsole | subsystem白名单/黑名单过滤 |

---

## 9. 设计特点

| 特性 | 实现 |
|------|------|
| **永不阻塞** | 所有日志异常被吞掉 |
| **双重输出** | 文件日志+控制台日志 |
| **滚动日志** | 按日期自动滚动，超24小时清理 |
| **大小保护** | 超500MB停止写入 |
| **敏感信息保护** | 20+正则模式脱敏 |
| **单例缓存** | 配置不变不重建 |
| **测试优化** | Vitest默认silent |
| **外部扩展** | LogTransport接口 |
| **诊断事件** | Webhook/Session/Queue覆盖 |
| **心跳监控** | 30秒心跳检测卡住Session |

---

## 10. 总结

| 能力 | 说明 |
|------|------|
| **TsLog封装** | 单例缓存+子logger |
| **文件日志** | 原子写入+滚动+大小保护 |
| **敏感脱敏** | 20+正则模式 |
| **诊断监控** | Webhook/Session/Queue事件 |
| **心跳检测** | 卡住Session警告 |
| **子系统隔离** | 颜色+前缀格式化 |
| **Console劫持** | 同时写入文件 |
| **外部扩展** | LogTransport接口 |