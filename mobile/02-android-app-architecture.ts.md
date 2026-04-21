# apps/android/ - Android 移动应用详细分析

## 项目概述

OpenClaw Android 应用是一个现代化的 Kotlin 应用，采用 Jetpack Compose 和 Material Design 3 构建，提供了完整的网关管理、实时通信、相机 HUD、推送通知和语音处理功能。应用充分利用 Kotlin 协程和 Flow 实现响应式编程架构。

---

## 1. 应用架构分析

### 1.1 MainActivity.kt - 主活动核心

**方法签名:**
```kotlin
class MainActivity : ComponentActivity() {
    // 方法签名：初始化UI和生命周期管理
    override fun onCreate(savedInstanceState: Bundle?)
    
    // 方法签名：处理前台/后台切换
    override fun onStart() / override fun onStop()
    
    // 方法签名：处理新的Intent（主要用于语音助手启动）
    override fun onNewIntent(intent: android.content.Intent)
    
    // 方法签名：处理助手启动请求
    private fun handleAssistantIntent(intent: android.content.Intent?)
}
```

**核心功能说明**：
- 使用Jetpack Compose构建UI，集成Material Design 3
- 通过`lifecycleScope`管理协程生命周期
- 实现权限请求机制`PermissionRequester`
- 支持屏幕常亮功能（`FLAG_KEEP_SCREEN_ON`）
- 处理运行时初始化和节点服务启动

详细的生命周期管理：
```kotlin
class MainActivity : ComponentActivity() {
    private val viewModel: MainViewModel by viewModels()
    private lateinit var permissionRequester: PermissionRequester
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // 设置屏幕常亮（用于相机HUD模式）
        window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
        
        // 初始化权限请求器
        permissionRequester = PermissionRequester(this)
        
        // 设置Compose内容
        setContent {
            OpenClawTheme {
                // 权限检查
                val hasPermissions by permissionRequester.hasPermissions.collectAsState()
                
                if (hasPermissions) {
                    MainScreen()
                } else {
                    PermissionScreen(
                        onPermissionsGranted = {
                            permissionRequester.requestPermissions()
                        }
                    )
                }
            }
        }
        
        // 处理启动Intent
        handleAssistantIntent(intent)
    }
    
    override fun onNewIntent(intent: Intent?) {
        super.onNewIntent(intent)
        handleAssistantIntent(intent)
    }
    
    private fun handleAssistantIntent(intent: Intent?) {
        when (intent?.action) {
            "android.intent.action.VOICE_COMMAND" -> {
                // 语音助手启动
                lifecycleScope.launch {
                    viewModel.startVoiceSession()
                }
            }
            "com.openclaw.action.ASSISTANT" -> {
                // 自定义助手动作
                val command = intent.getStringExtra("command")
                lifecycleScope.launch {
                    viewModel.handleAssistantCommand(command)
                }
            }
        }
    }
}
```

### 1.2 MainViewModel.kt - MVVM架构核心

**方法签名:**
```kotlin
class MainViewModel(app: Application) : AndroidViewModel(app) {
    // 方法签名：运行时状态管理
    private fun ensureRuntime(): NodeRuntime
    
    // 方法签名：通用运行时状态流构建
    private fun <T> runtimeState(initial: T, selector: (NodeRuntime) -> StateFlow<T>): StateFlow<T>
    
    // 方法签名：UI生命周期绑定
    fun attachRuntimeUi(owner: LifecycleOwner, permissionRequester: PermissionRequester)
    
    // 方法签名：网关连接管理
    fun connect(endpoint: GatewayEndpoint, token: String?, bootstrapToken: String?, password: String?)
}
```

**Kotlin协程和Flow使用**：
- 使用`StateFlow`实现响应式状态管理
- 通过`flatMapLatest`实现运行时状态转换
- 使用`SharingStarted.Eagerly`优化状态共享
- 实现生命周期感知的协程作用域

详细的状态管理实现：
```kotlin
class MainViewModel(app: Application) : AndroidViewModel(app) {
    // 运行时状态流
    private val runtimeFlow = flow { emit(ensureRuntime()) }
        .shareIn(viewModelScope, SharingStarted.Eagerly, replay = 1)
    
    // 网关连接状态
    val connectionState: StateFlow<ConnectionState> = runtimeFlow
        .flatMapLatest { runtime -> 
            runtime.gatewayConnectionController.connectionState
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.Eagerly,
            initialValue = ConnectionState.Disconnected
        )
    
    // 发现网关列表
    val discoveredGateways: StateFlow<List<DiscoveredGateway>> = runtimeFlow
        .flatMapLatest { runtime ->
            runtime.gatewayDiscoveryModel.discoveredGateways
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.Eagerly,
            initialValue = emptyList()
        )
    
    // 语音唤醒状态
    val voiceWakeState: StateFlow<VoiceWakeState> = runtimeFlow
        .flatMapLatest { runtime ->
            runtime.voiceWakeManager.state
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.Eagerly,
            initialValue = VoiceWakeState.Disabled
        )
    
    // 生命周期绑定
    fun attachRuntimeUi(owner: LifecycleOwner, permissionRequester: PermissionRequester) {
        viewModelScope.launch {
            val runtime = ensureRuntime()
            
            // 绑定UI生命周期
            runtime.uiLifecycle.attach(owner)
            
            // 绑定权限请求器
            runtime.permissionRequester = permissionRequester
            
            // 启动必要的服务
            runtime.startServices()
        }
    }
    
    // 网关连接
    fun connect(endpoint: GatewayEndpoint, token: String?, bootstrapToken: String?, password: String?) {
        viewModelScope.launch {
            try {
                val runtime = ensureRuntime()
                runtime.gatewayConnectionController.connect(endpoint, token, bootstrapToken, password)
            } catch (e: Exception) {
                logError("Failed to connect to gateway", e)
            }
        }
    }
}
```

---

