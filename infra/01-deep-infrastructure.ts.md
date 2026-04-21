# src/infra/ - 深层基础设施详细分析

## 1. 执行安全基础设施

### 1.1 执行审批系统 (`exec-approvals.ts`)

#### **核心方法签名：**

```typescript
// 执行审批请求处理
export async function resolveExecApprovals(
  agentId?: string, 
  overrides?: ExecApprovalsDefaultOverrides
): Promise<ExecApprovalsResolved>

// 判断是否需要执行审批
export function requiresExecApproval(params: {
  ask: ExecAsk;
  security: ExecSecurity;
  analysisOk: boolean;
  allowlistSatisfied: boolean;
  durableApprovalSatisfied?: boolean;
}): boolean

// 检查持久化审批
export function hasDurableExecApproval(params: {
  analysisOk: boolean;
  segmentAllowlistEntries: Array<ExecAllowlistEntry | null>;
  allowlist?: readonly ExecAllowlistEntry[];
  commandText?: string | null;
}): boolean
```

#### **多层验证机制：**

1. **安全级别检查**：支持 `deny` (拒绝)、`allowlist` (白名单)、`full` (完全) 三种安全模式
2. **询问策略**：支持 `off` (关闭)、`on-miss` (缺失时询问)、`always` (总是询问) 三种策略
3. **白名单匹配**：基于模式和参数模式的双重匹配机制
4. **持久化审批**：使用 SHA256 哈希的命令文本进行精确匹配
5. **环境变量过滤**：阻止危险的 PATH 和环境变量覆盖

详细的安全审批实现：

```typescript
export async function resolveExecApprovals(
    agentId?: string,
    overrides?: ExecApprovalsDefaultOverrides,
): Promise<ExecApprovalsResolved> {
    // 1. 加载默认配置
    const defaults = loadExecApprovalsDefaults();
    
    // 2. 加载通配符配置（适用于所有代理）
    const wildcard = agentId !== "*" ? loadExecApprovalsConfig("*") : null;
    
    // 3. 加载特定代理配置
    const specific = agentId ? loadExecApprovalsConfig(agentId) : null;
    
    // 4. 按优先级合并配置（defaults → wildcard → specific）
    const merged = mergeExecApprovalsConfig(defaults, wildcard, specific, overrides);
    
    // 5. 生成认证令牌（24字节随机）
    const authToken = crypto.randomBytes(24).toString("base64url");
    
    // 6. 持久化配置（原子写入，权限0o600）
    const configPath = getExecApprovalsConfigPath(agentId || "defaults");
    const tempPath = `${configPath}.tmp`;
    
    try {
        // 写入临时文件
        await fs.writeFile(tempPath, JSON.stringify(merged, null, 2), { mode: 0o600 });
        // 原子重命名
        await fs.rename(tempPath, configPath);
    } catch (error) {
        // 清理临时文件
        try {
            await fs.unlink(tempPath);
        } catch {}
        throw error;
    }
    
    return {
        ...merged,
        authToken,
    };
}
```

### 1.2 执行包装器信任计划 (`exec-wrapper-trust-plan.ts`)

#### **核心方法签名：**

```typescript
export function resolveExecWrapperTrustPlan(
  argv: string[],
  maxDepth = MAX_DISPATCH_WRAPPER_DEPTH,
): ExecWrapperTrustPlan
```

#### **包装器解析机制：**

1. **递归解析**：最大深度限制为 10 层，防止无限递归
2. **调度包装器检测**：识别并解析 dispatch 包装器调用
3. **Shell 多路复用器检测**：识别 bash、sh、zsh 等 shell 包装器
4. **策略阻止**：对不安全的包装器进行阻止和标记
5. **内联命令提取**：从 shell 包装器中提取实际的执行命令

详细的包装器解析：

```typescript
export function resolveExecWrapperTrustPlan(
    argv: string[],
    maxDepth = MAX_DISPATCH_WRAPPER_DEPTH,
): ExecWrapperTrustPlan {
    let currentArgv = argv;
    let depth = 0;
    const wrappers: Wrapper[] = [];
    
    while (depth < maxDepth) {
        depth++;
        
        // 检查调度包装器
        const dispatchWrapper = detectDispatchWrapper(currentArgv);
        if (dispatchWrapper) {
            wrappers.push(dispatchWrapper);
            currentArgv = dispatchWrapper.innerArgv;
            continue;
        }
        
        // 检查shell包装器
        const shellWrapper = detectShellWrapper(currentArgv);
        if (shellWrapper) {
            wrappers.push(shellWrapper);
            currentArgv = shellWrapper.innerArgv;
            continue;
        }
        
        // 没有更多包装器
        break;
    }
    
    return {
        wrappers,
        innerArgv: currentArgv,
        depth,
        usesWindowsExitCodeShim: wrappers.some(w => w.type === "dispatch"),
    };
}
```

