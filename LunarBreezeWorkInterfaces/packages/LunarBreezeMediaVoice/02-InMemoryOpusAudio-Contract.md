# `02-InMemoryOpusAudio` · 内存环形缓冲异步语音条录制（Apple `AAC-LC 48kHz 256kbps` / 跨端免专利 Opus）与播放契约

## 对应未来源码文件（`Sources/LunarBreezeMediaVoice/AudioCapture/`）
- `InMemoryRingAudioBuffer.swift` — 固定容量 `SecureBuffer` 锁页内存环形采样缓冲（全程 `0` `/tmp` 明文临时音频文件）
- `AsyncVoiceNoteVaultRecorder.swift` — 异步语音条录制器：`#if canImport(Darwin)` Apple 端采用系统硬件 `AudioToolbox` **`AAC-LC 48kHz @ 256kbps`** 编码直写 `.lbvault`；`#else` Linux `lbw`（及 Windows/Android 跨端）采用**免专利内置 Opus 48kHz** 编码直写 `.lbvault`（零 `libfdk-aac` 专利风险）
- `InMemoryVoiceNotePlayer.swift` — `.lbvault` 纯内存流式解密双向解码播放器（Apple 端内置纯 Swift RFC 7845 `OggS` 页解包器喂给 `AudioToolbox` `kAudioFormatOpus`；Linux `lbw` 通过 Apache-2.0 `Cixheaacd` + 内存 `mp4` 解包器解码 Apple `AAC-LC`，实现 100% 纯内存双向互解）

## Swift 6 公开接口契约
```swift
public enum AsyncVoiceNoteContainerFormat: String, Sendable, Equatable {
    /// Apple 四端 + macOS lbw 硬件录制默认格式：AAC-LC 48kHz @ 256kbps。
    case appleHardwareAACLC48k256k = "audio/mp4"
    /// Linux lbw / Windows / Android 免专利跨端录制格式：内置 Opus 48kHz。
    case crossPlatformRoyaltyFreeOpus48k = "audio/ogg; codecs=opus"
}

public struct RecordedEncryptedVoice: ~Copyable, Sendable {
    public let storageBlobUUID: UUID
    public let encryptedVaultData: Data
    public let fileKey: SecureBuffer
    public let audioFormat: AsyncVoiceNoteContainerFormat
    public let durationMs: Int
    public let waveformSamples: [UInt8]
    public let liveTranscriptUTF8: SecureBuffer?
}

/// 停录冻结的锁页编码帧精确尺寸摘要（AES-GCM 密文长度与 AAD 无关，供上传前预先向服务端 allocateIMAttachmentUploadLease 申请权威 storageBlobUUID 后再调用 finishAndSealRecording 绑定 55B/29B AAD）。
public struct FrozenVoiceEncodingMeta: Sendable, Equatable {
    public let totalEncryptedVaultSizeBytes: Int64
    public let totalChunks: Int
    public let durationMs: Int
}

public protocol VoiceAudioCapturing: Sendable {
    func beginRecording(
        localeIdentifier: String,
        onLevelUpdate: @escaping @Sendable (UInt8) -> Void
    ) async throws(VoiceError)

    func stopAndFreezeRecording() async throws(VoiceError) -> FrozenVoiceEncodingMeta
    func finishAndSealRecording(storageBlobUUID: UUID) async throws(VoiceError) -> RecordedEncryptedVoice
    func cancelAndZeroize() async
}

public protocol VoiceAudioPlaying: Sendable {
    func playEncryptedInMemory(
        vaultBytes: Data,
        storageBlobUUID: UUID,
        fileKey: borrowing SecureBuffer
    ) async throws(VoiceError)

    func stopAndZeroize() async
}
```

## 前置条件与安全不变量
- **异步语音条双编码零专利隐患不变量**：Apple 原生端（`#if canImport(Darwin)`）录制异步语音条固定使用操作系统内置硬件 `AudioToolbox` `AAC-LC 48kHz @ 256kbps`；Linux/Windows/Android 客户端严禁链接或打包具有专利授权传染风险的 `libfdk-aac`，统一使用免专利内置 Opus `48kHz` 录制，且全平台接收端均支持对两种封装格式纯内存互解播放。
- **零磁盘明文落地不变量**：从麦克风 PCM 采样进入 `InMemoryRingAudioBuffer`、编码压缩到 `LBVaultStreamWriting` 输出 `.lbvault` 密文块，全程在锁页内存中流水线完成，严禁调用基于文件路径的 `AVAudioRecorder(url:)` 或向 `/tmp`、`Caches` 写入任何字节的未加密音频。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`finishAndSealRecording` 封尾产出 `.lbvault` 密文后、`cancelAndZeroize()` 取消录音时、以及 `stopAndZeroize()` 停止播放或收到 `VaultLifecycleControlling` `< 5ms` 抢占零化信号时，立即对 `InMemoryRingAudioBuffer` 与解码 PCM 环形页执行 `MemoryZeroizer.wipe`。
- **离线单元测试注入边界**：`InMemoryVoiceNoteTests` 注入虚拟 PCM 音频帧源（免物理麦克风权限），验证 ① 录封完 `.lbvault` 后临时目录 `0` 新建文件且环形缓冲字节全归零；② Apple `AAC-LC 256kbps` 与跨端 `Opus 48kHz` 测试向量在 `InMemoryVoiceNotePlayer` 中 100% 双向内存解密解码通过。