## 2. 网关发现与配对算法

### 2.1 GatewayDiscovery.kt - 多协议网关发现

**方法签名:**
```kotlin
class GatewayDiscovery(context: Context, scope: CoroutineScope) {
    // 方法签名：本地Bonjour/mDNS服务发现
    private fun startLocalDiscovery()
    
    // 方法签名：单播DNS发现（广域网）
    private fun startUnicastDiscovery(domain: String)
    
    // 方法签名：服务解析与端点构建
    private fun resolve(serviceInfo: NsdServiceInfo)
    
    // 方法签名：DNS记录查询与处理
    private suspend fun refreshUnicast(domain: String)
    
    // 方法签名：网络偏好设置（优先VPN）
    private fun preferredDnsNetwork(): android.net.Network?
}
```

**算法详细说明**：
- **本地发现**：使用Android NsdManager实现mDNS/Bonjour服务发现
- **广域发现**：通过DNS SRV记录查询实现跨网络发现
- **网络优先级**：优先使用VPN网络（如Tailscale），回退到活动网络
- **服务类型**：`_openclaw-gw._tcp.`标准服务类型
- **稳定ID生成**：基于服务名和域名的哈希算法

**错误处理和容错机制**：
- 使用try-catch包裹所有网络操作
- 实现指数退避重试机制
- 支持多种DNS解析器（系统DNS和直连DNS）
- 网络变化自动重连

详细的发现算法实现：
```kotlin
class GatewayDiscovery(context: Context, scope: CoroutineScope) {
    private val nsdManager = context.getSystemService(Context.NSD_SERVICE) as NsdManager
    private val _discoveredGateways = MutableStateFlow<List<DiscoveredGateway>>(emptyList())
    val discoveredGateways: StateFlow<List<DiscoveredGateway>> = _discoveredGateways
    
    private val discoveryListeners = mutableListOf<NsdManager.DiscoveryListener>()
    private val resolveListeners = mutableMapOf<NsdServiceInfo, NsdManager.ResolveListener>()
    
    init {
        // 启动本地发现
        startLocalDiscovery()
        
        // 启动广域发现
        startUnicastDiscovery("openclaw.local")
        startUnicastDiscovery("tailscale.openclaw.local")
    }
    
    private fun startLocalDiscovery() {
        val listener = object : NsdManager.DiscoveryListener {
            override fun onDiscoveryStarted(serviceType: String) {
                logInfo("Gateway discovery started for $serviceType")
            }
            
            override fun onServiceFound(serviceInfo: NsdServiceInfo) {
                logInfo("Found gateway service: ${serviceInfo.serviceName}")
                // 解析服务
                resolve(serviceInfo)
            }
            
            override fun onServiceLost(serviceInfo: NsdServiceInfo) {
                logInfo("Lost gateway service: ${serviceInfo.serviceName}")
                // 从发现列表中移除
                _discoveredGateways.update { gateways ->
                    gateways.filter { it.serviceName != serviceInfo.serviceName }
                }
            }
            
            override fun onDiscoveryStopped(serviceType: String) {
                logInfo("Gateway discovery stopped")
            }
            
            override fun onStartDiscoveryFailed(serviceType: String, errorCode: Int) {
                logError("Discovery start failed: $errorCode")
            }
            
            override fun onStopDiscoveryFailed(serviceType: String, errorCode: Int) {
                logError("Discovery stop failed: $errorCode")
            }
        }
        
        discoveryListeners.add(listener)
        nsdManager.discoverServices("_openclaw-gw._tcp.", NsdManager.PROTOCOL_DNS_SD, listener)
    }
    
    private fun startUnicastDiscovery(domain: String) {
        scope.launch {
            try {
                // 使用首选网络（VPN优先）
                val network = preferredDnsNetwork()
                
                // DNS SRV记录查询
                val srvRecords = queryDnsSrvRecords("_openclaw-gw._tcp.$domain", network)
                
                for (srvRecord in srvRecords) {
                    try {
                        val gateway = resolveSrvRecord(srvRecord, network)
                        if (gateway != null) {
                            _discoveredGateways.update { gateways ->
                                (gateways + gateway).distinctBy { it.id }
                            }
                        }
                    } catch (e: Exception) {
                        logError("Failed to resolve SRV record: ${srvRecord.target}", e)
                    }
                }
            } catch (e: Exception) {
                logError("Unicast discovery failed for domain: $domain", e)
            }
        }
    }
    
    private fun resolve(serviceInfo: NsdServiceInfo) {
        val listener = object : NsdManager.ResolveListener {
            override fun onServiceResolved(serviceInfo: NsdServiceInfo) {
                logInfo("Service resolved: ${serviceInfo.serviceName} at ${serviceInfo.host}:${serviceInfo.port}")
                
                // 提取TXT记录信息
                val txtRecord = serviceInfo.attributes
                val tlsFingerprint = txtRecord["tlsfp"]
                val version = txtRecord["version"]
                
                // 构建发现的网关
                val gateway = DiscoveredGateway(
                    id = generateStableId(serviceInfo.serviceName, serviceInfo.host.hostName ?: ""),
                    serviceName = serviceInfo.serviceName,
                    host = serviceInfo.host.hostName ?: serviceInfo.host.hostAddress,
                    port = serviceInfo.port,
                    tlsFingerprint = tlsFingerprint,
                    version = version,
                    source = DiscoverySource.Local,
                    discoveryTime = System.currentTimeMillis()
                )
                
                _discoveredGateways.update { gateways ->
                    (gateways + gateway).distinctBy { it.id }
                }
            }
            
            override fun onResolveFailed(serviceInfo: NsdServiceInfo, errorCode: Int) {
                logError("Service resolution failed: $errorCode for ${serviceInfo.serviceName}")
            }
        }
        
        resolveListeners[serviceInfo] = listener
        nsdManager.resolveService(serviceInfo, listener)
    }
    
    private suspend fun queryDnsSrvRecords(service: String, network: android.net.Network?): List<SrvRecord> {
        return withContext(Dispatchers.IO) {
            try {
                val resolver = if (network != null) {
                    // 使用指定网络进行DNS查询
                    DnsResolver.getInstance().query(network, service, DnsResolver.CLASS_IN, DnsResolver.TYPE_SRV)
                } else {
                    // 使用系统DNS
                    InetAddress.getAllByName(service).mapNotNull { address ->
                        try {
                            val srvRecord = parseSrvRecord(address)
                            srvRecord
                        } catch (e: Exception) {
                            logError("Failed to parse SRV record for ${address.hostAddress}", e)
                            null
                        }
                    }
                }
                
                resolver
            } catch (e: Exception) {
                logError("DNS SRV query failed for: $service", e)
                emptyList()
            }
        }
    }
    
    private fun preferredDnsNetwork(): android.net.Network? {
        val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
        
        // 优先查找VPN网络（如Tailscale）
        val vpnNetwork = connectivityManager.allNetworks.find { network ->
            val capabilities = connectivityManager.getNetworkCapabilities(network)
            capabilities?.hasTransport(NetworkCapabilities.TRANSPORT_VPN) == true
        }
        
        if (vpnNetwork != null) {
            logInfo("Using VPN network for DNS queries")
            return vpnNetwork
        }
        
        // 回退到活动网络
        return connectivityManager.activeNetwork
    }
}
```