### 1.3 审批转发系统 (`exec-approval-forwarder.ts`)

#### **核心方法签名：**

```typescript
export function createExecApprovalForwarder(
  deps?: ExecApprovalForwarderDeps,
): ExecApprovalForwarder

// 处理审批请求
async function handleRequested(request: TRequest): Promise<boolean>

// 处理审批决议
async function handleResolved(resolved: TResolved): Promise<void>
```

#### **转发机制：**

1. **多目标路由**：支持 session 模式和显式目标模式
2. **消息格式化**：构建结构化的审批请求和响应消息
3. **超时管理**：默认 30 分钟审批超时
4. **过滤器匹配**：基于 agent 和 session 的过滤器机制
5. **回退抑制**：防止重复转发和不必要的回退通知

详细的转发实现：

```typescript
export function createExecApprovalForwarder(
    deps: ExecApprovalForwarderDeps = {},
): ExecApprovalForwarder {
    const pendingByRequestId = new Map<string, PendingExecApproval>();
    
    return {
        forwardExecApproval: async (params) => {
            const requestId = params.requestId;
            
            // 检查重复请求
            if (pendingByRequestId.has(requestId)) {
                logDebug(`Duplicate exec approval request: ${requestId}`);
                return;
            }
            
            // 创建待处理审批记录
            const pending: PendingExecApproval = {
                requestId,
                agentId: params.agentId,
                targets: [],
                createdAt: Date.now(),
                timeoutMs: params.timeoutMs ?? DEFAULT_TIMEOUT_MS,
            };
            
            // 设置超时定时器
            const timeoutId = setTimeout(() => {
                const existing = pendingByRequestId.get(requestId);
                if (existing) {
                    pendingByRequestId.delete(requestId);
                    // 发送超时通知
                    void forwarder.forwardExecApproval({
                        ...params,
                        requestId: `${requestId}:expired`,
                        outcome: "denied",
                        reason: "Approval request expired",
                    });
                }
            }, pending.timeoutMs);
            
            pending.timeoutId = timeoutId;
            pendingByRequestId.set(requestId, pending);
            
            // 解析转发目标
            const targets = await resolveForwardTargets({
                sessionKey: params.sessionKey,
                forwardMode: params.forwardMode ?? "session",
                targets: params.targets,
            });
            
            // 批量并发投递
            await deliverToTargets({
                targets,
                buildPayload: (target) => ({
                    type: "exec-approval",
                    requestId,
                    agentId: params.agentId,
                    command: params.command,
                    workingDirectory: params.workingDirectory,
                    outcome: params.outcome,
                    reason: params.reason,
                    metadata: params.metadata,
                }),
                deliver: async ({ target, payload }) => {
                    await deps.deliver?.({ target, payload });
                    pending.targets.push(target);
                },
            });
        },
        
        close: () => {
            // 清理所有待处理审批
            for (const pending of pendingByRequestId.values()) {
                if (pending.timeoutId) {
                    clearTimeout(pending.timeoutId);
                }
            }
            pendingByRequestId.clear();
        },
    };
}
```

---

## 2. 网络基础设施安全防护

### 2.1 SSRF 防护系统 (`net/ssrf.ts`)

#### **核心方法签名：**

```typescript
// 解析固定主机名
export async function resolvePinnedHostnameWithPolicy(
  hostname: string,
  params?: { lookupFn?: LookupFn; policy?: SsrFPolicy },
): Promise<PinnedHostname>

// 创建固定调度器
export function createPinnedDispatcher(
  pinned: PinnedHostname,
  policy?: PinnedDispatcherPolicy,
  ssrfPolicy?: SsrFPolicy,
): Dispatcher

// 检查私有 IP 地址
export function isPrivateIpAddress(address: string, policy?: SsrFPolicy): boolean
```

#### **SSRF 多层防护机制：**

1. **主机名黑名单检查**：
  - 阻止 `localhost`、`metadata.google.internal` 等已知危险主机
  - 阻止 `.localhost`、`.local`、`.internal` 等域名后缀
