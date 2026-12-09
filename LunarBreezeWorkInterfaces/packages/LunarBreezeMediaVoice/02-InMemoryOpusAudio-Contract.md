# `02-InMemoryOpusAudio` · 内存环形缓冲 `AAC-LC 48kHz 256kbps` 高清语音条录制与播放契约

## 对应未来源码文件（`Sources/LunarBreezeMediaVoice/AudioCapture/`）
- `InMemoryRingAudioBuffer.swift` — 固定容量锁页内存环形缓冲（零 `/tmp` 明文临时音频文件）
- `HighBitrateAACVaultRecorder.swift` — 麦克风 `48kHz` 全频带采集，主力经 **`AAC-LC 48kHz @ 256kbps`**（Apple `AudioToolbox` / Android `MediaCodec` / 桌面 `libfdk-aac`，保留 `Opus 510kbps` 备用协商档）编码直写 `.lbvault` 密文流
- `InMemoryAudioPlayer.swift` — `.lbvault` 内存流式解密播放（同步供 GUI 与 `lbw /play` 使用）

## Swift 6 公开接口契约
```swift
public struct RecordedEncryptedVoice: ~Copyable, Sendable {
    public let encryptedVaultData: Data
    public let fileKey: SecureBuffer
    public let durationMs: Int
    public let waveformSamples: [UInt8]
    public let liveTranscript: String?
}

public protocol VoiceAudioCapturing: Sendable {
    func beginRecording(localeIdentifier: String, onLevelUpdate: @Sendable (UInt8) -> Void) async throws(VoiceError)
    func finishAndSealRecording() async throws(VoiceError) -> RecordedEncryptedVoice
    func cancelAndZeroize() async
}

public protocol VoiceAudioPlaying: Sendable {
    func playEncryptedInMemory(vaultBytes: Data, fileKey: borrowing SecureBuffer) async throws(VoiceError)
    func stopAndZeroize() async
}
```