---

## 3. 相机HUD实现（CameraX集成）

### 3.1 CameraCaptureManager.kt - CameraX高级封装

**方法签名:**
```kotlin
class CameraCaptureManager(private val context: Context) {
    // 方法签名：异步照片拍摄
    suspend fun snap(paramsJson: String?): Payload
    
    // 方法签名：异步视频录制
    suspend fun clip(paramsJson: String?): FilePayload
    
    // 方法签名：相机设备列表获取
    suspend fun listDevices(): List<CameraDeviceInfo>
    
    // 方法签名：权限检查与请求
    private suspend fun ensureCameraPermission()
    private suspend fun ensureMicPermission()
}
```

**CameraX集成细节**：
- 使用`ImageCapture`进行高质量照片拍摄
- 使用`VideoCapture`with `Recorder`进行视频录制
- 支持前后摄像头选择和指定设备ID
- 自动EXIF方向处理与图像旋转
- 智能图像压缩算法（适应5MB API限制）

**HUD状态管理**：
```kotlin
data class CameraHudState(
    val token: Long,        // 唯一标识符
    val kind: CameraHudKind, // Photo/Recording/Success/Error
    val message: String,    // 用户友好消息
)
```

**协程异步编程**：
- 使用`suspendCancellableCoroutine`实现协程桥接
- 通过`withContext(Dispatchers.Main)`确保UI线程安全
- 实现异步超时机制（15秒录制超时）

详细的相机实现：
```kotlin
class CameraCaptureManager(private val context: Context) {
    private var cameraProvider: ProcessCameraProvider? = null
    private var imageCapture: ImageCapture? = null
    private var videoCapture: VideoCapture<Recorder>? = null
    private var recording: Recording? = null
    
    suspend fun snap(paramsJson: String?): Payload {
        // 权限检查
        ensureCameraPermission()
        
        return withContext(Dispatchers.Main) {
            try {
                // 解析参数
                val params = parseSnapParams(paramsJson)
                
                // 获取相机提供商
                val cameraProvider = getCameraProvider()
                
                // 构建图像捕获器
                val imageCapture = ImageCapture.Builder()
                    .setTargetRotation(params.rotation)
                    .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
                    .setFlashMode(params.flashMode)
                    .build()
                
                this@CameraCaptureManager.imageCapture = imageCapture
                
                // 选择相机
                val cameraSelector = params.cameraSelector
                
                // 绑定生命周期
                val lifecycleOwner = ProcessLifecycleOwner.get()
                cameraProvider.unbindAll()
                val camera = cameraProvider.bindToLifecycle(
                    lifecycleOwner,
                    cameraSelector,
                    imageCapture
                )
                
                // 拍摄照片
                val photoFile = createTempFile("snap", ".jpg")
                
                val result = suspendCancellableCoroutine { continuation ->
                    val outputOptions = ImageCapture.OutputFileOptions.Builder(photoFile).build()
                    
                    imageCapture.takePicture(
                        outputOptions,
                        ContextCompat.getMainExecutor(context),
                        object : ImageCapture.OnImageSavedCallback {
                            override fun onImageSaved(output: ImageCapture.OutputFileResults) {
                                continuation.resume(photoFile)
                            }
                            
                            override fun onError(exception: ImageCaptureException) {
                                continuation.resumeWithException(exception)
                            }
                        }
                    )
                }
                
                // 智能压缩
                val compressedFile = compressImage(result, maxSize = 5 * 1024 * 1024) // 5MB限制
                
                // 构建响应
                FilePayload(
                    name = compressedFile.name,
                    mimeType = "image/jpeg",
                    data = compressedFile.readBytes(),
                    size = compressedFile.length()
                )
                
            } catch (e: Exception) {
                throw CameraCaptureException("Failed to capture photo", e)
            } finally {
                cameraProvider?.unbindAll()
            }
        }
    }
    
    suspend fun clip(paramsJson: String?): FilePayload {
        // 权限检查
        ensureCameraPermission()
        ensureMicPermission()
        
        return withContext(Dispatchers.Main) {
            try {
                // 解析参数
                val params = parseClipParams(paramsJson)
                val durationMs = params.durationMs.coerceAtMost(15_000) // 15秒限制
                
                // 获取相机提供商
                val cameraProvider = getCameraProvider()
                
                // 构建视频捕获器
                val recorder = Recorder.Builder()
                    .setQualitySelector(QualitySelector.from(params.quality))
                    .build()
                
                val videoCapture = VideoCapture.withOutput(recorder)
                this@CameraCaptureManager.videoCapture = videoCapture
                
                // 选择相机
                val cameraSelector = params.cameraSelector
                
                // 绑定生命周期
                val lifecycleOwner = ProcessLifecycleOwner.get()
                cameraProvider.unbindAll()
                val camera = cameraProvider.bindToLifecycle(
                    lifecycleOwner,
                    cameraSelector,
                    videoCapture
                )
                
                // 开始录制
                val videoFile = createTempFile("clip", ".mp4")
                val outputOptions = FileOutputOptions.Builder(videoFile).build()
                
                recording = recorder.prepareRecording(context, outputOptions)
                    .withAudioEnabled()
                    .start(ContextCompat.getMainExecutor(context)) { event ->
                        when (event) {
                            is VideoRecordEvent.Start -> {
                                logInfo("Video recording started")
                            }
                            is VideoRecordEvent.Finalize -> {
                                if (event.hasError()) {
                                    logError("Video recording failed: ${event.error}")
                                } else {
                                    logInfo("Video recording completed: ${event.outputResults.outputUri}")
                                }
                            }
                        }
                    }
                
                // 等待录制完成或超时
                delay(durationMs.toLong())
                
                // 停止录制
                recording?.stop()
                recording = null
                
                // 构建响应
                FilePayload(
                    name = videoFile.name,
                    mimeType = "video/mp4",
                    data = videoFile.readBytes(),
                    size = videoFile.length()
                )
                
            } catch (e: Exception) {
                recording?.close()
                recording = null
                throw CameraCaptureException("Failed to record video", e)
            } finally {
                cameraProvider?.unbindAll()
            }
        }
    }
    
    private suspend fun getCameraProvider(): ProcessCameraProvider {
        return withContext(Dispatchers.Main) {
            cameraProvider ?: suspendCancellableCoroutine { continuation ->
                val future = ProcessCameraProvider.getInstance(context)
                future.addListener({
                    val provider = future.get()
                    cameraProvider = provider
                    continuation.resume(provider)
                }, ContextCompat.getMainExecutor(context))
            }
        }
    }
    
    private fun compressImage(originalFile: File, maxSize: Long): File {
        // 智能压缩算法
        var quality = 90
        var compressedFile = originalFile
        
        while (compressedFile.length() > maxSize && quality > 10) {
            // 使用Bitmap压缩
            val bitmap = BitmapFactory.decodeFile(originalFile.absolutePath)
            val outputStream = ByteArrayOutputStream()
            
            bitmap.compress(Bitmap.CompressFormat.JPEG, quality, outputStream)
            
            // 写入临时文件
            val tempFile = createTempFile("compressed", ".jpg")
            tempFile.writeBytes(outputStream.toByteArray())
            
            compressedFile = tempFile
            quality -= 10 // 逐步降低质量
        }
        
        return compressedFile
    }
}
```

