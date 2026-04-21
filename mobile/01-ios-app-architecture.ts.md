# apps/ios/ - iOS 移动应用详细分析

## 项目概述

OpenClaw iOS 应用是一个现代化的 SwiftUI 应用，提供了完整的网关管理、实时通信、推送通知和跨设备同步功能。应用采用最新的 iOS 技术栈，包括 SwiftUI、Observable 框架、实时活动和 Apple Watch 扩展。

---

## 1. 应用架构分析

### 1.1 主应用入口 (`OpenClawApp.swift`)

**方法签名:**
```swift
@main
struct OpenClawApp: App {
    @State private var appModel: NodeAppModel
    @State private var gatewayController: GatewayConnectionController
    @UIApplicationDelegateAdaptor(OpenClawAppDelegate.self) private var appDelegate
}
```

**核心功能:**
- 采用 SwiftUI 的现代应用架构，使用 `@main` 属性包装器
- 实现 UIApplicationDelegate 适配器模式处理推送通知和应用生命周期
- 使用 `@State` 管理应用级状态，遵循 Observable 设计模式
- 集成异常处理机制，捕获 NSException 并提供详细日志

**状态管理机制:**
- 使用 `@State` 和 `@Environment` 实现 SwiftUI 状态管理
- 通过 `OpenClawAppModelRegistry` 实现全局应用模型访问
- 支持场景阶段变化监听，自动处理前后台切换

详细的状态管理实现：
```swift
@main
struct OpenClawApp: App {
    // 应用级状态管理
    @State private var appModel: NodeAppModel
    @State private var gatewayController: GatewayConnectionController
    
    // UIApplicationDelegate 适配器
    @UIApplicationDelegateAdaptor(OpenClawAppDelegate.self) private var appDelegate
    
    // 环境注入
    @Environment(\.scenePhase) private var scenePhase
    @Environment(\.openURL) private var openURL
    
    init() {
        // 初始化应用模型
        let model = NodeAppModel()
        self._appModel = State(initialValue: model)
        self._gatewayController = State(initialValue: GatewayConnectionController())
        
        // 注册全局访问
        OpenClawAppModelRegistry.shared.register(model)
        
        // 设置异常处理
        NSSetUncaughtExceptionHandler { exception in
            logError("Uncaught exception: \(exception)")
        }
    }
}
```

### 1.2 根视图控制器 (`RootCanvas.swift`)

**方法签名:**
```swift
struct RootCanvas: View {
    @Environment(NodeAppModel.self) private var appModel
    @Environment(GatewayConnectionController.self) private var gatewayController
    @Environment(VoiceWakeManager.self) private var voiceWake
}
```

**核心功能:**
- 实现完整的网关状态管理 UI，支持连接/断开/错误状态显示
- 集成语音唤醒状态指示器和摄像头 HUD 覆盖层
- 实现智能待机模式，优化电池使用
- 支持实时活动 (Live Activity) 集成

**SwiftUI 状态管理:**
- 使用 `@Environment` 注入依赖，实现松耦合架构
- `@AppStorage` 实现用户偏好设置的持久化
- `@State` 管理局部 UI 状态，如弹窗和吐司通知

详细实现：
```swift
struct RootCanvas: View {
    // 环境注入
    @Environment(NodeAppModel.self) private var appModel
    @Environment(GatewayConnectionController.self) private var gatewayController
    @Environment(VoiceWakeManager.self) private var voiceWake
    
    // 用户偏好
    @AppStorage("showBetaFeatures") private var showBetaFeatures = false
    @AppStorage("lastSelectedGatewayId") private var lastSelectedGatewayId: String?
    
    // 局部状态
    @State private var showingSettings = false
    @State private var showingAddGateway = false
    @State private var connectionError: Error?
    
    var body: some View {
        NavigationStack {
            VStack {
                // 网关状态显示
                GatewayStatusHeader()
                
                // 主要内容区域
                switch gatewayController.connectionState {
                case .disconnected:
                    DisconnectedView()
                case .connecting:
                    ConnectingView()
                case .connected(let session):
                    ConnectedView(session: session)
                case .error(let error):
                    ErrorView(error: error)
                }
                
                // 底部控制栏
                ControlBar()
            }
            .navigationTitle("OpenClaw")
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    SettingsButton()
                }
            }
        }
        .onAppear {
            // 智能待机模式
            appModel.setStandbyMode(true)
        }
    }
}
```

