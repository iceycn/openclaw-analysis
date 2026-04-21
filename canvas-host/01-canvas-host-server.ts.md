# src/canvas-host/ - Canvas Web服务器详细分析

## 🏗️ 系统架构概述

OpenClaw的Canvas Host是**实时Canvas交互系统**，提供HTTP/WebSocket服务器、文件监控和热重载功能。

---

## 1. 核心模块结构

```
src/canvas-host/
├── server.ts          # 主入口(HTTP/WebSocket+热重载)
├── file-resolver.ts   # 文件路径解析与安全检查
├── a2ui.ts            # A2UI内置UI处理+热重载脚本注入
├── server.test.ts     # 服务器测试
├── server.state-dir.test.ts  # 状态目录测试
└── a2ui/              # 内置UI资源
    ├── index.html
    └── a2ui.bundle.js
```

---

## 2. 核心类型

### 2.1 CanvasHostOpts

```typescript
type CanvasHostOpts = {
  runtime: RuntimeEnv              // 运行时环境
  rootDir?: string                  // Canvas根目录路径
  port?: number                     // 监听端口
  listenHost?: string               // 监听主机
  allowInTests?: boolean            // 是否允许在测试中运行
  liveReload?: boolean              // 是否启用热重载
  watchFactory?: typeof chokidar.watch  // 文件监控工厂函数
  webSocketServerClass?: typeof WebSocketServer  // WebSocket服务器类
}
```

### 2.2 CanvasHostHandler

```typescript
type CanvasHostHandler = {
  rootDir: string                                        // 根目录
  basePath: string                                        // 基础路径
  handleHttpRequest: (req, res) => Promise<boolean>  // HTTP处理器
  handleUpgrade: (req, socket, head) => boolean      // WebSocket升级处理器
  close: () => Promise<void>                              // 关闭清理
}
```

---

## 3. 主入口函数

### 3.1 createCanvasHostHandler

```typescript
// 内部组件:
const wss = new WebSocketServerClass({ noServer: true })  // WebSocket服务器
const sockets = new Set<WebSocket>()                       // 活跃连接集合
const broadcastReload = () => {                            // 广播reload到所有连接
  for (const ws of sockets) {
    try { ws.send("reload") } catch {}
  }
}
const scheduleReload = () => {                             // 防抖调度(75ms/12ms测试模式)
  if (debounce) clearNativeTimeout(debounce)
  debounce = scheduleNativeTimeout(() => broadcastReload(), reloadDebounceMs)
}
const watcher = watchFactory(rootReal, {                   // Chokidar文件监控
  ignoreInitial: true,
  awaitWriteFinish: { stabilityThreshold: 75, pollInterval: 10 },
  usePolling: testMode,
  ignored: [/(^|[/\\])\../, /(^|[/\\])node_modules([/\\]|$)/]
})
```

### 3.2 handleUpgrade WebSocket升级处理

```typescript
// 仅处理/__openclaw__/ws路径
// 手动触发handleUpgrade并发出connection事件
```

### 3.3 handleHttpRequest HTTP请求处理

```typescript
// 完整流程:
// 1. URL解析 → 验证非空
// 2. WebSocket路径检查 → 返回426或404
// 3. BasePath验证
// 4. HTTP方法验证(仅GET/HEAD)
// 5. 文件解析 → resolveFileWithinRoot()
// 6. 文件读取 → MIME检测
// 7. 热重载注入 → HTML文件注入脚本
// 8. 错误处理 → 500状态码

// MIME检测优先级:
// - .html/.htm → text/html
// - 其他 → detectMime({filePath})
```

### 3.4 close 资源清理

```typescript
// 1. 清理定时器(debounce)
// 2. 关闭文件监控(watcher.close())
// 3. 强制关闭所有WebSocket(ws.terminate())
// 4. 关闭WebSocket服务器(wss.close())
```

---

## 4. startCanvasHost

### 4.1 主流程

```typescript
// 1. 创建HTTP服务器
//    - WebSocket检测: 检查Upgrade头,不处理升级请求
//    - 路由链: A2UI请求 → Canvas请求 → 404

// 2. WebSocket升级处理
//    - handleUpgrade → 非Canvas WebSocket则destroy()

// 3. 端口绑定
//    - 端口0表示随机分配可用端口

// 4. 返回值
//    - port: 绑定端口
//    - rootDir: 根目录
//    - close: 关闭函数
```

---

## 5. 文件解析 (file-resolver.ts)

### 5.1 normalizeUrlPath