---

## 4. 推送通知处理链

### 4.1 DeviceNotificationListenerService.kt - 通知监听服务

**方法签名:**
```kotlin
class DeviceNotificationListenerService : NotificationListenerService() {
    // 方法签名：服务连接状态管理
    override fun onListenerConnected()
    override fun onListenerDisconnected()
    
    // 方法签名：通知事件处理
    override fun onNotificationPosted(sbn: StatusBarNotification?)
    override fun onNotificationRemoved(sbn: StatusBarNotification?)
    
    // 方法签名：通知动作执行
    fun executeAction(context: Context, request: NotificationActionRequest): NotificationActionResult
}
```

**完整处理链**：
1. **权限检查**：系统通知访问权限验证
2. **策略过滤**：基于包名、安静时间、频率限制
3. **内容提取**：从`StatusBarNotification`提取标题、内容、分类
4. **动作支持**：支持打开、关闭、回复三种动作类型
5. **实时同步**：通过WebSocket推送到网关

详细的通知处理：
```kotlin
class DeviceNotificationListenerService : NotificationListenerService() {
    private val scope = CoroutineScope(Dispatchers.IO + SupervisorJob())
    private val notificationQueue = ConcurrentLinkedQueue<DeviceNotificationEntry>()
    private var isProcessing = false
    
    override fun onListenerConnected() {
        logInfo("Notification listener connected")
        startNotificationProcessing()
    }
    
    override fun onListenerDisconnected() {
        logInfo("Notification listener disconnected")
        stopNotificationProcessing()
    }
    
    override fun onNotificationPosted(sbn: StatusBarNotification?) {
        sbn?.let { notification ->
            scope.launch {
                try {
                    val entry = extractNotificationEntry(notification)
                    
                    // 策略过滤
                    if (shouldFilterNotification(entry)) {
                        logDebug("Filtered notification: ${entry.packageName}")
                        return@launch
                    }
                    
                    // 添加到队列
                    notificationQueue.offer(entry)
                    
                    // 触发处理
                    processNotificationQueue()
                    
                } catch (e: Exception) {
                    logError("Failed to process notification", e)
                }
            }
        }
    }
    
    private fun extractNotificationEntry(notification: StatusBarNotification): DeviceNotificationEntry {
        val packageName = notification.packageName
        val postTime = notification.postTime
        val notificationData = notification.notification
        
        // 提取标题
        val title = notificationData.extras.getCharSequence(Notification.EXTRA_TITLE)?.toString()
        
        // 提取内容
        val text = notificationData.extras.getCharSequence(Notification.EXTRA_TEXT)?.toString() ?:
                   notificationData.extras.getCharSequence(Notification.EXTRA_BIG_TEXT)?.toString()
        
        // 提取分类
        val category = notificationData.category
        
        // 提取是否为持续通知
        val isOngoing = (notificationData.flags and Notification.FLAG_ONGOING_EVENT) != 0
        val isClearable = (notificationData.flags and Notification.FLAG_NO_CLEAR) == 0
        
        return DeviceNotificationEntry(
            key = notification.key,
            packageName = packageName,
            title = title,
            text = text,
            category = category,
            postTimeMs = postTime,
            isOngoing = isOngoing,
            isClearable = isClearable
        )
    }
    
    private fun shouldFilterNotification(entry: DeviceNotificationEntry): Boolean {
        // 包名过滤
        val allowedPackages = getAllowedPackages()
        if (entry.packageName !in allowedPackages) {
            return true
        }
        
        // 频率限制（防止通知轰炸）
        val recentNotifications = getRecentNotifications(entry.packageName, timeWindowMs = 5000)
        if (recentNotifications.size > 10) {
            logWarn("Rate limiting notifications from ${entry.packageName}")
            return true
        }
        
        // 安静时间过滤
        if (isQuietTime()) {
            logDebug("Skipping notification during quiet time")
            return true
        }
        
        return false
    }
    
    private suspend fun processNotificationQueue() {
        if (isProcessing) return
        isProcessing = true
        
        try {
            while (notificationQueue.isNotEmpty()) {
                val entry = notificationQueue.poll() ?: continue
                
                // 发送到网关
                sendToGateway(entry)
                
                // 小延迟避免过载
                delay(100)
            }
        } finally {
            isProcessing = false
        }
    }
    
    private suspend fun sendToGateway(entry: DeviceNotificationEntry) {
        try {
            val runtime = getNodeRuntime()
            val message = buildNotificationMessage(entry)
            
            runtime.sendMessage("notification", message)
            
            logInfo("Sent notification to gateway: ${entry.packageName}")
            
        } catch (e: Exception) {
            logError("Failed to send notification to gateway", e)
            // 重试机制
            retryNotification(entry)
        }
    }
    
    fun executeAction(context: Context, request: NotificationActionRequest): NotificationActionResult {
        return try {
            when (request.action) {
                "open" -> {
                    // 打开通知
                    val notification = getActiveNotification(request.key)
                    if (notification != null) {
                        notification.notification.contentIntent?.send()
                        NotificationActionResult.Success("Notification opened")
                    } else {
                        NotificationActionResult.Error("Notification not found")
                    }
                }
                
                "close" -> {
                    // 关闭通知
                    cancelNotification(request.key)
                    NotificationActionResult.Success("Notification closed")
                }
                
                "reply" -> {
                    // 回复通知
                    val notification = getActiveNotification(request.key)
                    if (notification != null) {
                        val remoteInput = extractRemoteInput(notification.notification)
                        if (remoteInput != null) {
                            sendReply(notification, request.replyText ?: "")
                            NotificationActionResult.Success("Reply sent")
                        } else {
                            NotificationActionResult.Error("Notification does not support replies")
                        }
                    } else {
                        NotificationActionResult.Error("Notification not found")
                    }
                }
                
                else -> {
                    NotificationActionResult.Error("Unknown action: ${request.action}")
                }
            }
        } catch (e: Exception) {
            NotificationActionResult.Error("Action execution failed: ${e.message}")
        }
    }
}
```