---

## 2. 网关发现和连接管理

### 2.1 网关发现模型 (`GatewayDiscoveryModel.swift`)

**核心方法:**
```swift
@MainActor
@Observable
final class GatewayDiscoveryModel {
    func start()  // 启动网关发现
    func stop()   // 停止网关发现
    func setDebugLoggingEnabled(_ enabled: Bool)  // 启用调试日志
}
```

**发现算法实现:**
- 使用 Bonjour/mDNS 协议进行局域网服务发现
- 支持多域并发扫描，提高发现效率
- 实现 TXT 记录解析，获取网关元数据（TLS 配置、端口信息等）
- 支持 Tailscale 网络集成，实现跨网络发现

**状态管理:**
- 使用 `@Observable` 实现响应式状态更新
- 实现发现状态文本的动态更新
- 支持调试日志记录，便于故障排查

详细的发现算法：
```swift
@MainActor
@Observable
final class GatewayDiscoveryModel {
    // 发现状态
    private(set) var isDiscovering = false
    private(set) var discoveredGateways: [DiscoveredGateway] = []
    private(set) var discoveryStatusText = ""
    
    // Bonjour 服务发现
    private var netServiceBrowser: NetServiceBrowser?
    private var resolvingServices: [NetService] = []
    
    func start() {
        guard !isDiscovering else { return }
        
        isDiscovering = true
        discoveryStatusText = "Discovering gateways..."
        discoveredGateways.removeAll()
        
        // 创建 Bonjour 浏览器
        let browser = NetServiceBrowser()
        browser.delegate = self
        browser.includesPeerToPeer = true
        
        // 搜索多个域
        browser.searchForServices(ofType: "_openclaw._tcp", inDomain: "local.")
        browser.searchForServices(ofType: "_openclaw._tcp", inDomain: "")
        
        // Tailscale 集成
        if TSNetIsAvailable() {
            browser.searchForServices(ofType: "_openclaw._tcp", inDomain: "tailscale.")
        }
        
        self.netServiceBrowser = browser
    }
    
    func stop() {
        isDiscovering = false
        netServiceBrowser?.stop()
        netServiceBrowser = nil
        resolvingServices.removeAll()
    }
}

// Bonjour 委托实现
extension GatewayDiscoveryModel: NetServiceBrowserDelegate {
    func netServiceBrowser(_ browser: NetServiceBrowser, didFind service: NetService, moreComing: Bool) {
        logDebug("Found service: \(service.name) in domain: \(service.domain)")
        
        // 开始解析服务
        service.delegate = self
        resolvingServices.append(service)
        service.resolve(withTimeout: 5.0)
    }
    
    func netServiceBrowser(_ browser: NetServiceBrowser, didRemove service: NetService, moreComing: Bool) {
        // 服务消失，移除对应的网关
        discoveredGateways.removeAll { $0.service === service }
    }
}

// 服务解析委托
extension GatewayDiscoveryModel: NetServiceDelegate {
    func netServiceDidResolveAddress(_ sender: NetService) {
        // 解析 TXT 记录获取元数据
        let txtRecord = sender.txtRecordData()
        let attributes = NetService.dictionary(fromTXTRecord: txtRecord ?? Data())
        
        // 提取关键信息
        let tlsFingerprint = attributes["tlsfp"] as? String
        let port = Int(sender.port)
        let hostName = sender.hostName ?? ""
        
        // 创建发现的网关对象
        let gateway = DiscoveredGateway(
            service: sender,
            hostName: hostName,
            port: port,
            tlsFingerprint: tlsFingerprint,
            discoveryTime: Date()
        )
        
        // 添加到发现列表
        discoveredGateways.append(gateway)
        resolvingServices.removeAll { $0 === sender }
        
        updateDiscoveryStatus()
    }
}
```

