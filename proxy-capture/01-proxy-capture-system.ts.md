# src/proxy-capture/ - 代理服务器和流量捕获详细分析

## 🏗️ 系统架构概述

OpenClaw的proxy-capture是**企业级流量捕获系统**，提供HTTP/HTTPS代理、流量记录、覆盖率报告和诊断查询。

---

## 1. 核心模块结构

```
src/proxy-capture/
├── proxy-server.ts    # HTTP/HTTPS代理服务器(主入口)
├── coverage.ts        # 流量捕获覆盖率报告
├── store.sqlite.ts    # SQLite数据库存储层
├── ca.ts              # CA证书生成与管理
├── blob-store.ts      # 二进制大对象存储
├── env.ts             # 环境变量配置
├── paths.ts           # 文件路径解析
├── query.ts           # 查询接口封装
├── runtime.ts         # 运行时拦截(fetch/WebSocket)
└── types.ts           # 类型定义
```

---

## 2. 代理服务器 (proxy-server.ts)

### 2.1 核心方法

| 方法 | 功能 |
|------|------|
| parseConnectTarget | 解析HTTP CONNECT目标地址 |
| normalizeTargetUrl | 规范化HTTP请求URL |
| readBody | 异步读取HTTP请求体 |
| startDebugProxyServer | 启动调试代理服务器 |

### 2.2 startDebugProxyServer核心流程

```typescript
// 请求处理流程(HTTP):
// 请求 → 记录outbound request事件 
//      → 转发到上游服务器 
//      → 接收响应 
//      → 记录inbound response事件 
//      → 返回给客户端

// CONNECT隧道处理:
// CONNECT请求 → 解析目标地址 
//            → 建立到目标的TCP连接 
//            → 返回200 Connection Established 
//            → 双向pipe(clientSocket ↔ upstreamSocket)
```

---

## 3. 流量捕获覆盖 (coverage.ts)

### 3.1 覆盖状态类型

| 状态 | 说明 |
|------|------|
| captured | 已完整捕获(request + response) |
| proxy-only | 仅代理,未解密捕获 |
| uncovered | 未覆盖 |

### 3.2 核心方法

| 方法 | 功能 |
|------|------|
| listDebugProxyCoverageEntries | 列出所有覆盖条目 |
| summarizeDebugProxyCoverage | 统计覆盖摘要 |
| buildDebugProxyCoverageReport | 构建完整覆盖率报告 |
| maybeWarnAboutDebugProxyCoverage | 输出未覆盖模块警告 |

---

## 4. SQLite存储 (store.sqlite.ts)

### 4.1 数据库Schema

```sql
-- 会话表
capture_sessions (id, started_at, ended_at, mode, source_scope, source_process, proxy_url, db_path, blob_dir)

-- 事件表
capture_events (id, session_id, ts, source_scope, protocol, direction, kind, flow_id, method, host, path, status, close_code, content_type, headers_json, data_text, data_blob_id, data_sha256, error_text, meta_json)
```

### 4.2 核心方法

| 方法 | 功能 |
|------|------|
| upsertSession | 插入或更新会话记录 |
| endSession | 标记会话结束时间 |
| persistPayload | 存储gzip压缩的blob |
| recordEvent | 记录流量捕获事件 |
| listSessions | 列出最近的会话 |
| getSessionEvents | 获取指定会话的所有事件 |
| summarizeSessionCoverage | 分析会话覆盖情况 |
| queryPreset | 执行预定义诊断查询 |
| purgeAll | 删除所有会话、事件和blob |
| deleteSessions | 删除指定的会话及关联数据 |

### 4.3 预定义查询Preset

| Preset | 用途 | SQL逻辑 |
|--------|------|---------|
| double-sends | 检测重复发送 | GROUP BY host, path, method, data_sha256 HAVING COUNT > 1 |
| retry-storms | 检测重试风暴 | WHERE status >= 429 GROUP BY host, path |
| cache-busting | 检测缓存破坏 | WHERE path LIKE '%?%' OR headers LIKE '%cache-control%' |
| ws-duplicate-frames | WebSocket重复帧 | WHERE kind='ws-frame' GROUP BY data_sha256 |
| missing-ack | 缺失确认帧 | 找出没有对应inbound的outbound帧 |
| error-bursts | 错误突发 | WHERE kind='error' GROUP BY host, path |

