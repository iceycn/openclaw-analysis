# src/shared/ - 共享工具层概述

## 🏗️ 系统架构概述

OpenClaw的shared模块是**跨模块共享的基础工具层**（75+个文件），被整个代码库广泛引用，提供文本处理、网络工具、配置评估等基础功能。

---

## 1. 模块结构概览

```
src/shared/
├── text/                       # 文本处理子模块
│   ├── assistant-visible-text.ts   # 助手可见文本（591行）
│   ├── code-block.ts         # 代码块处理
│   ├── markdown-strip.ts     # Markdown剥离
│   ├── reasoning-tag.ts      # 推理标签
│   └── ...其他文本工具
├── net/                        # 网络工具
│   ├── ip.ts                 # IP地址处理（353行）
│   ├── url-redact.ts         # URL脱敏
│   └── ...其他网络工具
├── chat-message-content.ts     # 聊天消息内容（188行）
├── config-eval.ts             # 配置表达式求值（180行）
├── device-auth.ts             # 设备认证
├── device-auth-store.ts       # 设备认证存储
├── node-match.ts              # 节点匹配（166行）
├── node-resolve.ts            # 节点解析
├── requirements.ts            # 运行时依赖检查（221行）
├── assistant-error-format.ts  # 错误格式化（194行）
├── usage-aggregates.ts        # 用量聚合（109行）
└── ...其他工具
```

---

## 2. 核心子模块

### 2.1 文本处理 (text/)

| 文件 | 职责 | 规模 |
|------|------|------|
| assistant-visible-text.ts | 助手可见文本处理 | 591行 |
| code-block.ts | 代码块提取和处理 | - |
| markdown-strip.ts | Markdown标签剥离 | - |
| reasoning-tag.ts | 推理标签处理 | - |

**核心功能**：
- 文本规范化
- Markdown处理
- 代码提取
- 推理内容识别

---

### 2.2 网络工具 (net/)

| 文件 | 职责 | 规模 |
|------|------|------|
| ip.ts | IP地址处理 | 353行 |
| url-redact.ts | URL脱敏 | - |

**核心功能**：
- IP地址验证和归一化
- 私有IP检测
- URL安全脱敏
- 主机名处理

---

### 2.3 聊天消息内容 (chat-message-content.ts)

**核心功能**：
- 消息内容规范化
- 多模态内容处理
- 内容类型识别

---

### 2.4 配置评估 (config-eval.ts)

**核心功能**：
- 配置表达式求值
- 动态配置解析
- 配置依赖计算

---

### 2.5 设备认证 (device-auth.ts, device-auth-store.ts)

**核心功能**：
- 设备认证状态管理
- 认证凭证存储
- 设备身份验证

---

### 2.6 节点匹配和解析

| 文件 | 职责 |
|------|------|
| node-match.ts | 节点匹配逻辑（166行） |
| node-resolve.ts | 节点解析 |

**核心功能**：
- 节点标识匹配
- 节点路径解析
- 节点关系计算

---

### 2.7 运行时依赖检查 (requirements.ts)

**核心功能**：
- 系统依赖检查
- 版本兼容性验证
- 缺失依赖提示

---

### 2.8 错误格式化 (assistant-error-format.ts)

**核心功能**：
- 错误消息格式化
- 用户友好的错误提示
- 错误上下文提取

---

### 2.9 用量聚合 (usage-aggregates.ts)

**核心功能**：
- 使用统计聚合
- 配额计算
- 用量报告生成

---

## 3. 设计亮点

| 特性 | 实现 | 说明 |
|------|------|------|
| **文本规范化** | text/* | 全面的文本处理 |
| **IP处理** | net/ip.ts | 企业级网络工具 |
| **配置求值** | config-eval.ts | 动态配置支持 |
| **设备认证** | device-auth*.ts | 安全的设备管理 |
| **错误格式化** | assistant-error-format.ts | 用户友好的错误 |
| **用量统计** | usage-aggregates.ts | 细粒度用量跟踪 |

---

## 4. 使用方式

```typescript
// 文本处理
import { extractCodeBlocks } from "../shared/text/code-block.js";
import { stripMarkdown } from "../shared/text/markdown-strip.js";

// 网络工具
import { isPrivateIP } from "../shared/net/ip.js";
import { redactUrl } from "../shared/net/url-redact.js";

// 配置评估
import { evalConfigExpr } from "../shared/config-eval.js";

// 设备认证
import { verifyDeviceAuth } from "../shared/device-auth.js";
```