### 2.2 网关连接控制器 (`GatewayConnectionController.swift`)

**关键方法:**
```swift
func connectWithDiagnostics(_ gateway: GatewayDiscoveryModel.DiscoveredGateway) async -> String?
func connectManual(host: String, port: Int, useTLS: Bool) async
func connectLastKnown() async
func acceptPendingTrustPrompt() async
```

**连接管理策略:**
- 实现 TLS 指纹验证机制，确保连接安全性
- 支持自动重连逻辑，基于指数退避算法
- 实现连接状态机，处理连接/断开/错误状态
- 支持手动和自动连接模式

**安全机制:**
- TLS 证书指纹固定 (Pinning) 防止中间人攻击
- 支持 TOFU (Trust On First Use) 安全模型
- 实现主机验证，防止 DNS 劫持
- 支持环回地址自动识别，本地连接免 TLS

详细的连接管理：
```swift
class GatewayConnectionController: ObservableObject {
    // 连接状态
    enum ConnectionState {
        case disconnected
        case connecting
        case connected(WebSocketSession)
        case error(Error)
    }
    
    @Published private(set) var connectionState: ConnectionState = .disconnected
    
    // TLS 指纹验证
    func connectWithDiagnostics(_ gateway: GatewayDiscoveryModel.DiscoveredGateway) async -> String? {
        // 构建连接诊断信息
        var diagnostics: [String] = []
        
        // 主机名解析
        let hostName = gateway.hostName
        let isLoopback = hostName == "localhost" || hostName == "127.0.0.1" || hostName == "::1"
        
        if isLoopback {
            diagnostics.append("Loopback address detected - TLS fingerprint verification skipped")
        }
        
        // TLS 指纹验证
        if let fingerprint = gateway.tlsFingerprint {
            do {
                let verified = try await verifyTLSFingerprint(host: hostName, port: gateway.port, expectedFingerprint: fingerprint)
                if !verified {
                    diagnostics.append("TLS fingerprint mismatch - connection may be intercepted")
                }
            } catch {
                diagnostics.append("TLS verification failed: \(error.localizedDescription)")
            }
        }
        
        // 执行连接
        do {
            try await connectToGateway(host: hostName, port: gateway.port, useTLS: !isLoopback)
            return diagnostics.isEmpty ? nil : diagnostics.joined(separator: "\n")
        } catch {
            connectionState = .error(error)
            return "Connection failed: \(error.localizedDescription)"
        }
    }
    
    // TLS 指纹验证
    private func verifyTLSFingerprint(host: String, port: Int, expectedFingerprint: String) async throws -> Bool {
        // 建立 TLS 连接并获取证书
        let connection = NWConnection(
            to: .hostPort(host: .init(host), port: .init(integerLiteral: UInt16(port))),
            using: .tls
        )
        
        return await withCheckedContinuation { continuation in
            connection.stateUpdateHandler = { state in
                switch state {
                case .ready:
                    // 获取对等证书
                    connection.getParameters { parameters in
                        if let tlsParameters = parameters as? NWProtocolTLS.Options {
                            // 提取证书指纹并验证
                            let actualFingerprint = extractTLSFingerprint(from: tlsParameters)
                            continuation.resume(returning: actualFingerprint == expectedFingerprint)
                        } else {
                            continuation.resume(returning: false)
                        }
                    }
                case .failed(let error):
                    continuation.resume(throwing: error)
                default:
                    break
                }
            }
            
            connection.start(queue: .global())
        }
    }
}
```

---

## 3. 推送通知和实时活动

### 3.1 推送注册管理器 (`PushRegistrationManager.swift`)