```typescript
// 1. decodeURIComponent() - 解码URL编码
// 2. path.posix.normalize() - POSIX风格路径标准化
// 3. 确保以/开头
```

### 5.2 resolveFileWithinRoot 安全检查流程

```typescript
// 1. 规范化URL路径
// 2. 移除前置斜杠
// 3. 检测".."路径遍历 → 直接返回null
// 4. 符号链接 → 返回null(禁止)
// 5. 目录 → 自动追加/index.html

// 文件查找策略:
// 1. 目录请求 → 尝试{rel}/index.html
// 2. 文件请求 → 直接尝试打开
// 3. 使用openFileWithinRoot()进行安全文件打开
```

---

## 6. A2UI处理 (a2ui.ts)

### 6.1 路径常量

```typescript
A2UI_PATH = "/__openclaw__/a2ui"       // A2UI内置UI路径
CANVAS_HOST_PATH = "/__openclaw__/canvas" // Canvas路径
CANVAS_WS_PATH = "/__openclaw__/ws"      // WebSocket路径
```

### 6.2 resolveA2uiRootReal 三级缓存

```typescript
// 1. cachedA2uiRootReal - 已解析路径缓存
// 2. resolvingA2uiRoot - 进行中的解析Promise(防竞态)
// 3. A2UI_ROOT_RETRY_NULL_AFTER_MS = 10s - null结果缓存期
```

### 6.3 injectCanvasLiveReload 热重载注入

```typescript
// 跨平台桥接:
// - iOS: webkit.messageHandlers
// - Android: 直接方法调用

// 全局API暴露:
// - OpenClaw.postMessage / sendUserAction
// - openclawPostMessage / openclawSendUserAction

// WebSocket客户端:
// - 连接/__openclaw__/ws
// - 接收"reload"消息执行location.reload()
// - 支持?oc_cap=查询参数传递能力信息
```

### 6.4 handleA2uiHttpRequest

```typescript
// 路由逻辑:
// 1. 检查A2UI_PATH前缀
// 2. 仅允许GET/HEAD
// 3. 解析A2UI资源根目录
// 4. 不存在 → 404 "A2UI assets not found"
// 5. 在A2UI目录下解析文件
// 6. 不存在 → 404 "not found"
// 7. 读取文件 → MIME检测 → 返回响应
// 8. HTML处理 → 额外注入热重载脚本
```

---

## 7. 架构总结

```
                    startCanvasHost()
                    ┌──────────────────┐
                    │ http.createServer│
                    │ ├── HTTP → handleHttpRequest
                    │ └── Upgrade → handleUpgrade
                    └────────┬─────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
  ┌───────────┐     ┌─────────────────┐    ┌──────────────┐
  │ A2UI路由   │     │ Canvas路由       │    │ WebSocket    │
  │ handleA2ui│     │ handler.handle.. │    │ 升级处理      │
  └───────────┘     └─────────────────┘    └──────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
  │ 文件解析     │  │ Chokidar监控 │  │ WebSocket广播│
  │ resolveFile │  │ (热重载)     │  │ reload消息   │
  └─────────────┘  └─────────────┘  └─────────────┘
```

---

## 8. 设计模式

| 模式 | 应用位置 | 说明 |
|------|---------|------|
| **适配器** | resolveDefaultWatchFactory | 适配ESM/CJS不同的chokidar导出 |
| **单例缓存** | resolveA2uiRootReal | Promise缓存防竞态 |
| **防抖** | scheduleReload | 避免文件变化时频繁重载 |
| **策略** | liveReload开关 | 可选的WebSocket/监控功能 |
| **安全优先** | openFileWithinRoot | 所有文件操作限制在根目录内 |
| **Result模式** | loadSqliteVecExtension | 返回{ok, ...}而非抛异常 |

---

## 9. 核心配置

| 配置 | 默认值 | 说明 |
|------|-------|------|
| CANVAS_HOST_PATH | /__openclaw__/canvas | Canvas路径 |
| CANVAS_WS_PATH | /__openclaw__/ws | WebSocket路径 |
| A2UI_PATH | /__openclaw__/a2ui | A2UI路径 |
| reloadDebounceMs | 75ms(生产)/12ms(测试) | 热重载防抖延迟 |
| writeStabilityThresholdMs | 75ms | 文件写入稳定等待 |
| writePollIntervalMs | 10ms | 轮询间隔 |
| A2UI_ROOT_RETRY_NULL_AFTER_MS | 10s | null结果缓存期 |