2. **IP 地址分类检查**：
  - 阻止 RFC1918 私有地址范围（10.0.0.0/8、172.16.0.0/12、192.168.0.0/16）
  - 阻止 IPv6 私有地址范围（fc00::/7、fe80::/10）
  - 阻止特殊用途地址（127.0.0.0/8、169.254.0.0/16）
3. **DNS 解析双重验证**：
  - 预解析检查：在 DNS 查询前验证主机名
  - 后解析检查：验证 DNS 响应中的 IP 地址
4. **策略配置**：
  - `allowPrivateNetwork`: 允许私有网络访问
  - `hostnameAllowlist`: 主机名白名单
  - `dangerouslyAllowPrivateNetwork`: 危险模式允许所有私有网络

详细的SSRF防护实现：

```typescript
export function isPrivateIpAddress(address: string, policy?: SsrFPolicy): boolean {
    const allowPrivate = policy?.allowPrivateNetwork === true;
    
    // IPv4 私有地址检查
    if (isIPv4(address)) {
        const parts = address.split(".").map(Number);
        
        // RFC1918 私有地址范围
        if (parts[0] === 10) return !allowPrivate; // 10.0.0.0/8
        if (parts[0] === 172 && parts[1] >= 16 && parts[1] <= 31) return !allowPrivate; // 172.16.0.0/12
        if (parts[0] === 192 && parts[1] === 168) return !allowPrivate; // 192.168.0.0/16
        
        // 特殊用途地址
        if (parts[0] === 127) return !allowPrivate; // 127.0.0.0/8 (回环)
        if (parts[0] === 169 && parts[1] === 254) return !allowPrivate; // 169.254.0.0/16 (链路本地)
        
        return false;
    }
    
    // IPv6 私有地址检查
    if (isIPv6(address)) {
        const ipv6 = parseIPv6(address);
        
        // 唯一本地地址 (fc00::/7)
        if (ipv6[0] >= 0xfc00 && ipv6[0] <= 0xfdff) return !allowPrivate;
        
        // 链路本地地址 (fe80::/10)
        if (ipv6[0] >= 0xfe80 && ipv6[0] <= 0xfebf) return !allowPrivate;
        
        // 回环地址 (::1/128)
        if (address === "::1") return !allowPrivate;
        
        return false;
    }
    
    return false; // 不是有效的IP地址
}
```

### 2.2 运行时网络请求 (`net/runtime-fetch.ts`)

#### **核心方法签名：**

```typescript
// 使用运行时调度器的网络请求
export async function fetchWithRuntimeDispatcher(
  input: RequestInfo | URL,
  init?: DispatcherAwareRequestInit,
): Promise<Response>

// 检查是否为模拟的 fetch
export function isMockedFetch(fetchImpl: FetchLike | undefined): boolean
```

#### **安全特性：**

1. **FormData 规范化**：处理不同运行时的 FormData 兼容性
2. **请求初始化规范化**：自动处理 headers 和 body 的兼容性
3. **模拟检测**：识别测试环境中的模拟 fetch 实现

---

## 三、系统检测和跨平台实现

### 3.1 操作系统摘要 (`os-summary.ts`)

#### **核心方法签名：**

```typescript
export function resolveOsSummary(): OsSummary
```

#### **跨平台检测算法：**

1. **平台识别**：使用 `os.platform()` 识别操作系统类型
2. **架构检测**：使用 `os.arch()` 获取系统架构
3. **版本获取**：
  - macOS：使用 `sw_vers -productVersion` 获取精确版本
  - Windows/Linux：使用 `os.release()` 获取内核版本
4. **标签生成**：生成标准化的系统描述字符串

详细的系统检测：

```typescript
export function resolveOsSummary(): OsSummary {
    const platform = os.platform();
    const arch = os.arch();
    
    let version: string;
    let label: string;
    
    switch (platform) {
        case "darwin": {
            // macOS：使用sw_vers获取精确版本
            try {
                const { stdout } = execSync("sw_vers -productVersion", { encoding: "utf8" });
                version = stdout.trim();
            } catch {
                version = os.release();
            }
            label = `macOS ${version} (${arch})`;
            break;
        }
        case "linux": {
            version = os.release();
            
            // 尝试获取发行版信息
            try {
                const { stdout } = execSync("lsb_release -d -s", { encoding: "utf8" });
                const distro = stdout.trim();
                if (distro) {
                    label = `${distro} (${arch})`;
                } else {
                    label = `Linux ${version} (${arch})`;
                }
            } catch {
                label = `Linux ${version} (${arch})`;
            }
            break;
        }
        case "win32": {
            version = os.release();
            label = `Windows ${version} (${arch})`;
            break;
        }
        default:
            version = os.release();
            label = `${platform} ${version} (${arch})`;
    }
    
    return {
        platform,
        arch,
        version,
        label,
    };
}
```