**核心方法:**
```swift
func makeGatewayRegistrationPayload(
    apnsTokenHex: String,
    topic: String,
    gatewayIdentity: PushRelayGatewayIdentity?) async throws -> String
```

**推送架构:**
- 支持直接推送和中继推送两种模式
- 实现设备令牌管理和刷新机制
- 集成 App Attest 安全验证，防止滥用
- 支持 App Store 收据验证，确保应用合法性

**错误处理:**
- 实现详细的错误分类和本地化描述
- 支持自动重试和回退机制
- 提供详细的调试信息和错误日志

详细的推送实现：
```swift
actor PushRegistrationManager {
    // 推送模式
    enum PushMode {
        case direct(APNSDirectConfig)
        case relay(PushRelayConfig)
    }
    
    func makeGatewayRegistrationPayload(
        apnsTokenHex: String,
        topic: String,
        gatewayIdentity: PushRelayGatewayIdentity?) async throws -> String {
        
        // App Attest 验证
        let attestData = try await performAppAttest()
        
        // App Store 收据验证
        let receiptData = try await fetchAppStoreReceipt()
        
        // 构建注册负载
        let payload = PushRegistrationPayload(
            apnsToken: apnsTokenHex,
            topic: topic,
            attestData: attestData,
            receiptData: receiptData,
            gatewayIdentity: gatewayIdentity,
            timestamp: Date()
        )
        
        // 序列化为 JSON
        let encoder = JSONEncoder()
        encoder.dateEncodingStrategy = .iso8601
        let data = try encoder.encode(payload)
        
        return String(data: data, encoding: .utf8)!
    }
    
    // App Attest 验证
    private func performAppAttest() async throws -> AppAttestData {
        guard DCAppAttestService.shared.isSupported else {
            throw PushError.appAttestNotSupported
        }
        
        // 生成密钥
        let keyId = try await DCAppAttestService.shared.generateKey()
        
        // 生成挑战
        let challenge = generateSecureChallenge()
        
        // 生成证明
        let attestation = try await DCAppAttestService.shared.attestKey(keyId, clientDataHash: challenge)
        
        return AppAttestData(
            keyId: keyId,
            challenge: challenge,
            attestation: attestation
        )
    }
}
```

### 3.2 实时活动管理器 (`LiveActivityManager.swift`)

**关键方法:**
```swift
func startActivity(agentName: String, sessionKey: String)
func handleConnecting()
func handleDisconnect()
func handleReconnect()
```

**实时活动集成:**
- 使用 iOS 16+ 的 ActivityKit 框架
- 实现连接状态的动态岛显示
- 支持活动生命周期管理，自动清理过期活动
- 实现重复活动检测和合并策略

实时活动实现：
```swift
@available(iOS 16.1, *)
final class LiveActivityManager {
    private var currentActivity: Activity<OpenClawAttributes>?
    
    func startActivity(agentName: String, sessionKey: String) {
        // 清理现有活动
        stopCurrentActivity()
        
        // 创建活动属性
        let attributes = OpenClawAttributes(agentName: agentName, sessionKey: sessionKey)
        let contentState = OpenClawAttributes.ContentState(status: .connecting)
        
        do {
            // 请求活动
            let activity = try Activity.request(
                attributes: attributes,
                contentState: contentState,
                pushType: nil // 不使用推送更新
            )
            
            self.currentActivity = activity
            logInfo("Started live activity for agent: \(agentName)")
            
        } catch {
            logError("Failed to start live activity: \(error)")
        }
    }
    
    func handleConnecting() {
        guard let activity = currentActivity else { return }
        
        let contentState = OpenClawAttributes.ContentState(status: .connecting)
        Task {
            await activity.update(using: contentState)
        }
    }
}
```

---

## 4. SwiftUI 状态管理机制

### 4.1 Observable 框架使用

**状态管理架构:**
- 使用 `@Observable` 实现现代化状态管理，替代旧的 `ObservableObject`
- 实现细粒度状态监听，减少不必要的 UI 更新
- 支持跨组件状态共享，通过 `@Environment` 注入

