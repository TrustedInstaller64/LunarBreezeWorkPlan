# `01-OnDeviceSTT` · 全端 100% 离线自动语音转文字与 NSE 只读隔离契约

## 对应未来源码文件（`Sources/LunarBreezeMediaVoice/VoiceSTT/`）
- `VoiceError.swift` — 语音采集、离线模型、编码重协商与 NSE 边界统一错误域
- `AppleSpeechAnalyzerTranscriber.swift` — `#if canImport(Darwin)` 原生 `SpeechAnalyzer` + `SpeechTranscriber`（兼容路径代码级硬锁 `requiresOnDeviceRecognition = true`）
- `OfflineModelAssetManager.swift` — `#if canImport(Darwin)` `AssetInventory` 本地离线中英文模型包就绪检测与下载引导
- `LinuxOnnxTranscriberBridge.swift` — `#if !canImport(Darwin)` Linux `lbw` 离线量化 `SenseVoice-Small` INT8（`sherpa-onnx`）纯本地 CPU 推理桥接

## Swift 6 公开接口契约
```swift
public enum VoiceError: Error, Sendable, Equatable {
    case offlineModelNotInstalled(locale: String)
    case nseHeavyOperationForbidden
    case microphonePermissionDenied
    case audioEncodeOrDecodeFailed
    case unsupportedCodecRenegotiation(RealtimeVoiceCodecProfile)
    case relayCandidatesEmpty
    case transcriptionFailed(String)
}

/// 离线语音转写结果（~Copyable：转写出的 UTF-8 字节直接驻留锁页 SecureBuffer，供封入 VoiceMessagePayload.transcriptUTF8Bytes，零 String 常驻堆）。
public struct VoiceTranscriptBufferResult: ~Copyable, Sendable {
    public let transcriptUTF8: SecureBuffer
    public let localeIdentifier: String
    public let isFinal: Bool
    public let origin: String // "sender_on_device" | "receiver_on_device"
}

public protocol OnDeviceVoiceTranscribing: Sendable {
    func isOfflineModelReady(localeIdentifier: String) async -> Bool

    /// 发送端录音实时流式转写（100% 零网络出站；每帧增量回调借用锁页 UTF-8 缓冲）。
    func transcribeLivePCMChunk(
        pcmFloat32Bytes: borrowing SecureBuffer,
        localeIdentifier: String,
        isEndOfUtterance: Bool
    ) async throws(VoiceError) -> VoiceTranscriptBufferResult

    /// 接收端主进程按需补转：直接从内存 .lbvault 解密为锁页 PCM 缓冲送入本地推理引擎，严禁写任何 /tmp 明文临时文件，亦严禁在 iOS NSE 进程调用。
    func transcribeEncryptedVaultInMemory(
        vaultBytes: Data,
        storageBlobUUID: UUID,
        fileKey: borrowing SecureBuffer,
        localeIdentifier: String
    ) async throws(VoiceError) -> VoiceTranscriptBufferResult
}
```

## 前置条件与安全不变量
- **100% 离线零云端 ASR 出站不变量**：Apple 端必须强制绑定本地已安装离线模型（禁止系统静默回退 Apple 云端语音识别服务器），Linux `lbw` 走本地进程内 INT8 权重推理，全程 `0` 字节音频或特征向量发往外部网络。
- **iOS `NotificationServiceExtension`（NSE）轻量化与零 `SwiftData` 不变量**：iOS NSE 后台推送进程（内存硬顶 `24MiB`）**严禁挂载任何 `SwiftData` 容器，亦严禁调用 `OnDeviceVoiceTranscribing` 加载本地语音大模型**（若在 `.appex` 进程误调立即抛 `.nseHeavyOperationForbidden`）；NSE 收到 `VOICE` 消息时仅基于 `LockedSlabArena` 调用 `SymmetricChainRatchetState.peekReceivingKey` 只读读取发送端已随附的 `VoiceMessagePayload.transcriptUTF8Bytes`（独立临时会话固定展示脱敏提示），无随附转写时留待主 App 唤醒排空队列后在主进程内存补转。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`transcribeEncryptedVaultInMemory` 解密出的瞬时 `48kHz` PCM `SecureBuffer` 在推理引擎消费完毕的 `defer` 内立即 `zeroizeNow()`；产出的 `VoiceTranscriptBufferResult.transcriptUTF8` 在封入 E2EE 消息密文或交由分层安全视图借用后立即清零。
- **离线单元测试注入边界**：`OnDeviceSTTTests` 注入合成正弦波/固定预录加密 `.lbvault` 音频夹具与无网沙盒断言：① 零网络套接字调用完成内存解密补转；② 模拟 `.appex` 扩展环境调用立即抛出 `.nseHeavyOperationForbidden`。
