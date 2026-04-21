# src/infra/ - 基础设施层概述

## 🏗️ 系统架构概述

OpenClaw的infra模块是**最大的核心基础设施层**（495+个文件），包含执行批准、设备配对、系统运行、网络安全等核心基础设施。

---

## 1. 模块结构概览

```
src/infra/
├── exec-approvals*.ts          # 执行批准系统（20+文件）
├── system-run*.ts              # 系统运行管理
├── exec-*.ts                   # 执行相关（wrapper、policy、resolution等）
├── device-pairing.ts           # 设备配对（32KB核心）
├── state-migrations.ts         # 状态迁移（38KB核心）
├── update*.ts                  # 更新系统
├── net/                        # 网络基础（SSRF、代理、请求守卫）
├── heartbeat*.ts               # 心跳系统
├── fetch.ts                    # 增强fetch
├── push-apns.ts                # APNs推送
├── tailscale.ts                # Tailscale VPN
└── ...其他数百个工具文件
```

---

## 2. 核心子系统

### 2.1 执行批准系统 (exec-approvals*.ts)

| 文件 | 职责 |
|------|------|
| exec-approvals.ts | 核心批准逻辑 |
| exec-approval-*.ts | 各种批准场景实现 |
| exec-safe-bin-*.ts | 安全二进制策略 |
| exec-wrapper-*.ts | 包装器识别和解析 |

**核心功能**：
- 多层次执行审批（deny/allowlist/full）
- 命令链分析和风险识别
- 包装器解包（sudo/npx/deno等）
- 别名展开
- 审批持久化

---

### 2.2 系统运行 (system-run*.ts, exec-*.ts)

**核心功能**：
- 系统命令执行
- 执行计划生成
- 安全策略应用
- 结果收集和截断

---

### 2.3 设备配对 (device-pairing.ts)

**核心功能**：
- 设备配对管理
- 配对码生成和验证
- 配对状态持久化
- 多设备支持

---

### 2.4 状态迁移 (state-migrations.ts)

**核心功能**：
- 配置状态版本迁移
- 自动配置修复
- Schema升级
- 向后兼容处理

---

### 2.5 更新系统 (update*.ts)

| 文件 | 职责 |
|------|------|
| update-channels.ts | 更新频道管理 |
| update-runners.ts | 更新执行器 |
| update-startup.ts | 启动时更新检查 |

**核心功能**：
- 自动更新检查
- 版本比较
- 增量更新
- 回滚支持

---

### 2.6 网络安全 (net/)

| 文件 | 职责 |
|------|------|
| net/ssrf*.ts | SSRF攻击防护 |
| net/proxy*.ts | 代理配置和管理 |
| net/request-guards.ts | 请求守卫 |

**核心功能**：
- SSRF攻击防护
- 私有网络访问控制
- 代理自动配置
- 请求过滤和验证

---

### 2.7 心跳系统 (heartbeat*.ts)

**核心功能**：
- 系统健康探测
- 定期心跳发送
- 心跳失败处理
- 状态上报

---

### 2.8 APNs推送 (push-apns.ts)

**核心功能**：
- Apple推送通知服务集成
- 推送证书管理
- 批量推送
- 错误处理和重试

---

### 2.9 Tailscale集成 (tailscale.ts)

**核心功能**：
- Tailscale VPN集成
- 网状网络发现
- 私有机名解析
- 安全通信通道

---

## 3. 设计亮点

| 特性 | 实现 | 说明 |
|------|------|------|
| **分层安全** | exec-approvals | 多层审批策略 |
| **命令链分析** | system-run-plan | 复杂命令管道支持 |
| **自动迁移** | state-migrations | 平滑升级 |
| **网络防护** | net/ssrf | 企业级安全防护 |
| **自动更新** | update-* | 无缝版本更新 |
| **多设备配对** | device-pairing | 灵活的设备管理 |