### 3.2 系统存在检测 (`system-presence.ts`)

#### **核心方法签名：**

```typescript
// 更新系统存在信息
export function updateSystemPresence(payload: SystemPresencePayload): SystemPresenceUpdate

// 列出系统存在信息
export function listSystemPresence(): SystemPresence[]

// 插入/更新存在信息
export function upsertPresence(key: string, presence: Partial<SystemPresence>): void
```

#### **存在检测机制：**

1. **多属性识别**：支持主机名、IP、版本、平台、设备族、模型标识符
2. **TTL 管理**：5 分钟生存时间，防止过期信息
3. **LRU 清理**：最大 200 条目限制，基于时间戳的最近最少使用清理
4. **文本解析**：使用正则表达式解析存在信息文本格式

详细的系统存在管理：

```typescript
export function updateSystemPresence(payload: SystemPresencePayload): SystemPresenceUpdate {
    const now = Date.now();
    const key = payload.key ?? "default";
    
    // 解析存在文本
    const parsed = parseSystemPresenceText(payload.text);
    
    // 构建存在信息
    const presence: SystemPresence = {
        key,
        name: parsed.name,
        ip: parsed.ip,
        version: parsed.version,
        platform: parsed.platform,
        deviceFamily: parsed.deviceFamily,
        modelIdentifier: parsed.modelIdentifier,
        lastSeen: now,
        createdAt: now,
    };
    
    // 更新存在信息
    upsertPresence(key, presence);
    
    // TTL清理
    cleanupExpiredPresence(now);
    
    return {
        presence,
        changes: Object.keys(parsed).filter(k => parsed[k as keyof typeof parsed] !== undefined),
        isNew: false,
    };
}
```

### 3.3 可执行文件路径解析 (`executable-path.ts`)

#### **核心方法签名：**

```typescript
// 解析可执行文件路径
export function resolveExecutablePath(
  rawExecutable: string,
  options?: { cwd?: string; env?: NodeJS.ProcessEnv },
): string | undefined

// 检查是否为可执行文件
export function isExecutableFile(filePath: string): boolean
```

#### **跨平台路径解析：**

1. **Windows 特殊处理**：
  - PATHEXT 环境变量处理（.EXE、.CMD、.BAT、.COM）
  - 驱动器路径验证和修复
2. **Unix 权限检查**：使用 `fs.accessSync(X_OK)` 验证执行权限
3. **路径规范化**：处理 `~` 展开、相对路径解析、PATH 环境变量搜索

---

## 四、包管理和版本控制

### 4.1 NPM 注册表规范 (`npm-registry-spec.ts`)

#### **核心方法签名：**

```typescript
// 解析 NPM 规范
export function parseRegistryNpmSpec(rawSpec: string): ParsedRegistryNpmSpec | null

// 验证 NPM 规范
export function validateRegistryNpmSpec(rawSpec: string): string | null

// 检查预发布版本解析是否允许
export function isPrereleaseResolutionAllowed(params: {
  spec: ParsedRegistryNpmSpec;
  resolvedVersion?: string;
}): boolean
```

#### **安全规范验证：**

1. **严格格式检查**：只允许 `name` 或 `name@version` 格式
2. **协议阻止**：阻止 URL、git、file、alias 等非注册表协议
3. **名称验证**：支持有作用域和无作用域的包名格式
4. **版本控制**：精确版本和标签支持，阻止范围版本
5. **预发布保护**：防止意外安装预发布版本

详细的NPM规范验证：

