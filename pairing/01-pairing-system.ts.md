# src/pairing/ - 配对系统详细分析

## 🏗️ 系统架构概述

OpenClaw的pairing系统是**安全配对管理核心**，支持多渠道、多账户的配对码生成、审批和allowFrom列表维护。

---

## 1. 核心模块结构

```
src/pairing/
├── pairing-store.ts          # 核心配对存储管理(主入口)
├── pairing-store.types.ts     # 类型定义
├── allow-from-store-read.ts   # allowFrom列表读取
├── pairing-challenge.ts       # 配对挑战发放
├── pairing-messages.ts        # 配对消息构建
└── setup-code.ts              # 配对码编码/解析
```

---

## 2. 配对码生成机制

### 2.1 randomCode

```typescript
// 码长: 8字符
// 字符集: ABCDEFGHJKLMNPQRSTUVWXYZ23456789(去除易混淆字符0、O、1、I)
// 安全性: crypto.randomInt加密随机
// 复杂度: 约6.5亿种组合(28^8)
```

### 2.2 generateUniqueCode

```typescript
// 重试机制确保生成不冲突的配对码
// 上限500次尝试
// 失败抛出"failed to generate unique pairing code"
```

---

## 3. 配对请求管理

### 3.1 upsertChannelPairingRequest

```typescript
// 核心算法流程:
// 1. 文件加锁 → 2. 读取现有请求 → 3. 清理过期请求
// 4. 按账户分组的请求数检查
// 5. 存在匹配请求 → 更新lastSeenAt + 返回现有码
// 6. 不存在:
//    a. 检查账户待处理数是否已达上限(PAIRING_PENDING_MAX=3)
//    b. 生成唯一码 → 创建新请求 → 写入文件 → 返回新码

// 错误处理:
// - TTL过期清理(默认60分钟)
// - 每个账户最多3个待处理请求
// - 文件并发写入使用withFileLock乐观锁
```

### 3.2 listChannelPairingRequests

```typescript
// 1. 读取并清理过期请求
// 2. 按账户分组并强制执行PAIRING_PENDING_MAX=3限制
// 3. 按createdAt升序排序返回
```

---

## 4. allowFrom列表维护

### 4.1 文件路径解析

```typescript
// 文件命名规则:
// - 默认账户: {channel}-allowFrom.json
// - 指定账户: {channel}-{accountId}-allowFrom.json

// 路径遍历防护: safeChannelKey过滤\\/:*?"<>|和..
```

### 4.2 readChannelAllowFromStore

```typescript
// 默认账户 → 合并scoped + legacy(向后兼容)
// 非默认账户 → 只读独立文件

// 向后兼容策略:
// - 默认账户同时读取两个文件,去重合并
// - 非默认账户只读独立文件,避免跨账户污染
```

### 4.3 读取缓存机制

```typescript
// mtime/size基于的缓存
// 缓存失效条件:
// - 文件不存在→存在
// - mtimeMs变化(文件被修改)
// - size变化(文件大小改变)
```

---

## 5. 配对码审批

### 5.1 approveChannelPairingCode

```typescript
// 核心算法流程:
// 1. 规范化配对码(大写)
// 2. 查找匹配的待处理请求
// 3. 从请求列表中移除
// 4. 将请求的id添加到allowFrom列表
// 5. 返回配对请求详情

// 关键设计点:
// - 配对码不区分大小写匹配
// - 审批成功后将设备ID加入allowFrom允许列表
// - 原子性: 使用withFileLock保证读写一致性
```

---

## 6. 配对挑战机制

### 6.1 issuePairingChallenge

```typescript
// 核心流程:
// 1. 调用upsertPairingRequest创建/更新配对请求
// 2. 如果是新创建,发送配对码给用户
// 3. 返回{created, code}
```

---

## 7. 错误处理机制

### 7.1 文件锁机制

```typescript
// 锁配置: 10次重试,指数退避(100ms-10s),30s后强制释放
```

### 7.2 异常处理模式

| 场景 | 处理方式 |
|------|---------|
| 文件不存在 | 返回空列表/默认值 |
| JSON解析失败 | 返回空entries,缓存文件存在状态 |
| 路径遍历攻击 | safeChannelKey/safeAccountKey过滤危险字符 |
| 配对码满 | 返回created:false |
| 过期请求 | pruneExpiredRequests自动清理 |

---

## 8. 配对URL生成 (setup-code.ts)

### 8.1 encodePairingSetupCode

```typescript
// Payload结构: { url: string, bootstrapToken: string }
// base64url编码(无padding)
```

### 8.2 URL解析优先级

```typescript
// 1. plugins.entries.device-pair.config.publicUrl(最高)
// 2. gateway.tailscale.mode=serve/funnel(MagicDNS)
// 3. gateway.remote.url
// 4. gateway.bind + 自动网络接口选择(LAN/Tailscale/loopback)
```

### 8.3 移动端明文WebSocket限制

```typescript
// 私有网络/本地/模拟器才允许ws://
// 公网必须wss://
```

---

## 9. 关键设计总结

| 设计点 | 实现方式 |
|--------|---------|
| **配对码格式** | 8位字母数字,去除易混淆字符 |
| **待处理上限** | 每账户3个请求(PAIRING_PENDING_MAX) |
| **TTL管理** | 60分钟过期(PAIRING_PENDING_TTL_MS) |
| **并发安全** | 文件锁(指数退避重试+30s stale) |
| **读取优化** | mtime/size缓存,避免重复IO |
| **多账户隔离** | 非默认账户只读独立文件 |
| **向后兼容** | 默认账户合并legacy + scoped |
| **路径安全** | 过滤\\/:*?"<>|和.. |
| **移动端安全** | 公网强制wss,私有网络允许ws |