**性能优化:**
- 实现状态变更的批量处理，减少渲染次数
- 使用 `@ObservationIgnored` 排除不需要观察的属性
- 支持异步状态更新，避免主线程阻塞

详细的状态管理：
```swift
// 现代 Observable 实现
@Observable
class NodeAppModel {
    // 被观察的属性
    var selectedGateway: GatewayDiscoveryModel.DiscoveredGateway?
    var isVoiceWakeEnabled = false
    var debugLoggingEnabled = false
    
    // 不被观察的属性
    @ObservationIgnored private var cleanupTasks: [() -> Void] = []
    
    // 派生状态
    var hasSelectedGateway: Bool {
        selectedGateway != nil
    }
    
    // 异步状态更新
    func updateGateway(_ gateway: GatewayDiscoveryModel.DiscoveredGateway?) async {
        // 异步操作不会触发观察
        await performAsyncUpdate()
        
        // 同步赋值会触发观察
        self.selectedGateway = gateway
    }
}

// 环境注入
struct ContentView: View {
    @Environment(NodeAppModel.self) private var appModel
    
    var body: some View {
        VStack {
            if appModel.hasSelectedGateway {
                GatewayStatusView()
            } else {
                GatewaySelectionView()
            }
        }
        .onChange(of: appModel.selectedGateway) { oldValue, newValue in
            // 响应状态变化
            handleGatewayChange(from: oldValue, to: newValue)
        }
    }
}
```

### 4.2 数据流管理

**单向数据流:**
- 采用单向数据流架构，确保状态变更可预测
- 实现状态派生机制，自动计算派生状态
- 支持状态持久化，通过 `@AppStorage` 实现

**状态同步:**
- 实现跨设备状态同步，支持 iCloud 集成
- 支持后台状态恢复，确保用户体验连续性
- 实现状态冲突解决机制，处理并发更新

---

## 5. Apple Watch 扩展

### 5.1 Watch 应用架构 (`OpenClawWatchApp.swift`)

**核心功能:**
- 实现独立 Watch 应用，支持离线操作
- 集成 WatchConnectivity 框架，实现与 iPhone 通信
- 支持快捷回复和执行审批功能
- 实现消息收件箱和状态管理

**通信协议:**
- 使用 `WatchConnectivityTransport` 实现可靠消息传输
- 支持消息队列和重试机制
- 实现设备状态同步和可达性检测

详细的Watch架构：
```swift
@main
struct OpenClawWatchApp: App {
    @WKExtensionDelegateAdaptor(ExtensionDelegate.self) var extensionDelegate
    
    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(WatchAppModel())
                .environment(WatchConnectivityService())
        }
    }
}

// Watch 应用模型
@Observable
class WatchAppModel {
    var messages: [WatchMessage] = []
    var connectionStatus: ConnectionStatus = .disconnected
    var pendingApprovals: [ExecApprovalRequest] = []
    
    // WatchConnectivity 集成
    func sendMessage<T: Codable>(_ message: T) async throws {
        guard WCSession.default.isReachable else {
            throw WatchError.notReachable
        }
        
        let data = try JSONEncoder().encode(message)
        try await WCSession.default.sendMessageData(data)
    }
}
```

### 5.2 Watch 消息服务 (`WatchMessagingService.swift`)

**关键方法:**
```swift
func sendNotification(id: String, params: OpenClawWatchNotifyParams) async throws -> WatchNotificationSendResult
func sendExecApprovalPrompt(_ message: OpenClawWatchExecApprovalPromptMessage) async throws -> WatchNotificationSendResult
func syncExecApprovalSnapshot(_ message: OpenClawWatchExecApprovalSnapshotMessage) async throws -> WatchNotificationSendResult
```

**消息处理:**
- 实现消息编码和解码，支持多种消息类型
- 支持消息优先级和送达确认
- 实现错误处理和重试机制