```typescript
export function parseRegistryNpmSpec(rawSpec: string): ParsedRegistryNpmSpec | null {
    const spec = rawSpec.trim();
    
    // 基本格式验证
    if (!/^[@a-z0-9-]+(/[a-z0-9-]+)?(@[a-z0-9-.]+)?$/i.test(spec)) {
        return null;
    }
    
    // 解析包名和版本
    const atIndex = spec.lastIndexOf("@");
    
    if (atIndex === -1) {
        // 只有包名，没有版本
        return {
            name: spec,
            version: null,
            raw: spec,
        };
    }
    
    if (atIndex === 0) {
        // 以@开头，可能是作用域包
        const slashIndex = spec.indexOf("/");
        if (slashIndex === -1 || slashIndex >= atIndex) {
            return null; // 无效格式
        }
    }
    
    const name = spec.substring(0, atIndex);
    const version = spec.substring(atIndex + 1);
    
    // 版本格式验证
    if (!/^[a-z0-9.-]+$/i.test(version)) {
        return null;
    }
    
    return {
        name,
        version,
        raw: spec,
    };
}
```

### 4.2 语义版本比较 (`semver-compare.ts`)

#### **核心方法签名：**

```typescript
// 解析可比较的语义版本
export function parseComparableSemver(
  version: string | null | undefined,
  options?: { normalizeLegacyDotBeta?: boolean },
): ComparableSemver | null

// 比较语义版本
export function compareComparableSemver(
  a: ComparableSemver | null,
  b: ComparableSemver | null,
): number | null

// 比较预发布标识符
export function comparePrereleaseIdentifiers(a: string[] | null, b: string[] | null): number
```

#### **版本比较算法：**

1. **传统格式规范化**：处理 `.beta` 后缀转换为 `-beta` 标准格式
2. **数字比较**：主版本、次版本、补丁版本按数值比较
3. **预发布比较**：按标识符类型（数字/字符串）和字典序比较

详细的版本比较：

```typescript
export function compareComparableSemver(
    a: ComparableSemver | null,
    b: ComparableSemver | null,
): number | null {
    if (!a || !b) return null;
    
    // 主版本比较
    if (a.major !== b.major) return a.major - b.major;
    
    // 次版本比较
    if (a.minor !== b.minor) return a.minor - b.minor;
    
    // 补丁版本比较
    if (a.patch !== b.patch) return a.patch - b.patch;
    
    // 预发布版本比较
    if (a.prerelease !== b.prerelease) {
        if (!a.prerelease) return 1;  // a 是正式版本，b 是预发布版本
        if (!b.prerelease) return -1; // b 是正式版本，a 是预发布版本
        
        // 预发布标识符比较
        return comparePrereleaseIdentifiers(a.prerelease, b.prerelease);
    }
    
    // 构建元数据比较（字典序）
    if (a.build !== b.build) {
        return (a.build || "").localeCompare(b.build || "");
    }
    
    return 0; // 完全相等
}
```

### 4.3 包管理器检测 (`detect-package-manager.ts`)

#### **核心方法签名：**

```typescript
export async function detectPackageManager(root: string): Promise<DetectedPackageManager | null>
```

#### **检测策略：**

1. **package.json 分析**：检查 `packageManager` 字段
2. **锁文件检测**：
  - `pnpm-lock.yaml` → pnpm
  - `bun.lock`/`bun.lockb` → bun
  - `package-lock.json` → npm

详细的包管理器检测：

```typescript
export async function detectPackageManager(root: string): Promise<DetectedPackageManager | null> {
    // 检查 package.json 中的 packageManager 字段
    const packageJsonPath = path.join(root, "package.json");
    try {
        const packageJson = JSON.parse(await fs.readFile(packageJsonPath, "utf8"));
        if (packageJson.packageManager) {
            const [name, version] = packageJson.packageManager.split("@");
            if (name && version) {
                return { name, version };
            }
        }
    } catch {
        // package.json 不存在或格式错误，继续检查锁文件
    }
    
    // 检查锁文件
    const lockFiles = [
        { name: "pnpm", path: "pnpm-lock.yaml" },
        { name: "bun", path: "bun.lock" },
        { name: "bun", path: "bun.lockb" },
        { name: "npm", path: "package-lock.json" },
    ];
    
    for (const { name, lockPath } of lockFiles) {
        const fullPath = path.join(root, lockPath);
        try {
            await fs.access(fullPath);
            return { name, version: "*" }; // 无法确定具体版本
        } catch {
            continue;
        }
    }
    
    return null;
}
```

---

## 五、端口检测和进程管理

### 5.1 端口探针 (`ports-probe.ts`)

#### **核心方法签名：**

```typescript
export async function tryListenOnPort(params: {
  port: number;
  host?: string;
  exclusive?: boolean;
}): Promise<void>
```

#### **端口检测机制：**

1. **临时服务器创建**：创建临时 TCP 服务器测试端口可用性
2. **错误捕获**：捕获 `EADDRINUSE` 等端口占用错误
3. **资源清理**：确保测试后关闭服务器并释放资源

