# SpecBridge Android Conversion Plan

## Executive Summary

This document outlines a comprehensive plan to convert **SpecBridge** from an iOS (Swift/SwiftUI) application to a native Android (Kotlin/Jetpack Compose) application. The app streams video from Ray-Ban Meta Smart Glasses to Twitch via RTMP.

---

## Table of Contents

1. [Current iOS Architecture Overview](#1-current-ios-architecture-overview)
2. [Android Technology Mapping](#2-android-technology-mapping)
3. [Project Structure](#3-project-structure)
4. [Dependencies and Libraries](#4-dependencies-and-libraries)
5. [Implementation Plan](#5-implementation-plan)
6. [Component-by-Component Conversion](#6-component-by-component-conversion)
7. [Permission Handling](#7-permission-handling)
8. [Testing Strategy](#8-testing-strategy)
9. [Risk Assessment](#9-risk-assessment)
10. [Appendix: Code Snippets](#10-appendix-code-snippets)

---

## 1. Current iOS Architecture Overview

### Source Files (4 Swift files, ~327 lines total)

| iOS File | Purpose | Lines |
|----------|---------|-------|
| `SpecBridgeApp.swift` | App entry point, SDK initialization | 23 |
| `ContentView.swift` | UI routing (SetupView + StreamingView) | 130 |
| `StreamManager.swift` | Ray-Ban glasses connection management | 98 |
| `SpecBridge.swift` | TwitchManager - RTMP streaming | 76 |

### iOS Dependencies

| Framework | Purpose |
|-----------|---------|
| Meta Wearables DAT (MWDATCore, MWDATCamera) | Smart glasses video capture |
| HaishinKit | RTMP streaming to Twitch |
| SwiftUI | Declarative UI framework |
| Combine | Reactive data flow |
| AVFoundation | Audio session management |

### Key Features to Replicate
- ✅ Ray-Ban Meta glasses connection and video capture
- ✅ RTMP streaming to Twitch (720p, 24fps, 2.5Mbps)
- ✅ Two-screen UI flow (Setup → Streaming)
- ✅ Secure stream key storage
- ✅ Audio session management for Bluetooth stability
- ✅ Deep link handling for Meta View app integration

---

## 2. Android Technology Mapping

### Framework Equivalents

| iOS Technology | Android Equivalent | Notes |
|----------------|-------------------|-------|
| SwiftUI | Jetpack Compose | Declarative UI |
| Combine | Kotlin Flow / StateFlow | Reactive streams |
| @StateObject | ViewModel with StateFlow | State management |
| @AppStorage | DataStore / EncryptedSharedPreferences | Persistent storage |
| AVFoundation (Audio) | AudioManager / MediaRouter | Audio routing |
| URLSchemes | Deep Links / App Links | Intent handling |
| Swift async/await | Kotlin Coroutines | Asynchronous code |

### SDK Equivalents

| iOS SDK | Android Equivalent | Package |
|---------|-------------------|---------|
| Meta Wearables DAT | Meta Wearables SDK for Android | `com.meta.wearables:*` |
| HaishinKit | rtmp-rtsp-stream-client-java | `com.github.pedroSG94:rtmp-rtsp-stream-client-java` |
| VideoToolbox | MediaCodec | Android native |

---

## 3. Project Structure

```
SpecBridge-Android/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/dukes/specbridge/
│   │   │   │   ├── SpecBridgeApplication.kt      # Application class
│   │   │   │   ├── MainActivity.kt               # Single activity host
│   │   │   │   │
│   │   │   │   ├── ui/
│   │   │   │   │   ├── theme/
│   │   │   │   │   │   ├── Theme.kt              # Material 3 theme
│   │   │   │   │   │   ├── Color.kt
│   │   │   │   │   │   └── Type.kt
│   │   │   │   │   ├── navigation/
│   │   │   │   │   │   └── NavGraph.kt           # Navigation routes
│   │   │   │   │   ├── screens/
│   │   │   │   │   │   ├── SetupScreen.kt        # Stream key setup
│   │   │   │   │   │   └── StreamingScreen.kt    # Live streaming UI
│   │   │   │   │   └── components/
│   │   │   │   │       ├── VideoPreview.kt       # Video frame display
│   │   │   │   │       └── StatusIndicator.kt    # Connection status
│   │   │   │   │
│   │   │   │   ├── viewmodel/
│   │   │   │   │   ├── SetupViewModel.kt         # Setup screen logic
│   │   │   │   │   └── StreamingViewModel.kt     # Streaming logic
│   │   │   │   │
│   │   │   │   ├── streaming/
│   │   │   │   │   ├── StreamManager.kt          # Glasses connection
│   │   │   │   │   └── TwitchManager.kt          # RTMP broadcasting
│   │   │   │   │
│   │   │   │   ├── data/
│   │   │   │   │   ├── PreferencesRepository.kt  # Stream key storage
│   │   │   │   │   └── StreamConfig.kt           # Stream settings
│   │   │   │   │
│   │   │   │   └── util/
│   │   │   │       ├── AudioSessionManager.kt    # Bluetooth audio
│   │   │   │       └── PermissionHelper.kt       # Runtime permissions
│   │   │   │
│   │   │   ├── res/
│   │   │   │   ├── drawable/
│   │   │   │   │   └── ic_launcher.xml
│   │   │   │   ├── mipmap-*/
│   │   │   │   │   └── ic_launcher.png
│   │   │   │   ├── values/
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   ├── colors.xml
│   │   │   │   │   └── themes.xml
│   │   │   │   └── xml/
│   │   │   │       └── backup_rules.xml
│   │   │   │
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   └── test/                                 # Unit tests
│   │
│   └── build.gradle.kts
│
├── gradle/
│   └── libs.versions.toml                        # Version catalog
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

---

## 4. Dependencies and Libraries

### build.gradle.kts (Module: app)

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
    id("com.google.dagger.hilt.android")
    id("kotlin-kapt")
}

android {
    namespace = "com.dukes.specbridge"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.dukes.specbridge"
        minSdk = 26  // Android 8.0+ for MediaCodec features
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }

    buildFeatures {
        compose = true
    }
}

dependencies {
    // Jetpack Compose
    implementation(platform("androidx.compose:compose-bom:2024.01.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-graphics")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.activity:activity-compose:1.8.2")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.7.0")
    implementation("androidx.navigation:navigation-compose:2.7.6")

    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")

    // DataStore (Secure preferences)
    implementation("androidx.datastore:datastore-preferences:1.0.0")
    implementation("androidx.security:security-crypto:1.1.0-alpha06")

    // RTMP Streaming (HaishinKit equivalent)
    implementation("com.github.pedroSG94:rtmp-rtsp-stream-client-java:2.3.0")

    // Meta Wearables SDK for Android
    // Note: Check Meta's developer portal for latest Android SDK
    implementation("com.meta.wearables:wearables-core:0.2.1")
    implementation("com.meta.wearables:wearables-camera:0.2.1")

    // Dependency Injection
    implementation("com.google.dagger:hilt-android:2.48")
    kapt("com.google.dagger:hilt-compiler:2.48")
    implementation("androidx.hilt:hilt-navigation-compose:1.1.0")

    // CameraX (backup if Meta SDK unavailable)
    implementation("androidx.camera:camera-core:1.3.1")
    implementation("androidx.camera:camera-camera2:1.3.1")
    implementation("androidx.camera:camera-lifecycle:1.3.1")
    implementation("androidx.camera:camera-view:1.3.1")

    // Testing
    testImplementation("junit:junit:4.13.2")
    androidTestImplementation("androidx.test.ext:junit:1.1.5")
    androidTestImplementation("androidx.compose.ui:ui-test-junit4")
}
```

### RTMP Library Comparison

| Library | Pros | Cons | Recommendation |
|---------|------|------|----------------|
| **rtmp-rtsp-stream-client-java** | Active development, feature-rich, hardware encoding | Larger APK size | ✅ Primary choice |
| **Yasea** | Lightweight | Abandoned (2018) | ❌ Not recommended |
| **librtmp-android** | Native performance | Complex JNI setup | ⚠️ Backup option |
| **ExoPlayer + RTMP Extension** | Well-maintained | Playback-focused, not publishing | ❌ Wrong use case |

---

## 5. Implementation Plan

### Phase 1: Project Setup (Days 1-2)

#### Tasks:
- [ ] Create new Android Studio project with Compose
- [ ] Configure Gradle with all dependencies
- [ ] Set up project structure (packages, directories)
- [ ] Configure Material 3 theming
- [ ] Create basic navigation graph
- [ ] Set up Hilt dependency injection

#### Deliverables:
- Empty app shell that compiles and runs
- Navigation between empty Setup and Streaming screens

---

### Phase 2: UI Implementation (Days 3-5)

#### Tasks:
- [ ] Implement SetupScreen composable
  - [ ] Stream key text input field
  - [ ] "Connect to Meta Glasses" button
  - [ ] "Save & Continue" button
  - [ ] Input validation
- [ ] Implement StreamingScreen composable
  - [ ] Video preview frame (SurfaceView/TextureView)
  - [ ] Status indicators (Glasses, Twitch)
  - [ ] "Go Live" / "Stop All" button
  - [ ] "Logout" button
- [ ] Create reusable UI components
  - [ ] StatusIndicator (color-coded connection status)
  - [ ] VideoPreview (frame display surface)

#### Deliverables:
- Complete UI matching iOS design
- All buttons wired to ViewModel actions (stub implementations)

---

### Phase 3: Data Layer (Days 6-7)

#### Tasks:
- [ ] Implement PreferencesRepository
  - [ ] Encrypted SharedPreferences for stream key
  - [ ] Read/write stream key operations
  - [ ] Clear preferences (logout)
- [ ] Create StreamConfig data class
  - [ ] Video settings (720x1280, 24fps, 2.5Mbps)
  - [ ] RTMP URL configuration
- [ ] Implement SetupViewModel
  - [ ] Stream key validation
  - [ ] Save stream key
  - [ ] Navigation trigger
- [ ] Implement StreamingViewModel
  - [ ] Start/stop streaming commands
  - [ ] Status state management

#### Deliverables:
- Working stream key persistence
- ViewModels connected to UI

---

### Phase 4: RTMP Streaming (Days 8-12)

#### Tasks:
- [ ] Implement TwitchManager class
  - [ ] Initialize RtmpCamera2 or RtmpStream
  - [ ] Configure video encoder settings
    ```kotlin
    videoEncoder.setResolution(720, 1280)  // Portrait 720p
    videoEncoder.setBitrate(2500 * 1000)    // 2.5 Mbps
    videoEncoder.setFps(24)
    videoEncoder.setProfile(CodecProfileLevel.AVCProfileHigh)
    ```
  - [ ] Implement connect/disconnect to Twitch RTMP
  - [ ] Handle connection callbacks (success, failure, disconnect)
- [ ] Implement frame processing pipeline
  - [ ] Receive frames from StreamManager
  - [ ] Convert to format expected by RTMP library
  - [ ] Handle encoder priming (send frames before publish)
- [ ] Add error handling and reconnection logic

#### Deliverables:
- Ability to stream test video to Twitch
- Connection status updates

---

### Phase 5: Meta Glasses Integration (Days 13-18)

#### Tasks:
- [ ] Research Meta Wearables Android SDK availability
  - [ ] Check Meta Developer Portal
  - [ ] Review documentation and samples
  - [ ] Identify API differences from iOS
- [ ] Implement StreamManager class
  - [ ] Initialize Meta Wearables SDK
  - [ ] Device discovery and connection
  - [ ] Camera stream subscription
  - [ ] Frame extraction and conversion
- [ ] Implement AudioSessionManager
  - [ ] Configure AudioManager for Bluetooth
  - [ ] Handle audio focus
  - [ ] Prevent Bluetooth disconnects during streaming
- [ ] Handle deep links from Meta View app
  - [ ] Intent filter configuration
  - [ ] Deep link callback handling

#### Deliverables:
- Working glasses video feed
- Bluetooth audio stability

#### Fallback Plan (if Meta Android SDK unavailable):
If Meta does not provide an Android SDK with equivalent functionality:
1. Use standard Bluetooth LE connection APIs
2. Implement custom camera protocol (requires reverse engineering)
3. Contact Meta developer support for Android access
4. Consider using CameraX as temporary placeholder for testing

---

### Phase 6: Integration & Testing (Days 19-22)

#### Tasks:
- [ ] Connect all components end-to-end
  - [ ] Glasses → StreamManager → TwitchManager → Twitch
- [ ] Test complete user flow
  - [ ] First launch → Setup → Connect glasses → Go Live
  - [ ] Return visit → Streaming screen → Go Live
  - [ ] Logout and reconnect
- [ ] Performance optimization
  - [ ] Frame rate consistency (24fps)
  - [ ] Memory usage during streaming
  - [ ] Battery consumption
- [ ] Error handling edge cases
  - [ ] Glasses disconnect during stream
  - [ ] Network interruption
  - [ ] Permission denial

#### Deliverables:
- Fully functional Android app
- Performance benchmarks

---

### Phase 7: Polish & Release (Days 23-25)

#### Tasks:
- [ ] App icon and branding
  - [ ] Convert iOS icons to Android adaptive icons
  - [ ] Configure ic_launcher.xml
- [ ] Add proper error messages and user feedback
- [ ] Implement crash reporting (Firebase Crashlytics)
- [ ] Create release build configuration
- [ ] Write user documentation
- [ ] Prepare Play Store listing

#### Deliverables:
- Release-ready APK
- Play Store metadata

---

## 6. Component-by-Component Conversion

### 6.1 SpecBridgeApp.swift → SpecBridgeApplication.kt

**iOS (Swift):**
```swift
@main
struct SpecBridgeApp: App {
    init() {
        try? Wearables.configure()
    }
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

**Android (Kotlin):**
```kotlin
@HiltAndroidApp
class SpecBridgeApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        // Initialize Meta Wearables SDK
        try {
            Wearables.configure(this)
        } catch (e: Exception) {
            Log.e("SpecBridge", "Failed to initialize Wearables SDK", e)
        }
    }
}
```

---

### 6.2 ContentView.swift → MainActivity.kt + NavGraph.kt

**iOS (Swift):**
```swift
struct ContentView: View {
    @AppStorage("twitch_key") var savedTwitchKey: String = ""
    @StateObject var streamManager = StreamManager()
    @StateObject var twitchManager = TwitchManager()

    var body: some View {
        if savedTwitchKey.isEmpty {
            SetupView(...)
        } else {
            StreamingView(...)
        }
    }
}
```

**Android (Kotlin) - MainActivity.kt:**
```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            SpecBridgeTheme {
                val navController = rememberNavController()
                SpecBridgeNavGraph(navController = navController)
            }
        }
    }

    override fun onNewIntent(intent: Intent?) {
        super.onNewIntent(intent)
        // Handle deep links from Meta View app
        intent?.data?.let { uri ->
            handleMetaViewDeepLink(uri)
        }
    }
}
```

**Android (Kotlin) - NavGraph.kt:**
```kotlin
@Composable
fun SpecBridgeNavGraph(navController: NavHostController) {
    val preferencesRepository: PreferencesRepository = hiltViewModel<SetupViewModel>().preferencesRepository
    val hasStreamKey by preferencesRepository.hasStreamKey.collectAsState(initial = false)

    val startDestination = if (hasStreamKey) "streaming" else "setup"

    NavHost(navController = navController, startDestination = startDestination) {
        composable("setup") {
            SetupScreen(
                onNavigateToStreaming = {
                    navController.navigate("streaming") {
                        popUpTo("setup") { inclusive = true }
                    }
                }
            )
        }
        composable("streaming") {
            StreamingScreen(
                onLogout = {
                    navController.navigate("setup") {
                        popUpTo("streaming") { inclusive = true }
                    }
                }
            )
        }
    }
}
```

---

### 6.3 SetupView → SetupScreen.kt

**Android (Kotlin):**
```kotlin
@Composable
fun SetupScreen(
    onNavigateToStreaming: () -> Unit,
    viewModel: SetupViewModel = hiltViewModel()
) {
    val streamKey by viewModel.streamKey.collectAsState()
    val isConnectingToGlasses by viewModel.isConnecting.collectAsState()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text(
            text = "Setup Twitch",
            style = MaterialTheme.typography.headlineLarge
        )

        Spacer(modifier = Modifier.height(32.dp))

        OutlinedTextField(
            value = streamKey,
            onValueChange = { viewModel.updateStreamKey(it) },
            label = { Text("Enter Twitch Stream Key") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true,
            visualTransformation = PasswordVisualTransformation()
        )

        Spacer(modifier = Modifier.height(16.dp))

        Button(
            onClick = { viewModel.connectToMetaGlasses() },
            modifier = Modifier.fillMaxWidth(),
            enabled = !isConnectingToGlasses
        ) {
            Text("Connect to Meta Glasses")
        }

        Spacer(modifier = Modifier.height(8.dp))

        Button(
            onClick = {
                viewModel.saveStreamKey()
                onNavigateToStreaming()
            },
            modifier = Modifier.fillMaxWidth(),
            enabled = streamKey.isNotBlank()
        ) {
            Text("Save & Continue")
        }
    }
}
```

---

### 6.4 StreamingView → StreamingScreen.kt

**Android (Kotlin):**
```kotlin
@Composable
fun StreamingScreen(
    onLogout: () -> Unit,
    viewModel: StreamingViewModel = hiltViewModel()
) {
    val currentFrame by viewModel.currentFrame.collectAsState()
    val glassesStatus by viewModel.glassesStatus.collectAsState()
    val twitchStatus by viewModel.twitchStatus.collectAsState()
    val isStreaming by viewModel.isStreaming.collectAsState()
    val isBroadcasting by viewModel.isBroadcasting.collectAsState()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        // Video Preview
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .height(500.dp)
                .background(Color.Black),
            contentAlignment = Alignment.Center
        ) {
            if (currentFrame != null) {
                Image(
                    bitmap = currentFrame!!.asImageBitmap(),
                    contentDescription = "Video Preview",
                    modifier = Modifier.fillMaxSize(),
                    contentScale = ContentScale.Fit
                )
            } else {
                Text(
                    text = "Glasses Offline",
                    color = Color.White
                )
            }
        }

        Spacer(modifier = Modifier.height(16.dp))

        // Status Indicators
        StatusIndicator(label = "Glasses", status = glassesStatus)
        StatusIndicator(
            label = "Twitch",
            status = twitchStatus,
            isLive = isBroadcasting
        )

        Spacer(modifier = Modifier.height(24.dp))

        // Action Buttons
        Button(
            onClick = {
                if (isStreaming) {
                    viewModel.stopAll()
                } else {
                    viewModel.goLive()
                }
            },
            modifier = Modifier.fillMaxWidth(),
            colors = ButtonDefaults.buttonColors(
                containerColor = if (isStreaming) Color.Red else MaterialTheme.colorScheme.primary
            )
        ) {
            Text(if (isStreaming) "Stop All" else "Go Live")
        }

        Spacer(modifier = Modifier.height(8.dp))

        OutlinedButton(
            onClick = {
                viewModel.logout()
                onLogout()
            },
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("Logout")
        }
    }
}

@Composable
fun StatusIndicator(
    label: String,
    status: String,
    isLive: Boolean = false
) {
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.SpaceBetween
    ) {
        Text("$label:")
        Text(
            text = status,
            color = if (isLive) Color.Green else Color.Red
        )
    }
}
```

---

### 6.5 StreamManager.swift → StreamManager.kt

**Android (Kotlin):**
```kotlin
@Singleton
class StreamManager @Inject constructor(
    private val context: Context,
    private val audioSessionManager: AudioSessionManager
) {
    private val _currentFrame = MutableStateFlow<Bitmap?>(null)
    val currentFrame: StateFlow<Bitmap?> = _currentFrame.asStateFlow()

    private val _status = MutableStateFlow("Ready to Stream")
    val status: StateFlow<String> = _status.asStateFlow()

    private val _isStreaming = MutableStateFlow(false)
    val isStreaming: StateFlow<Boolean> = _isStreaming.asStateFlow()

    private var streamSession: StreamSession? = null
    private var twitchManager: TwitchManager? = null
    private val scope = CoroutineScope(Dispatchers.Main + SupervisorJob())

    fun setTwitchManager(manager: TwitchManager) {
        twitchManager = manager
    }

    suspend fun startStreaming() {
        _status.value = "Checking permissions..."

        // Check camera permission from Meta Wearables
        val permissionStatus = try {
            Wearables.getInstance().checkPermissionStatus(Permission.CAMERA)
        } catch (e: Exception) {
            _status.value = "Permission check failed: ${e.message}"
            return
        }

        if (permissionStatus != PermissionStatus.GRANTED) {
            _status.value = "Requesting permission..."
            val result = Wearables.getInstance().requestPermission(Permission.CAMERA)
            if (result != PermissionStatus.GRANTED) {
                _status.value = "Permission denied. Check Meta View app."
                return
            }
        }

        _status.value = "Configuring Audio..."
        audioSessionManager.configureForStreaming()

        _status.value = "Configuring session..."
        val config = StreamSessionConfig(
            videoCodec = VideoCodec.RAW,
            resolution = Resolution.HIGH,  // 720p
            frameRate = 24
        )

        val deviceSelector = AutoDeviceSelector(Wearables.getInstance())
        streamSession = StreamSession(config, deviceSelector)

        _status.value = "Starting stream..."

        streamSession?.videoFrameFlow?.collect { frame ->
            // Update preview
            val bitmap = frame.toBitmap()
            _currentFrame.value = bitmap

            // Send to Twitch
            frame.sampleBuffer?.let { buffer ->
                twitchManager?.processVideoFrame(buffer)
            }
        }

        streamSession?.start()
        _isStreaming.value = true
        _status.value = "Streaming Live"
    }

    suspend fun stopStreaming() {
        _status.value = "Stopping..."
        streamSession?.stop()
        streamSession = null
        twitchManager?.stopBroadcast()
        _currentFrame.value = null
        _isStreaming.value = false
        _status.value = "Ready to Stream"
    }
}
```

---

### 6.6 TwitchManager (SpecBridge.swift) → TwitchManager.kt

**Android (Kotlin):**
```kotlin
@Singleton
class TwitchManager @Inject constructor(
    private val context: Context
) {
    private val _isBroadcasting = MutableStateFlow(false)
    val isBroadcasting: StateFlow<Boolean> = _isBroadcasting.asStateFlow()

    private val _connectionStatus = MutableStateFlow("Disconnected")
    val connectionStatus: StateFlow<String> = _connectionStatus.asStateFlow()

    // Using rtmp-rtsp-stream-client-java library
    private var rtmpClient: RtmpClient? = null
    private var videoEncoder: VideoEncoder? = null

    private val connectListener = object : ConnectCheckerRtmp {
        override fun onConnectionSuccessRtmp() {
            _isBroadcasting.value = true
            _connectionStatus.value = "Live on Twitch!"
        }

        override fun onConnectionFailedRtmp(reason: String) {
            _isBroadcasting.value = false
            _connectionStatus.value = "Connection Failed: $reason"
        }

        override fun onDisconnectRtmp() {
            _isBroadcasting.value = false
            _connectionStatus.value = "Disconnected"
        }

        override fun onAuthErrorRtmp() {
            _connectionStatus.value = "Authentication Error"
        }

        override fun onAuthSuccessRtmp() {
            _connectionStatus.value = "Authenticated"
        }

        override fun onNewBitrateRtmp(bitrate: Long) {
            // Handle bitrate changes if needed
        }
    }

    suspend fun startBroadcast(streamKey: String) = withContext(Dispatchers.IO) {
        _connectionStatus.value = "Connecting..."

        rtmpClient = RtmpClient(connectListener)

        // Configure video encoder for 720p vertical (portrait)
        videoEncoder = VideoEncoder().apply {
            setResolution(720, 1280)  // 9:16 portrait
            setBitrate(2500 * 1000)    // 2.5 Mbps
            setFps(24)
            setProfile(MediaCodecInfo.CodecProfileLevel.AVCProfileHigh)
            setLevel(MediaCodecInfo.CodecProfileLevel.AVCLevel31)
            setIFrameInterval(2)       // 2-second keyframe interval
        }

        // Twitch RTMP URL
        val rtmpUrl = "rtmp://live.twitch.tv/app/$streamKey"

        try {
            rtmpClient?.connect(rtmpUrl)
        } catch (e: Exception) {
            _connectionStatus.value = "Connection Failed: ${e.message}"
        }
    }

    suspend fun stopBroadcast() = withContext(Dispatchers.IO) {
        rtmpClient?.disconnect()
        rtmpClient = null
        _isBroadcasting.value = false
        _connectionStatus.value = "Disconnected"
    }

    fun processVideoFrame(buffer: ByteBuffer) {
        // IMPORTANT: Send frames even before publish is complete
        // This allows the encoder to detect video format/dimensions
        // Without this, metadata may be sent as "0x0" or "1x1"
        rtmpClient?.sendVideo(buffer, buffer.remaining())
    }
}
```

---

## 7. Permission Handling

### AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.dukes.specbridge">

    <!-- Permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
    <uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_CAMERA" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />

    <!-- Hardware Features -->
    <uses-feature android:name="android.hardware.camera" android:required="false" />
    <uses-feature android:name="android.hardware.bluetooth" android:required="true" />
    <uses-feature android:name="android.hardware.bluetooth_le" android:required="true" />

    <application
        android:name=".SpecBridgeApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.SpecBridge"
        android:usesCleartextTraffic="true">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTask"
            android:screenOrientation="portrait">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

            <!-- Deep link from Meta View app -->
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="specbridge" />
            </intent-filter>
        </activity>

        <!-- Foreground service for streaming -->
        <service
            android:name=".streaming.StreamingService"
            android:foregroundServiceType="camera|mediaProjection"
            android:exported="false" />

        <!-- Meta Wearables configuration -->
        <meta-data
            android:name="com.meta.wearables.APP_LINK_URL_SCHEME"
            android:value="specbridge://" />
        <meta-data
            android:name="com.meta.wearables.META_APP_ID"
            android:value="0" />
    </application>
</manifest>
```

### Runtime Permission Helper

```kotlin
class PermissionHelper(private val activity: ComponentActivity) {

    private val requiredPermissions = arrayOf(
        Manifest.permission.CAMERA,
        Manifest.permission.RECORD_AUDIO,
        Manifest.permission.BLUETOOTH_CONNECT,
        Manifest.permission.BLUETOOTH_SCAN
    )

    private val permissionLauncher = activity.registerForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { permissions ->
        val allGranted = permissions.all { it.value }
        onPermissionResult?.invoke(allGranted)
    }

    private var onPermissionResult: ((Boolean) -> Unit)? = null

    fun checkAndRequestPermissions(onResult: (Boolean) -> Unit) {
        onPermissionResult = onResult

        val missingPermissions = requiredPermissions.filter {
            ContextCompat.checkSelfPermission(activity, it) != PackageManager.PERMISSION_GRANTED
        }

        if (missingPermissions.isEmpty()) {
            onResult(true)
        } else {
            permissionLauncher.launch(missingPermissions.toTypedArray())
        }
    }

    fun hasAllPermissions(): Boolean {
        return requiredPermissions.all {
            ContextCompat.checkSelfPermission(activity, it) == PackageManager.PERMISSION_GRANTED
        }
    }
}
```

---

## 8. Testing Strategy

### Unit Tests

| Component | Test Cases |
|-----------|------------|
| PreferencesRepository | Save/load/clear stream key |
| StreamConfig | Default values, validation |
| TwitchManager | URL construction, state transitions |
| SetupViewModel | Input validation, navigation triggers |
| StreamingViewModel | Start/stop flow, state management |

### Integration Tests

| Flow | Test Scenario |
|------|---------------|
| Setup Flow | Enter key → Save → Navigate to streaming |
| Streaming Flow | Start → Receive frames → Stop |
| Logout Flow | Clear preferences → Navigate to setup |
| Deep Link | Meta View callback → Resume streaming |

### Manual Testing Checklist

- [ ] First launch shows setup screen
- [ ] Stream key saved persists across app restart
- [ ] "Connect to Meta Glasses" opens Meta View app
- [ ] Video preview shows live feed from glasses
- [ ] "Go Live" successfully streams to Twitch
- [ ] Status indicators update in real-time
- [ ] "Stop All" cleanly disconnects
- [ ] "Logout" clears stream key
- [ ] Bluetooth audio remains stable during stream
- [ ] App handles glasses disconnect gracefully
- [ ] App handles network interruption gracefully

---

## 9. Risk Assessment

### High Risk

| Risk | Impact | Mitigation |
|------|--------|------------|
| Meta Wearables Android SDK unavailable | Cannot access glasses camera | Contact Meta; investigate BLE protocols |
| SDK API differences from iOS | Significant code changes | Abstract SDK behind interface; adapt patterns |
| RTMP library compatibility issues | Cannot stream to Twitch | Test multiple libraries; have fallback |

### Medium Risk

| Risk | Impact | Mitigation |
|------|--------|------------|
| Performance issues (frame drops) | Poor stream quality | Profile early; optimize encoder settings |
| Bluetooth stability on Android | Glasses disconnect | Extensive audio session testing |
| Deep link handling inconsistencies | Poor UX | Test on multiple Android versions |

### Low Risk

| Risk | Impact | Mitigation |
|------|--------|------------|
| UI/UX parity with iOS | Minor user confusion | Follow Material Design; test with users |
| Play Store approval delays | Launch timing | Submit early; prepare for review |

---

## 10. Appendix: Code Snippets

### Audio Session Manager (Bluetooth Stability)

```kotlin
@Singleton
class AudioSessionManager @Inject constructor(
    private val context: Context
) {
    private val audioManager = context.getSystemService(Context.AUDIO_SERVICE) as AudioManager

    fun configureForStreaming() {
        // Equivalent to iOS AVAudioSession configuration
        // Prevents "Video Paused" errors during Bluetooth streaming

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            audioManager.mode = AudioManager.MODE_IN_COMMUNICATION
        } else {
            @Suppress("DEPRECATION")
            audioManager.mode = AudioManager.MODE_IN_CALL
        }

        // Enable Bluetooth SCO for audio routing
        audioManager.isBluetoothScoOn = true
        audioManager.startBluetoothSco()

        // Request audio focus to prevent other apps from interrupting
        val focusRequest = AudioFocusRequest.Builder(AudioManager.AUDIOFOCUS_GAIN)
            .setAudioAttributes(
                AudioAttributes.Builder()
                    .setUsage(AudioAttributes.USAGE_MEDIA)
                    .setContentType(AudioAttributes.CONTENT_TYPE_MOVIE)
                    .build()
            )
            .build()

        audioManager.requestAudioFocus(focusRequest)
    }

    fun release() {
        audioManager.stopBluetoothSco()
        audioManager.isBluetoothScoOn = false
        audioManager.mode = AudioManager.MODE_NORMAL
    }
}
```

### Preferences Repository (Encrypted Storage)

```kotlin
@Singleton
class PreferencesRepository @Inject constructor(
    @ApplicationContext private val context: Context
) {
    private val masterKey = MasterKey.Builder(context)
        .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
        .build()

    private val encryptedPrefs = EncryptedSharedPreferences.create(
        context,
        "secure_prefs",
        masterKey,
        EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
        EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
    )

    private val _streamKeyFlow = MutableStateFlow(encryptedPrefs.getString(KEY_STREAM_KEY, "") ?: "")
    val streamKey: StateFlow<String> = _streamKeyFlow.asStateFlow()

    val hasStreamKey: Flow<Boolean> = streamKey.map { it.isNotBlank() }

    fun saveStreamKey(key: String) {
        encryptedPrefs.edit().putString(KEY_STREAM_KEY, key).apply()
        _streamKeyFlow.value = key
    }

    fun getStreamKey(): String {
        return encryptedPrefs.getString(KEY_STREAM_KEY, "") ?: ""
    }

    fun clearStreamKey() {
        encryptedPrefs.edit().remove(KEY_STREAM_KEY).apply()
        _streamKeyFlow.value = ""
    }

    companion object {
        private const val KEY_STREAM_KEY = "twitch_stream_key"
    }
}
```

### VideoFrame Extension

```kotlin
// Extension to convert Meta Wearables VideoFrame to Android Bitmap
fun VideoFrame.toBitmap(): Bitmap? {
    val buffer = this.sampleBuffer ?: return null

    // Assuming NV21 or YUV format from glasses
    val yuvImage = YuvImage(
        buffer.array(),
        ImageFormat.NV21,
        this.width,
        this.height,
        null
    )

    val outputStream = ByteArrayOutputStream()
    yuvImage.compressToJpeg(
        Rect(0, 0, this.width, this.height),
        90,
        outputStream
    )

    val jpegBytes = outputStream.toByteArray()
    return BitmapFactory.decodeByteArray(jpegBytes, 0, jpegBytes.size)
}
```

---

## Summary

This plan outlines a systematic approach to converting SpecBridge from iOS to Android:

1. **Estimated effort**: 25 days for a single developer
2. **Primary risk**: Meta Wearables Android SDK availability
3. **Key technology choices**:
   - Kotlin + Jetpack Compose for modern Android development
   - rtmp-rtsp-stream-client-java for RTMP streaming
   - EncryptedSharedPreferences for secure storage
   - Kotlin Coroutines + StateFlow for reactive programming

The conversion maintains feature parity with the iOS version while following Android platform best practices and Material Design guidelines.

---

*Document Version: 1.0*
*Created: January 2026*
*Target: Android 8.0+ (API 26+)*