**数据模型设计**：
```kotlin
data class DeviceNotificationEntry(
    val key: String,           // 唯一标识
    val packageName: String,   // 应用包名
    val title: String?,        // 通知标题
    val text: String?,         // 通知内容
    val category: String?,     // 通知分类
    val postTimeMs: Long,      // 发布时间
    val isOngoing: Boolean,    // 是否持续
    val isClearable: Boolean,  // 是否可清除
)
```

---

## 5. 原生桥接与WebView通信

### 5.1 CanvasController.kt - WebView桥接管理

**方法签名:**
```kotlin
class CanvasController {
    // 方法签名：JavaScript代码执行
    suspend fun eval(javaScript: String): String
    
    // 方法签名：网页截图捕获
    suspend fun snapshotBase64(format: SnapshotFormat, quality: Double?, maxWidth: Int?): String
    
    // 方法签名：页面导航管理
    fun navigate(url: String)
    
    // 方法签名：调试状态应用
    private fun applyDebugStatus()
}
```

**JavaScript桥接协议**：
- 通过`evaluateJavascript`实现双向通信
- 使用`globalThis.__openclaw`暴露原生API
- 支持异步回调和Promise处理
- 实现错误边界和异常捕获

**A2UI协议实现**：
```kotlin
class A2UIHandler {
    // 方法签名：A2UI消息验证与处理
    fun decodeA2uiMessages(command: String, paramsJson: String?): String
    
    // 方法签名：A2UI就绪状态检查
    suspend fun ensureA2uiReady(a2uiUrl: String): Boolean
    
    // 方法签名：信任URL验证
    fun isTrustedCanvasActionUrl(rawUrl: String?): Boolean
}
```