详细的端口检测：

```typescript
export async function tryListenOnPort(params: {
    port: number;
    host?: string;
    exclusive?: boolean,
}): Promise<void> {
    const server = net.createServer();
    
    try {
        // 尝试监听指定端口
        await new Promise<void>((resolve, reject) => {
            server.listen({
                port: params.port,
                host: params.host,
                exclusive: params.exclusive,
            }, (error?: Error) => {
                if (error) {
                    reject(error);
                } else {
                    resolve();
                }
            });
        });
        
        // 端口可用，立即关闭服务器
        await new Promise<void>((resolve) => {
            server.close(resolve);
        });
        
    } catch (error: any) {
        // 端口被占用
        if (error.code === "EADDRINUSE") {
            throw new Error(`Port ${params.port} is already in use`);
        }
        throw error;
    }
}
```

### 5.2 LSOF 命令解析 (`ports-lsof.ts`)

#### **核心方法签名：**

```typescript
export async function resolveLsofCommand(): Promise<string>
export function resolveLsofCommandSync(): string
```

#### **跨平台命令解析：**

1. **路径候选**：macOS 和 Linux 的不同标准路径
2. **权限验证**：使用 `access(X_OK)` 验证执行权限
3. **回退机制**：找不到时回退到通用的 `lsof` 命令

详细的LSOF命令解析：

```typescript
export function resolveLsofCommandSync(): string {
    // 标准路径候选
    const candidates = [
        "/usr/sbin/lsof",  // macOS 标准位置
        "/usr/bin/lsof",   // Linux 标准位置
        "lsof",            // 通用命令
    ];
    
    for (const candidate of candidates) {
        try {
            // 检查文件是否存在且可执行
            fs.accessSync(candidate, fs.constants.X_OK);
            return candidate;
        } catch {
            continue;
        }
    }
    
    // 回退到通用命令
    return "lsof";
}
```

### 5.3 进程重启 (`process-respawn.ts`)

#### **核心方法签名：**

```typescript
export function restartGatewayProcessWithFreshPid(): GatewayRespawnResult
```

#### **重启策略：**

1. **监督检测**：识别 launchd、systemd、schtasks 等监督环境
2. **平台差异化**：
  - Windows：需要 Scheduled Task 标记，避免孤立进程
  - Unix：支持分离式子进程重启
3. **环境变量控制**：通过 `OPENCLAW_NO_RESPAWN` 禁用重启

详细的进程重启：

```typescript
export function restartGatewayProcessWithFreshPid(): GatewayRespawnResult {
    // 检测监督环境
    const supervision = detectSupervision();
    
    // 平台特定的重启逻辑
    switch (process.platform) {
        case "win32":
            return restartWindowsGatewayProcessWithFreshPid(supervision);
            
        case "darwin":
        case "linux":
            return restartUnixGatewayProcessWithFreshPid(supervision);
            
        default:
            throw new Error(`Unsupported platform: ${process.platform}`);
    }
}
```

---

## 六、文件系统安全操作

### 6.1 路径防护 (`path-guards.ts`)

#### **核心方法签名：**

```typescript
// 检查路径是否在目录内
export function isPathInside(root: string, target: string): boolean

// 检查是否为路径错误
export function isNotFoundPathError(value: unknown): boolean

// 检查是否为符号链接打开错误
export function isSymlinkOpenError(value: unknown): boolean
```

#### **跨平台路径安全检查：**

