# 系统状态管理系统分析

> 文件: `src/infra/system-presence.ts` (290行)  
> 功能: 多节点系统存在状态跟踪和管理核心  
> 重要性: ⭐⭐⭐⭐⭐ 核心基础设施

## 🎯 系统概述

`system-presence.ts` 是 OpenClaw 分布式系统中的**节点状态管理中心**，负责跟踪和管理整个网络中所有节点的实时状态信息。该系统支持多节点协调、状态同步、过期清理等关键功能。

## 📋 核心数据类型定义

### SystemPresence 接口
```typescript
export type SystemPresence = {
  host?: string;           // 主机名
  ip?: string;            // IP地址
  version?: string;       // 应用版本
  platform?: string;      // 平台信息 (如 "macos 14.2.1")
  deviceFamily?: string;  // 设备类型 (Mac/Windows/Linux)
  modelIdentifier?: string; // 设备型号标识
  lastInputSeconds?: number; // 最后输入时间(秒)
  mode?: string;          // 运行模式 (gateway/agent等)
  reason?: string;        // 状态原因
  deviceId?: string;      // 设备ID
  roles?: string[];       // 角色列表
  scopes?: string[];      // 作用域列表
  instanceId?: string;    // 实例ID
  text: string;           // 状态文本描述 (必填)
  ts: number;             // 时间戳 (必填)
};
```

### SystemPresenceUpdate 接口
```typescript
export type SystemPresenceUpdate = {
  key: string;                    // 节点键值
  previous?: SystemPresence;      // 之前的状态
  next: SystemPresence;          // 新的状态
  changes: Partial<SystemPresence>; // 变更内容
  changedKeys: (keyof SystemPresence)[]; // 变更的字段列表
};
```

## 🔧 核心方法详细分析

### 1. `normalizePresenceKey(key: string | undefined): string | undefined`
**功能**: 标准化节点键值
**参数**: `key` - 原始键值字符串
**返回值**: 小写标准化后的键值或undefined
**逻辑**: 调用 `normalizeOptionalLowercaseString` 进行标准化处理

### 2. `resolvePrimaryIPv4(): string | undefined`
**功能**: 解析主IPv4地址
**返回值**: 主LAN IPv4地址或主机名
**逻辑**: 
- 优先使用 `pickBestEffortPrimaryLanIPv4()` 获取最佳LAN IP
- 失败时回退到 `os.hostname()`

### 3. `initSelfPresence()` - 核心初始化方法
**功能**: 初始化当前节点的状态信息
**详细逻辑**:

```typescript
function initSelfPresence() {
  const host = os.hostname();                    // 获取主机名
  const ip = resolvePrimaryIPv4() ?? undefined;  // 解析IP地址
  const version = resolveRuntimeServiceVersion(process.env); // 获取版本
  
  // macOS专用：获取硬件型号
  const modelIdentifier = (() => {
    const p = os.platform();
    if (p === "darwin") {
      const res = spawnSync("sysctl", ["-n", "hw.model"], {
        encoding: "utf-8",
      });
      const out = normalizeOptionalString(res.stdout) ?? "";
      return out.length > 0 ? out : undefined;
    }
    return os.arch(); // 其他平台返回架构信息
  })();
  
  // 获取macOS版本号
  const macOSVersion = () => {
    const res = spawnSync("sw_vers", ["-productVersion"], {
      encoding: "utf-8",
    });
    const out = normalizeOptionalString(res.stdout) ?? "";
    return out.length > 0 ? out : os.release();
  };
  
  // 构建平台信息字符串
  const platform = (() => {
    const p = os.platform();
    const rel = os.release();
    if (p === "darwin") {
      return `macos ${macOSVersion()}`;
    }
    if (p === "win32") {
      return `windows ${rel}`;
    }
    return `${p} ${rel}`;
  })();
  
  // 设备类型识别
  const deviceFamily = (() => {
    const p = os.platform();
    if (p === "darwin") return "Mac";
    if (p === "win32") return "Windows";
    if (p === "linux") return "Linux";
    return p;
  })();
  
  // 构建状态文本
  const text = `Gateway: ${host}${ip ? ` (${ip})` : ""} · app ${version} · mode gateway · reason self`;
  
  const selfEntry: SystemPresence = {
    host, ip, version, platform, deviceFamily, modelIdentifier,
    mode: "gateway", reason: "self", text, ts: Date.now(),
  };
  
  const key = normalizeLowercaseStringOrEmpty(host);
  entries.set(key, selfEntry);  // 存储到内存映射
}
```

### 4. `ensureSelfPresence()` - 自状态保护
**功能**: 确保总是存在当前节点的状态
**逻辑**: 如果内存映射被清空（如热重载），重新初始化自身状态