详细的桥接实现：
```kotlin
class CanvasController {
    private var webView: WebView? = null
    private val jsInterface = CanvasJavaScriptInterface()
    
    suspend fun eval(javaScript: String): String {
        val webView = getWebView()
        
        return suspendCancellableCoroutine { continuation ->
            webView.evaluateJavascript(javaScript) { result ->
                if (result != null) {
                    continuation.resume(result)
                } else {
                    continuation.resumeWithException(
                        CanvasException("JavaScript execution returned null")
                    )
                }
            }
        }
    }
    
    suspend fun snapshotBase64(format: SnapshotFormat, quality: Double?, maxWidth: Int?): String {
        val webView = getWebView()
        
        return withContext(Dispatchers.Main) {
            try {
                // 获取WebView的Bitmap
                val bitmap = Bitmap.createBitmap(webView.width, webView.height, Bitmap.Config.ARGB_8888)
                val canvas = Canvas(bitmap)
                webView.draw(canvas)
                
                // 应用最大宽度限制
                val finalBitmap = if (maxWidth != null && bitmap.width > maxWidth) {
                    val scaleFactor = maxWidth.toFloat() / bitmap.width
                    val newHeight = (bitmap.height * scaleFactor).toInt()
                    Bitmap.createScaledBitmap(bitmap, maxWidth, newHeight, true)
                } else {
                    bitmap
                }
                
                // 转换为Base64
                val outputStream = ByteArrayOutputStream()
                val compressFormat = when (format) {
                    SnapshotFormat.JPEG -> Bitmap.CompressFormat.JPEG
                    SnapshotFormat.PNG -> Bitmap.CompressFormat.PNG
                    SnapshotFormat.WEBP -> Bitmap.CompressFormat.WEBP
                }
                
                val compressQuality = quality?.toInt() ?: 90
                finalBitmap.compress(compressFormat, compressQuality, outputStream)
                
                val base64String = Base64.encodeToString(outputStream.toByteArray(), Base64.NO_WRAP)
                
                "data:image/${format.name.lowercase()};base64,$base64String"
                
            } catch (e: Exception) {
                throw CanvasException("Failed to capture screenshot", e)
            }
        }
    }
    
    private suspend fun getWebView(): WebView {
        return webView ?: withContext(Dispatchers.Main) {
            val newWebView = WebView(context).apply {
                // 配置WebView
                settings.javaScriptEnabled = true
                settings.domStorageEnabled = true
                settings.databaseEnabled = true
                settings.loadWithOverviewMode = true
                settings.useWideViewPort = true
                settings.builtInZoomControls = true
                settings.displayZoomControls = false
                
                // 添加JavaScript接口
                addJavascriptInterface(jsInterface, "__openclaw")
                
                // 设置WebView客户端
                webViewClient = object : WebViewClient() {
                    override fun shouldOverrideUrlLoading(view: WebView, request: WebResourceRequest): Boolean {
                        val url = request.url.toString()
                        
                        // 信任URL验证
                        if (!isTrustedCanvasActionUrl(url)) {
                            logWarn("Blocked untrusted URL: $url")
                            return true
                        }
                        
                        // 处理特殊URL
                        if (url.startsWith("openclaw://")) {
                            handleOpenClawUrl(url)
                            return true
                        }
                        
                        return false
                    }
                    
                    override fun onPageFinished(view: WebView, url: String) {
                        super.onPageFinished(view, url)
                        
                        // 注入A2UI桥接代码
                        injectA2UIBridge()
                        
                        // 应用调试状态
                        applyDebugStatus()
                    }
                }
                
                // 设置WebChrome客户端
                webChromeClient = object : WebChromeClient() {
                    override fun onConsoleMessage(message: ConsoleMessage): Boolean {
                        when (message.messageLevel) {
                            ConsoleMessage.MessageLevel.ERROR -> logError("WebView JS Error: ${message.message()}")
                            ConsoleMessage.MessageLevel.WARNING -> logWarn("WebView JS Warning: ${message.message()}")
                            else -> logDebug("WebView JS: ${message.message()}")
                        }
                        return true
                    }
                }
            }
            
            webView = newWebView
            newWebView
        }
    }
    
    private fun injectA2UIBridge() {
        val bridgeCode = """
            // A2UI桥接代码
            (function() {
                // 创建全局命名空间
                window.__openclaw = window.__openclaw || {};
                
                // A2UI动作处理器
                window.__openclaw.postAction = function(action, params) {
                    return new Promise(function(resolve, reject) {
                        try {
                            // 调用原生接口
                            var result = __openclaw.handleA2UIAction(JSON.stringify({
                                action: action,
                                params: params
                            }));
                            resolve(result);
                        } catch (error) {
                            reject(error);
                        }
                    });
                };
                
                // 就绪状态通知
                window.__openclaw.ready = true;
                document.dispatchEvent(new CustomEvent('openclaw-ready'));
            })();
        """.trimIndent()
        
        webView?.evaluateJavascript(bridgeCode, null)
    }
}

// JavaScript接口实现
class CanvasJavaScriptInterface {
    @JavascriptInterface
    fun handleA2UIAction(actionJson: String): String {
        return try {
            val action = Json.decodeFromString<A2UIAction>(actionJson)
            when (action.type) {
                "send-message" -> handleSendMessage(action.params)
                "exec-command" -> handleExecCommand(action.params)
                "update-status" -> handleUpdateStatus(action.params)
                else -> throw IllegalArgumentException("Unknown action type: ${action.type}")
            }
        } catch (e: Exception) {
            logError("Failed to handle A2UI action", e)
            "{\"error\":\"${e.message}\"}"
        }
    }
    
    private fun handleSendMessage(params: JsonObject?): String {
        val message = params?.get("message")?.jsonPrimitive?.content ?: throw IllegalArgumentException("Missing message")
        
        // 发送到网关
        return runBlocking {
            try {
                val runtime = getNodeRuntime()
                val result = runtime.sendMessage("canvas", message)
                "{\"success\":true,\"result\":\"$result\"}"
            } catch (e: Exception) {
                "{\"error\":\"${e.message}\"}"
            }
        }
    }
}
```

---

## 6. 语音处理与实时转录

### 6.1 MicCaptureManager.kt - 语音识别管理

**方法签名:**
```kotlin
class MicCaptureManager(
    private val sendToGateway: suspend (message: String, onRunIdKnown: (String) -> Unit) -> String?,
    private val speakAssistantReply: suspend (String) -> Unit,
) {
    // 方法签名：麦克风状态管理
    fun setMicEnabled(enabled: Boolean)
    
    // 方法签名：语音识别控制
    private fun startListening()
    private fun stopListening()
    
    // 方法签名：消息队列管理
    private fun enqueueMessage(message: String)
    private fun snapshotMessageQueue(): List<String>
}
```

**实时语音处理流程**：
1. **权限管理**：录音权限动态请求
2. **语音识别**：使用Android SpeechRecognizer API
3. **语音活动检测**：基于静音检测的智能分段
4. **消息队列**：异步消息累积与发送
5. **会话管理**：维护对话历史和上下文