1. **Windows 路径规范化**：处理 UNC 路径和 `) 前缀
2. **相对路径检测**：使用正则表达式检测 `../` 路径穿越
3. **错误分类**：区分文件不存在、符号链接循环等错误类型

详细的路径安全检查：

```typescript
export function isPathInside(root: string, target: string): boolean {
    const normalizedRoot = path.normalize(root);
    const normalizedTarget = path.normalize(target);
    
    // Windows特殊处理：处理UNC路径
    if (process.platform === "win32") {
        const rootUNC = normalizedRoot.startsWith("\\\\?\\");
        const targetUNC = normalizedTarget.startsWith("\\\\?\\");
        
        if (rootUNC && !targetUNC) {
            return false;
        }
        if (!rootUNC && targetUNC) {
            return false;
        }
    }
    
    // 相对路径检查
    const relative = path.relative(normalizedRoot, normalizedTarget);
    
    // 如果相对路径以..开头，说明目标在根目录之外
    return !relative.startsWith("..") && relative !== "..";
}
```

### 6.2 安全文件打开 (`safe-open-sync.ts`)

#### **核心方法签名：**

```typescript
export function openVerifiedFileSync(params: {
  filePath: string;
  resolvedPath?: string;
  rejectPathSymlink?: boolean;
  rejectHardlinks?: boolean;
  maxBytes?: number;
  allowedType?: SafeOpenSyncAllowedType;
  ioFs?: SafeOpenSyncFs;
}): SafeOpenSyncResult
```

#### **多层文件验证：**

1. **符号链接检测**：使用 `O_NOFOLLOW` 标志阻止符号链接
2. **硬链接检测**：通过 `nlink` 属性检测和阻止硬链接
3. **文件大小限制**：防止处理过大的文件
4. **类型验证**：确保文件类型符合预期（文件/目录）
5. **原子性验证**：打开前后文件身份一致性检查

详细的安全文件打开：

```typescript
export function openVerifiedFileSync(params: SafeOpenSyncParams): SafeOpenSyncResult {
    const { filePath, resolvedPath = filePath } = params;
    
    // 打开文件（阻止符号链接）
    const fd = ioFs.openSync(filePath, "r" | O_NOFOLLOW);
    
    try {
        // 获取文件状态
        const stat = ioFs.fstatSync(fd);
        
        // 检查文件类型
        if (params.allowedType === "file" && !stat.isFile()) {
            throw new Error(`Expected file but got ${stat.isDirectory() ? "directory" : "other"}`);
        }
        if (params.allowedType === "directory" && !stat.isDirectory()) {
            throw new Error(`Expected directory but got ${stat.isFile() ? "file" : "other"}`);
        }
        
        // 检查硬链接
        if (params.rejectHardlinks && stat.nlink > 1) {
            throw new Error("File has hard links");
        }
        
        // 检查文件大小
        if (params.maxBytes && stat.size > params.maxBytes) {
            throw new Error(`File too large: ${stat.size} bytes > ${params.maxBytes} bytes`);
        }
        
        // 验证文件身份（防止TOCTOU攻击）
        const identity = await ioFs.statSync(filePath);
        if (identity.ino !== stat.ino || identity.dev !== stat.dev) {
            throw new Error("File identity changed during open operation");
        }
        
        return {
            fd,
            stat,
            content: params.allowedType === "file" ? ioFs.readFileSync(fd, "utf8") : null,
        };
        
    } catch (error) {
        ioFs.closeSync(fd);
        throw error;
    }
}
```

### 6.3 硬链接防护 (`hardlink-guards.ts`)

#### **核心方法签名：**

```typescript
export async function assertNoHardlinkedFinalPath(params: {
  filePath: string;
  root: string;
  boundaryLabel: string;
  allowFinalHardlinkForUnlink?: boolean;
}): Promise<void>
```

#### **硬链接防护机制：**

1. **文件状态检查**：使用 `fs.stat` 获取文件详细信息
2. **链接计数检测**：`nlink > 1` 表示存在硬链接
3. **异常处理**：正确处理文件不存在的情况
4. **路径缩短**：将主目录路径显示为 `~` 提高可读性

详细的硬链接防护：

```typescript
export async function assertNoHardlinkedFinalPath(params: HardlinkGuardParams): Promise<void> {
    try {
        const stat = await fs.stat(params.filePath);
        
        // 检查硬链接计数
        if (stat.nlink > 1) {
            const shortenedHome = shortenHomePath(params.filePath);
            const shortenedRoot = shortenHomePath(params.root);
            
            throw new Error(
                `Hard link detected at ${shortenedHome} (nlink=${stat.nlink}) ` +
                `within ${params.boundaryLabel} boundary ${shortenedRoot}`
            );
        }
        
    } catch (error: any) {
        // 文件不存在是允许的
        if (error.code === "ENOENT") {
            return;
        }
        throw error;
    }
}
```

---

## 七、主机环境安全 (`host-env-security.ts`)

#### **核心方法签名：**

```typescript
// 规范化环境变量键
export function normalizeEnvVarKey(
  rawKey: string,
  options?: { portable?: boolean },
): string | null

// 检查危险的环境变量名
export function isDangerousHostEnvVarName(rawKey: string): boolean

