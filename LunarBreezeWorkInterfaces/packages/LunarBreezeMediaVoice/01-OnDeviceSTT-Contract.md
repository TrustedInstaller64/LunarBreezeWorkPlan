# `01-OnDeviceSTT` · 全端 100% 离线自动语音转文字契约

## 对应未来源码文件（`Sources/LunarBreezeMediaVoice/VoiceSTT/`）
- `VoiceError.swift` — 语音采集与转写错误域
- `AppleSpeechAnalyzerTranscriber.swift` — `SpeechAnalyzer` + `SpeechTranscriber`（降级强制 `requiresOnDeviceRecognition = true`）
- `OfflineModelAssetManager.swift` — `AssetInventory` 本地离线中英文模型包就绪检测与引导
- `LinuxOnnxTranscriberBridge.swift` — `#if !canImport(Darwin)` 离线 `SenseVoice-Small` INT8 推理桥接

## Swift 6 公开接口契约
```swift
public enum VoiceError: Error, Sendable, Equatable {
    case offlineModelNotInstalled(locale: String)
    case microphonePermissionDenied
    case audioDecodeFailed
    case transcriptionFailed(String)
}

public struct VoiceTranscriptResult: Sendable, Equatable {
    public let text: String
    public let localeIdentifier: String
    public let isFinal: Bool
    public let origin: String // "sender_on_device" | "receiver_on_device"
}

public protocol OnDeviceVoiceTranscribing: Sendable {
    func isOfflineModelReady(localeIdentifier: String) async -> Bool
    /// 发送端录音实时流式转写（零网络出站）。
    func startStreamingTranscription(localeIdentifier: String) async throws(VoiceError) -> AsyncThrowingStream<VoiceTranscriptResult, Error>
    /// 接收端补转：直接从内存 .lbvault 解密为 PCM 缓冲送入推理引擎，绝不写磁盘临时文件。
    func transcribeEncryptedVaultInMemory(
        vaultBytes: Data,
        fileKey: borrowing SecureBuffer,
        localeIdentifier: String
    ) async throws(VoiceError) -> VoiceTranscriptResult
}
```