---

## 6. 原生桥接和 WebView 通信

### 6.1 WebView 控制器 (`ScreenWebView.swift`)

**桥接架构:**
- 使用 `WKWebView` 实现原生与 Web 内容的无缝集成
- 实现自定义消息处理器，支持双向通信
- 支持 deep link 拦截和处理
- 实现导航策略控制，确保安全性

**JavaScript 桥接:**
```swift
private final class CanvasA2UIActionMessageHandler: NSObject, WKScriptMessageHandler {
    static let messageName = "openclawCanvasA2UIAction"
    
    func userContentController(_: WKUserContentController, didReceive message: WKScriptMessage) {
        guard message.name == Self.messageName,
              let body = message.body as? String else {
            return
        }
        
        Task {
            await handleA2UIAction(body)
        }
    }
    
    private func handleA2UIAction(_ action: String) async {
        do {
            // 解析 JSON 动作
            let data = action.data(using: .utf8)!
            let a2uiAction = try JSONDecoder().decode(A2UIAction.self, from: data)
            
            // 处理不同类型的动作
            switch a2uiAction.type {
            case "send-message":
                await handleSendMessage(a2uiAction.payload)
            case "exec-command":
                await handleExecCommand(a2uiAction.payload)
            case "update-status":
                await handleUpdateStatus(a2uiAction.payload)
            }
        } catch {
            logError("Failed to handle A2UI action: \(error)")
        }
    }
}
```

**安全机制:**
- 实现 URL 验证，确保只加载可信内容
- 支持内容安全策略 (CSP) 配置
- 实现跨域请求控制和验证

---

## 7. 语音唤醒和音频处理

### 7.1 语音唤醒管理器 (`VoiceWakeManager.swift`)

**核心方法:**
```swift
func setEnabled(_ enabled: Bool)
func setSuppressedByTalk(_ suppressed: Bool)
func configure(onCommand: @escaping @Sendable (String) async -> Void)
```

**音频处理架构:**
- 使用 `AVAudioEngine` 实现实时音频处理
- 集成 `SFSpeechRecognizer` 实现语音识别
- 支持自定义唤醒词配置
- 实现音频缓冲区管理和优化

**性能优化:**
- 使用音频缓冲区队列，避免音频丢失
- 实现智能降噪和回声消除
- 支持后台音频处理，优化电池使用

详细的语音处理：
```swift
@Observable
class VoiceWakeManager {
    private let audioEngine = AVAudioEngine()
    private let speechRecognizer = SFSpeechRecognizer(locale: Locale(identifier: "en-US"))!
    private var recognitionRequest: SFSpeechAudioBufferRecognitionRequest?
    private var recognitionTask: SFSpeechRecognitionTask?
    
    func configure(onCommand: @escaping @Sendable (String) async -> Void) {
        // 配置音频会话
        let audioSession = AVAudioSession.sharedInstance()
        do {
            try audioSession.setCategory(.record, mode: .measurement, options: .duckOthers)
            try audioSession.setActive(true, options: .notifyOthersOnDeactivation)
        } catch {
            logError("Failed to configure audio session: \(error)")
            return
        }
        
        // 配置音频引擎
        let inputNode = audioEngine.inputNode
        let recordingFormat = inputNode.outputFormat(forBus: 0)
        
        // 安装 tap 处理音频输入
        inputNode.installTap(onBus: 0, bufferSize: 1024, format: recordingFormat) { buffer, _ in
            self.recognitionRequest?.append(buffer)
        }
        
        // 创建识别请求
        recognitionRequest = SFSpeechAudioBufferRecognitionRequest()
        recognitionRequest?.shouldReportPartialResults = true
        recognitionRequest?.requiresOnDeviceRecognition = true // 设备端识别，保护隐私
        
        // 启动识别任务
        recognitionTask = speechRecognizer.recognitionTask(with: recognitionRequest!) { result, error in
            guard let result = result else {
                if let error = error {
                    logError("Speech recognition error: \(error)")
                }
                return
            }
            
            // 处理识别结果
            let transcribedText = result.bestTranscription.formattedString
            
            // 检查唤醒词
            if self.containsWakeWord(in: transcribedText) {
                Task {
                    await onCommand(transcribedText)
                }
            }
        }
        
        // 启动音频引擎
        do {
            try audioEngine.start()
            logInfo("Voice wake manager started successfully")
        } catch {
            logError("Failed to start audio engine: \(error)")
        }
    }
    
    private func containsWakeWord(in text: String) -> Bool {
        // 可配置的唤醒词检测
        let wakeWords = UserDefaults.standard.stringArray(forKey: "voiceWakeWords") ?? ["Hey OpenClaw"]
        
        for wakeWord in wakeWords {
            if text.lowercased().contains(wakeWord.lowercased()) {
                return true
            }
        }
        return false
    }
}
```