// 清理主机执行环境
export function sanitizeHostExecEnvWithDiagnostics(params?: {
  baseEnv?: Record<string, string | undefined>;
  overrides?: Record<string, string> | null;
  blockPathOverrides?: boolean;
}): HostExecEnvSanitizationResult
```

#### **环境安全机制：**

1. **危险环境变量过滤**：
  - 阻止 `LD_PRELOAD`、`DYLD_INSERT_LIBRARIES` 等动态链接库注入
  - 阻止 `PATH`、`NODE_OPTIONS` 等关键环境变量修改
  - 阻止以危险前缀开头的变量（如 `LD_`、`DYLD_`）
2. **环境变量规范化**：
  - 严格的变量名格式验证（可移植 POSIX 格式）
  - Windows 兼容性处理（允许 `()` 字符）
  - 大小写规范化处理
3. **覆盖策略控制**：
  - 默认阻止 PATH 环境变量覆盖
  - 支持 shell 包装器的受控环境变量覆盖
  - 详细的拒绝诊断信息

详细的环境安全处理：

```typescript
export function sanitizeHostExecEnvWithDiagnostics(params?: SanitizeHostExecEnvParams): HostExecEnvSanitizationResult {
    const baseEnv = params?.baseEnv ?? process.env;
    const overrides = params?.overrides ?? {};
    const blockPathOverrides = params?.blockPathOverrides ?? true;
    
    const sanitized: Record<string, string> = {};
    const rejected: string[] = [];
    const warnings: string[] = [];
    
    // 处理基础环境
    for (const [key, value] of Object.entries(baseEnv)) {
        if (value === undefined) continue;
        
        const normalizedKey = normalizeEnvVarKey(key);
        if (!normalizedKey) {
            warnings.push(`Invalid environment variable key: ${key}`);
            continue;
        }
        
        if (isDangerousHostEnvVarName(normalizedKey)) {
            rejected.push(normalizedKey);
            continue;
        }
        
        // PATH 特殊处理
        if (blockPathOverrides && normalizedKey === "PATH") {
            if (isShellWrapperPathOverride(value)) {
                // 允许 shell 包装器的 PATH 覆盖
                sanitized[normalizedKey] = value;
            } else {
                rejected.push("PATH (blocked by policy)");
            }
            continue;
        }
        
        sanitized[normalizedKey] = value;
    }
    
    // 处理覆盖
    for (const [key, value] of Object.entries(overrides)) {
        const normalizedKey = normalizeEnvVarKey(key);
        if (!normalizedKey) {
            warnings.push(`Invalid override key: ${key}`);
            continue;
        }
        
        if (isDangerousHostEnvVarName(normalizedKey)) {
            rejected.push(normalizedKey);
            continue;
        }
        
        sanitized[normalizedKey] = value;
    }
    
    return {
        env: sanitized,
        rejected,
        warnings,
    };
}
```

---

## 八、错误处理和日志记录

整个基础设施采用一致的错误处理模式：

1. **结构化错误类型**：每个模块定义特定的错误类（如 `SsrFBlockedError`）
2. **错误代码分类**：使用 Node.js 错误代码进行精确的错误分类
3. **回退机制**：在主要功能失败时提供安全的回退选项
4. **日志记录**：使用子系统日志记录器进行详细的操作记录
5. **诊断信息**：提供详细的错误上下文和解决建议

## 总结

OpenClaw的基础设施和工具库展现了**企业级的系统安全设计理念**：

### 🔐 **多层安全防护**

- **执行安全**：从命令解析到审批的完整安全链
- **网络安全**：SSRF防护、私有网络隔离、危险主机阻止
- **文件安全**：路径防护、符号链接检测、硬链接阻止
- **环境安全**：危险变量过滤、PATH覆盖控制

### 🌍 **跨平台兼容性**

- **操作系统适配**：Windows、macOS、Linux的专门处理
- **架构检测**：自动识别系统架构和版本
- **路径处理**：跨平台的路径规范化和安全验证

### ⚡ **高性能实现**

- **缓存机制**：嵌入缓存、版本比较缓存、配置缓存
- **异步处理**：非阻塞的文件操作和网络请求
- **资源管理**：连接池、内存限制、超时控制

### 🛡️ **容错和恢复**

- **错误分类**：精确的错误类型和代码分类
- **回退机制**：主要功能失败时的安全回退
- **资源清理**：完善的资源释放和异常处理

这套基础设施为OpenClaw提供了**可靠、安全、高效**的系统运行基础，能够应对复杂的生产环境需求，体现了现代系统管理的最佳实践。