详细的语音处理实现：
```kotlin
class MicCaptureManager(
    private val sendToGateway: suspend (message: String, onRunIdKnown: (String) -> Unit) -> String?,
    private val speakAssistantReply: suspend (String) -> Unit,
) {
    private val scope = CoroutineScope(Dispatchers.Main + SupervisorJob())
    private val speechRecognizer = SpeechRecognizer.createSpeechRecognizer(context)
    private val messageQueue = ConcurrentLinkedQueue<String>()
    private val _liveTranscript = MutableStateFlow<String?>(null)
    private val _isListening = MutableStateFlow(false)
    private val _conversation = MutableStateFlow<List<VoiceConversationEntry>>(emptyList())
    private val _inputLevel = MutableStateFlow(0f)
    
    val liveTranscript: StateFlow<String?> = _liveTranscript
    val isListening: StateFlow<Boolean> = _isListening
    val conversation: StateFlow<List<VoiceConversationEntry>> = _conversation
    val inputLevel: StateFlow<Float> = _inputLevel
    
    fun setMicEnabled(enabled: Boolean) {
        if (enabled) {
            startListening()
        } else {
            stopListening()
        }
    }
    
    private fun startListening() {
        if (_isListening.value) return
        
        _isListening.value = true
        
        // 配置语音识别器
        val intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH).apply {
            putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
            putExtra(RecognizerIntent.EXTRA_PARTIAL_RESULTS, true)
            putExtra(RecognizerIntent.EXTRA_MAX_RESULTS, 1)
            putExtra(RecognizerIntent.EXTRA_SPEECH_INPUT_COMPLETE_SILENCE_LENGTH_MILLIS, 2000L)
            putExtra(RecognizerIntent.EXTRA_SPEECH_INPUT_POSSIBLY_COMPLETE_SILENCE_LENGTH_MILLIS, 1000L)
        }
        
        speechRecognizer.setRecognitionListener(object : RecognitionListener {
            override fun onReadyForSpeech(params: Bundle?) {
                logInfo("Speech recognition ready")
            }
            
            override fun onBeginningOfSpeech() {
                logInfo("Speech recognition started")
            }
            
            override fun onRmsChanged(rmsdB: Float) {
                // 实时音量级别
                _inputLevel.value = rmsdB
            }
            
            override fun onPartialResults(partialResults: Bundle?) {
                val partialTranscript = partialResults?.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)?.firstOrNull()
                if (partialTranscript != null) {
                    _liveTranscript.value = partialTranscript
                }
            }
            
            override fun onResults(results: Bundle?) {
                val transcripts = results?.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
                val transcript = transcripts?.firstOrNull()
                
                if (transcript != null) {
                    handleTranscript(transcript)
                }
                
                // 重新开始监听
                if (_isListening.value) {
                    restartListening()
                }
            }
            
            override fun onError(error: Int) {
                handleSpeechError(error)
                
                // 重新开始监听（除非是用户取消）
                if (_isListening.value && error != SpeechRecognizer.ERROR_CLIENT) {
                    restartListening()
                }
            }
            
            override fun onEndOfSpeech() {
                logInfo("Speech recognition ended")
            }
        })
        
        speechRecognizer.startListening(intent)
    }
    
    private fun stopListening() {
        if (!_isListening.value) return
        
        _isListening.value = false
        _liveTranscript.value = null
        _inputLevel.value = 0f
        
        speechRecognizer.stopListening()
    }
    
    private fun handleTranscript(transcript: String) {
        _liveTranscript.value = null
        
        // 添加到消息队列
        enqueueMessage(transcript)
        
        // 处理消息队列
        processMessageQueue()
    }
    
    private fun enqueueMessage(message: String) {
        messageQueue.offer(message)
        
        // 限制队列大小
        while (messageQueue.size > 100) {
            messageQueue.poll()
        }
    }
    
    private fun processMessageQueue() {
        if (messageQueue.isEmpty()) return
        
        scope.launch {
            try {
                // 累积消息
                val messages = buildList {
                    while (messageQueue.isNotEmpty()) {
                        add(messageQueue.poll())
                    }
                }
                
                if (messages.isEmpty()) return@launch
                
                // 合并消息
                val combinedMessage = messages.joinToString(" ")
                
                // 添加到对话历史
                addToConversation(VoiceConversationEntry.User(combinedMessage))
                
                // 发送到网关
                var runId: String? = null
                val response = sendToGateway(combinedMessage) { id ->
                    runId = id
                }
                
                if (response != null) {
                    // 添加到对话历史
                    addToConversation(VoiceConversationEntry.Assistant(response))
                    
                    // 语音回复
                    speakAssistantReply(response)
                }
                
            } catch (e: Exception) {
                logError("Failed to process message queue", e)
            }
        }
    }
    
    private fun addToConversation(entry: VoiceConversationEntry) {
        _conversation.update { conversation ->
            (conversation + entry).takeLast(50) // 保留最近50条
        }
    }
    
    private fun handleSpeechError(error: Int) {
        val errorMessage = when (error) {
            SpeechRecognizer.ERROR_AUDIO -> "Audio recording error"
            SpeechRecognizer.ERROR_CLIENT -> "Client side error"
            SpeechRecognizer.ERROR_INSUFFICIENT_PERMISSIONS -> "Insufficient permissions"
            SpeechRecognizer.ERROR_NETWORK -> "Network error"
            SpeechRecognizer.ERROR_NETWORK_TIMEOUT -> "Network timeout"
            SpeechRecognizer.ERROR_NO_MATCH -> "No speech match"
            SpeechRecognizer.ERROR_RECOGNIZER_BUSY -> "Recognizer busy"
            SpeechRecognizer.ERROR_SERVER -> "Server error"
            SpeechRecognizer.ERROR_SPEECH_TIMEOUT -> "No speech input"
            else -> "Unknown error: $error"
        }
        
        logError("Speech recognition error: $errorMessage")
        
        // 显示错误提示
        scope.launch {
            _liveTranscript.value = "Error: $errorMessage"
            delay(2000)
            _liveTranscript.value = null
        }
    }
    
    private fun restartListening() {
        // 短暂延迟后重新开始
        scope.launch {
            delay(500)
            if (_isListening.value) {
                startListening()
            }
        }
    }
    
    fun snapshotMessageQueue(): List<String> {
        return messageQueue.toList()
    }
}
```