---

## 8. 错误处理和容错机制

### 8.1 综合错误处理策略

**错误分类:**
- 网络错误：连接失败、超时、TLS 验证失败
- 权限错误：摄像头、麦克风、位置等权限拒绝
- 系统错误：内存不足、存储空间不足、设备不支持

**容错机制:**
- 实现指数退避重试策略
- 支持优雅降级，确保核心功能可用
- 提供详细的错误信息和用户指导
- 实现错误日志收集和分析

详细的错误处理：
```swift
// 统一的错误处理
enum OpenClawError: LocalizedError {
    case networkError(underlying: Error)
    case connectionTimeout
    case tlsVerificationFailed
    case permissionDenied(feature: String)
    case deviceNotSupported
    case insufficientStorage
    
    var errorDescription: String? {
        switch self {
        case .networkError(let underlying):
            return "Network error: \(underlying.localizedDescription)"
        case .connectionTimeout:
            return "Connection timed out. Please check your network and try again."
        case .tlsVerificationFailed:
            return "TLS verification failed. The connection may be insecure."
        case .permissionDenied(let feature):
            return "Permission denied for \(feature). Please enable it in Settings."
        case .deviceNotSupported:
            return "This feature is not supported on your device."
        case .insufficientStorage:
            return "Insufficient storage space. Please free up some space and try again."
        }
    }
    
    var recoverySuggestion: String? {
        switch self {
        case .networkError:
            return "Check your internet connection and try again."
        case .connectionTimeout:
            return "Wait a moment and try reconnecting."
        case .tlsVerificationFailed:
            return "Verify the gateway configuration or contact support."
        case .permissionDenied:
            return "Go to Settings > OpenClaw and enable the required permissions."
        case .deviceNotSupported:
            return "Update to the latest iOS version or use a different device."
        case .insufficientStorage:
            return "Delete unused apps or files to free up space."
        }
    }
}

// 错误恢复策略
class ErrorRecoveryManager {
    func handleError(_ error: Error, context: ErrorContext) -> ErrorRecoveryAction {
        // 指数退避重试
        if let retryableError = error as? RetryableError {
            let delay = calculateRetryDelay(attempt: context.attempt)
            return .retryAfter(delay)
        }
        
        // 优雅降级
        if let degradableError = error as? DegradableError {
            return .degradeTo(degradationLevel: degradableError.degradationLevel)
        }
        
        // 用户指导
        return .showUserGuidance(guidance: error.localizedDescription)
    }
    
    private func calculateRetryDelay(attempt: Int) -> TimeInterval {
        // 指数退避：2^attempt 秒，最大 60 秒
        return min(pow(2.0, Double(attempt)), 60.0)
    }
}
```

### 8.2 连接恢复策略

**自动重连:**
- 支持多种触发条件的自动重连
- 实现连接状态监控和健康检查
- 支持后台唤醒和网络变化监听
- 提供手动重连和快速设置选项