---

## 5. CA证书管理 (ca.ts)

### 5.1 ensureDebugProxyCa

```typescript
// 核心逻辑:
// 1. 确保证书目录存在
// 2. 若证书已存在,直接返回
// 3. 否则调用openssl生成RSA-2048、SHA-256、7天有效期的CA证书
// OpenSSL命令: openssl req -x509 -newkey rsa:2048 -sha256 -days 7 -nodes -keyout root-ca-key.pem -out root-ca.pem -subj /CN=OpenClaw Debug Proxy
```

---

## 6. Blob存储 (blob-store.ts)

### 6.1 writeCaptureBlob

```typescript
// 核心算法:
// 1. 计算数据的SHA-256哈希
// 2. 取哈希前24字符作为blobId
// 3. 文件名格式: ${blobId}.bin.gz
// 4. 若文件不存在则写入(去重)
// 5. 返回元数据记录

// 返回: { blobId, path, encoding, sizeBytes, sha256, contentType }
```

---

## 7. 运行时拦截 (runtime.ts)

### 7.1 fetch拦截补丁

| 方法 | 功能 |
|------|------|
| installDebugProxyGlobalFetchPatch | 为globalThis.fetch打补丁 |
| uninstallDebugProxyGlobalFetchPatch | 恢复原始fetch |
| isDebugProxyGlobalFetchPatchInstalled | 检查补丁是否已安装 |
| initializeDebugProxyCapture | 初始化捕获会话 |
| finalizeDebugProxyCapture | 结束捕获会话 |

### 7.2 事件捕获

```typescript
// captureHttpExchange: 记录HTTP交换(request + response)
// captureWsEvent: 记录WebSocket事件(open/frame/close/error)
```

---

## 8. 环境配置 (env.ts)

### 8.1 resolveDebugProxySettings

```typescript
// 环境变量列表:
// - OPENCLAW_DEBUG_PROXY_ENABLED: 启用调试代理
// - OPENCLAW_DEBUG_PROXY_URL: 代理服务器URL
// - OPENCLAW_DEBUG_PROXY_DB_PATH: SQLite数据库路径
// - OPENCLAW_DEBUG_PROXY_BLOB_DIR: Blob文件目录
// - OPENCLAW_DEBUG_PROXY_CERT_DIR: CA证书目录
// - OPENCLAW_DEBUG_PROXY_SESSION_ID: 会话ID
// - OPENCLAW_DEBUG_PROXY_REQUIRE: 是否强制启用
```

---

## 9. 架构总结

```
┌─────────────────────────────────────────────────────────────┐
│                    调试代理捕获系统                           │
├─────────────────────────────────────────────────────────────┤
│  proxy-server.ts                                            │
│  ├── HTTP代理服务器                                         │
│  │   ├── 捕获普通HTTP请求/响应                              │
│  │   └── 捕获HTTPS CONNECT隧道                              │
│  └── parseConnectTarget() - 地址解析                        │
├─────────────────────────────────────────────────────────────┤
│  runtime.ts                                                │
│  ├── fetch拦截补丁                                         │
│  │   ├── captureHttpExchange() - HTTP交换记录               │
│  │   └── captureWsEvent() - WebSocket事件记录              │
│  └── 生命周期管理(initialize/finalize)                     │
├─────────────────────────────────────────────────────────────┤
│  store.sqlite.ts + blob-store.ts                            │
│  ├── DebugProxyCaptureStore - SQLite操作                   │
│  │   ├── 事件记录(recordEvent)                              │
│  │   ├── 会话管理(upsertSession/endSession)                │
│  │   ├── 预定义查询(queryPreset)                           │
│  │   └── 级联删除(deleteSessions)                          │
│  └── Blob存储(gzip压缩,SHA-256去重)                         │
├─────────────────────────────────────────────────────────────┤
│  ca.ts                                                      │
│  └── ensureDebugProxyCa() - OpenSSL生成自签名CA            │
├─────────────────────────────────────────────────────────────┤
│  coverage.ts                                                │
│  └── 覆盖报告(哪些模块已接入/未接入调试代理)                 │
└─────────────────────────────────────────────────────────────┘
```