### 5. `touchSelfPresence()` - 自状态刷新
**功能**: 刷新当前节点的时间戳
**逻辑**:
- 获取主机名作为键值
- 如果存在则更新时间戳，不存在则重新初始化

### 6. `parsePresence(text: string): SystemPresence` - 状态解析器
**功能**: 解析状态文本字符串为标准格式
**参数**: `text` - 原始状态文本
**返回值**: 解析后的 SystemPresence 对象
**解析模式**:
```regex
/Node:\s*([^ (]+)\s*\(([^)]+)\)\s*·\s*app\s*([^·]+?)\s*·\s*last input\s*([0-9]+)s ago\s*·\s*mode\s*([^·]+?)\s*·\s*reason\s*(.+)$/i
```
**匹配捕获组**:
1. 主机名
2. IP地址
3. 应用版本
4. 最后输入时间(秒)
5. 运行模式
6. 状态原因

### 7. `updateSystemPresence(payload: SystemPresencePayload): SystemPresenceUpdate` - 核心更新方法
**功能**: 更新节点状态并返回变更信息
**参数**: `payload` - 状态更新载荷
**返回值**: 包含变更详情的 SystemPresenceUpdate 对象

**详细逻辑**:

1. **键值解析优先级**（从高到低）：
   - `payload.deviceId`
   - `payload.instanceId`
   - 解析文本中的 `instanceId`
   - 解析文本中的 `host`
   - 解析文本中的 `ip`
   - 文本前64字符的哈希
   - 当前主机名

2. **状态合并策略**:
   ```typescript
   const merged: SystemPresence = {
     ...existing,           // 现有状态
     ...parsed,            // 解析文本获得的状态
     host: payload.host ?? parsed.host ?? existing.host,
     ip: payload.ip ?? parsed.ip ?? existing.ip,
     version: payload.version ?? parsed.version ?? existing.version,
     // ... 其他字段的类似合并逻辑
     ts: Date.now(),       // 更新时间戳
   };
   ```

3. **变更检测**: 只跟踪关键字段的变更
   ```typescript
   const trackKeys = ["host", "ip", "version", "mode", "reason"] as const;
   ```

### 8. `upsertPresence(key: string, presence: Partial<SystemPresence>)` - 插入/更新方法
**功能**: 强制插入或更新指定键值的状态
**参数**: 
- `key` - 节点键值
- `presence` - 部分状态对象

**特点**: 支持roles和scopes的数组合并

### 9. `listSystemPresence(): SystemPresence[]` - 状态列表获取
**功能**: 获取所有活跃节点的状态列表
**返回值**: 按时间戳降序排列的状态数组

**关键逻辑**:

1. **过期清理**: 删除超过TTL（5分钟）的条目
2. **容量限制**: 超过MAX_ENTRIES（200）时按LRU策略清理
3. **自状态刷新**: 调用 `touchSelfPresence()` 刷新当前节点
4. **排序**: 按时间戳从新到旧排序

## 🏗️ 系统设计亮点

### 1. **智能键值解析**
多层回退机制确保节点识别的可靠性：
```
deviceId → instanceId → host → ip → text哈希 → hostname
```

### 2. **状态合并策略**
- 保留现有状态的完整信息
- 新数据优先但不做破坏性覆盖
- 支持增量更新

### 3. **自动清理机制**
- **TTL过期**: 5分钟无更新自动清理
- **容量限制**: 最多200个节点，LRU清理
- **定期刷新**: 访问时自动刷新当前节点

### 4. **跨平台支持**
- macOS: 使用 `sysctl` 获取硬件型号
- Windows/Linux: 使用标准OS API
- 自适应平台字符串格式

### 5. **内存优化**
- 使用 `Map` 存储，O(1)复杂度
- 惰性初始化，避免不必要的开销
- 批量操作优化

## 🔍 使用场景

1. **节点发现**: 新节点加入网络时自动注册
2. **健康检查**: 监控各节点的在线状态
3. **负载均衡**: 根据节点状态进行任务分配
4. **故障转移**: 检测到节点离线时触发备用方案
5. **集群管理**: 可视化整个分布式系统的状态

## ⚠️ 注意事项

1. **线程安全**: 当前实现假设单线程访问，多线程环境需要加锁
2. **内存泄漏**: 大量节点快速进出可能导致短暂内存压力
3. **时钟同步**: 依赖系统时钟，节点间时间差异可能影响TTL计算
4. **网络分区**: 在网络分区情况下可能出现状态不一致

这个系统为 OpenClaw 的分布式架构提供了**坚实的状态管理基础**，是整个集群协调和管理的**核心基础设施**。