**协程状态管理**：
```kotlin
// 实时转录状态流
val liveTranscript: StateFlow<String?>
val isListening: StateFlow<Boolean>
val conversation: StateFlow<List<VoiceConversationEntry>>
val inputLevel: StateFlow<Float> // 实时音量级别
```

---

## 7. 性能监控与内存管理

### 7.1 性能基准测试

**基准测试实现**：
```kotlin
@RunWith(AndroidJUnit4::class)
class StartupMacrobenchmark {
    // 方法签名：冷启动性能测试
    @Test fun coldStartup()
    
    // 方法签名：帧率性能测试
    @Test fun startupAndScrollFrameTiming()
}
```

**监控指标**：
- **启动时间**：应用冷启动和热启动耗时
- **帧率性能**：UI滚动和动画流畅度
- **内存使用**：Bitmap回收和内存泄漏检测
- **电池优化**：后台服务功耗管理

### 7.2 内存优化策略
- **Bitmap管理**：自动回收和缩放优化
- **协程作用域**：生命周期绑定避免泄漏
- **WebView缓存**：智能缓存清理机制
- **图片压缩**：自适应质量压缩算法

详细的内存优化：
```kotlin
class MemoryOptimizationManager {
    fun optimizeBitmap(bitmap: Bitmap, maxSize: Int): Bitmap {
        val originalWidth = bitmap.width
        val originalHeight = bitmap.height
        
        if (originalWidth <= maxSize && originalHeight <= maxSize) {
            return bitmap // 无需缩放
        }
        
        // 计算缩放比例
        val scaleFactor = maxSize.toFloat() / maxOf(originalWidth, originalHeight)
        val newWidth = (originalWidth * scaleFactor).toInt()
        val newHeight = (originalHeight * scaleFactor).toInt()
        
        // 创建缩放后的Bitmap
        return Bitmap.createScaledBitmap(bitmap, newWidth, newHeight, true)
    }
    
    fun setupWebViewOptimizations(webView: WebView) {
        webView.apply {
            // 内存缓存设置
            setMemoryCacheEnabled(true)
            setCacheMode(WebSettings.LOAD_CACHE_ELSE_NETWORK)
            
            // 减少内存占用
            setLayerType(View.LAYER_TYPE_HARDWARE, null)
            
            // 图片加载优化
            settings.apply {
                loadsImagesAutomatically = true
                blockNetworkImage = false
                javaScriptCanOpenWindowsAutomatically = false
                setSupportZoom(true)
                builtInZoomControls = true
                displayZoomControls = false
                
                // 缓存设置
                cacheMode = WebSettings.LOAD_CACHE_ELSE_NETWORK
                setAppCacheEnabled(true)
                setAppCachePath(context.cacheDir.path)
                databaseEnabled = true
                domStorageEnabled = true
            }
        }
    }
}
```

---

## 8. Material Design 3设计系统

### 8.1 主题实现

**设计系统实现**：
```kotlin
@Composable
fun OpenClawTheme(content: @Composable () -> Unit) {
    // 动态颜色方案（Android 12+）
    val colorScheme = if (isDark) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
    
    // 自定义移动颜色
    val mobileColors = if (isDark) darkMobileColors() else lightMobileColors()
    
    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        shapes = Shapes,
        content = content
    )
}

// 自定义颜色方案
private fun lightMobileColors() = MobileColors(
    primary = Color(0xFF6200EE),
    onPrimary = Color.White,
    primaryContainer = Color(0xFFE8DEF8),
    onPrimaryContainer = Color(0xFF1D0055),
    secondary = Color(0xFF03DAC6),
    onSecondary = Color.Black,
    secondaryContainer = Color(0xFFCEFFF8),
    onSecondaryContainer = Color(0xFF00201D),
    // ... 其他颜色定义
)
```

**设计原则**：
- **动态颜色**：支持Android 12+动态主题
- **自适应UI**：浅色/深色主题自动切换
- **材质组件**：使用Material3标准组件
- **无障碍支持**：符合无障碍设计规范

---

## 9. 跨平台通信协议

### 9.1 WebSocket协议栈
- **协议版本**：自定义OpenClaw协议
- **消息格式**：JSON-RPC 2.0兼容
- **认证机制**：Token+挑战响应
- **心跳机制**：自动重连和状态同步
- **错误处理**：标准化错误码和消息

### 9.2 安全机制
- **TLS指纹验证**：防止中间人攻击
- **设备身份认证**：基于设备ID和角色
- **权限作用域**：细粒度权限控制
- **会话管理**：安全的会话密钥交换

---

## 总结

OpenClaw Android应用展现了现代化的移动应用架构设计，核心特点包括：

1. **协程驱动的异步编程**：全面使用Kotlin协程和Flow实现响应式编程
2. **CameraX专业相机集成**：高质量的图像和视频捕获能力
3. **智能网关发现**：多协议网络发现和自动配对
4. **完整通知处理链**：从系统通知到云端同步的全链路处理
5. **安全WebView桥接**：可信的JavaScript原生交互机制
6. **实时语音处理**：低延迟的语音识别和转录
7. **性能优化策略**：全面的内存管理和性能监控
8. **Material Design 3**：现代化的设计语言实现

该应用作为OpenClaw生态系统的重要入口点，实现了移动设备与AI助手的无缝集成，为用户提供了强大的多模态交互体验。