连接恢复实现：
```swift
class ConnectionRecoveryManager {
    private var reconnectAttempts = 0
    private var reconnectTimer: Timer?
    private let maxReconnectAttempts = 5
    
    func startAutoReconnect() {
        stopAutoReconnect() // 清理之前的重连
        reconnectAttempts = 0
        
        // 网络状态监听
        NotificationCenter.default.addObserver(
            self,
            selector: #selector(networkStatusChanged),
            name: .networkStatusChanged,
            object: nil
        )
        
        // 应用状态监听
        NotificationCenter.default.addObserver(
            self,
            selector: #selector(applicationDidBecomeActive),
            name: UIApplication.didBecomeActiveNotification,
            object: nil
        )
        
        // 开始重连流程
        attemptReconnect()
    }
    
    private func attemptReconnect() {
        guard reconnectAttempts < maxReconnectAttempts else {
            logInfo("Max reconnection attempts reached, giving up")
            return
        }
        
        reconnectAttempts += 1
        let delay = calculateReconnectDelay(attempt: reconnectAttempts)
        
        logInfo("Attempting reconnection \(reconnectAttempts)/\(maxReconnectAttempts) after \(delay)s delay")
        
        reconnectTimer = Timer.scheduledTimer(withTimeInterval: delay, repeats: false) { _ in
            Task {
                await self.performReconnect()
            }
        }
    }
    
    private func calculateReconnectDelay(attempt: Int) -> TimeInterval {
        // 指数退避：1, 2, 4, 8, 16 秒
        return min(pow(2.0, Double(attempt - 1)), 16.0)
    }
}
```

---

## 9. 性能优化和内存管理

### 9.1 内存优化策略

**内存管理:**
- 使用弱引用避免循环引用
- 实现资源及时释放和清理
- 支持图片和音频资源的缓存管理
- 实现内存警告处理和优化

### 9.2 电池优化

**节能策略:**
- 实现智能待机模式，减少后台活动
- 支持定位服务的智能管理
- 优化网络请求频率和时机
- 实现后台任务的有效管理

电池优化实现：
```swift
class BatteryOptimizationManager {
    private var isLowPowerMode = false
    
    init() {
        // 监听低电量模式
        NotificationCenter.default.addObserver(
            self,
            selector: #selector(powerStateChanged),
            name: NSNotification.Name.NSProcessInfoPowerStateDidChange,
            object: nil
        )
        
        updatePowerState()
    }
    
    func optimizeForBatteryLevel() {
        let batteryLevel = UIDevice.current.batteryLevel
        
        if batteryLevel < 0.2 { // 低于 20%
            enableAggressivePowerSaving()
        } else if batteryLevel < 0.5 { // 低于 50%
            enableModeratePowerSaving()
        } else {
            disablePowerSaving()
        }
    }
    
    private func enableAggressivePowerSaving() {
        // 激进的省电模式
        VoiceWakeManager.shared.setEnabled(false) // 关闭语音唤醒
        LocationManager.shared.setAccuracy(.reduced) // 降低定位精度
        NetworkManager.shared.setBatchSize(10) // 减少网络请求批次
        BackgroundTaskManager.shared.setMaxConcurrentTasks(1) // 限制后台任务
    }
}
```

---

## 总结

OpenClaw iOS 应用展现了现代化的 SwiftUI 架构设计，通过精细的状态管理、安全的网络通信、智能的错误处理和优化的性能表现，为用户提供了稳定可靠的移动体验。应用的核心优势包括：

1. **现代化架构**：采用 SwiftUI 和 Observable 框架，实现响应式 UI 更新
2. **安全连接**：实现 TLS 指纹验证和多层次安全机制
3. **智能发现**：支持 Bonjour、Tailscale 等多种发现方式
4. **无缝集成**：与 Apple Watch、推送通知、实时活动深度集成
5. **优化性能**：通过内存管理、电池优化等策略确保高效运行

整个应用体现了高水准的 iOS 开发实践，为用户提供了安全、稳定、高效的移动网关管理体验。