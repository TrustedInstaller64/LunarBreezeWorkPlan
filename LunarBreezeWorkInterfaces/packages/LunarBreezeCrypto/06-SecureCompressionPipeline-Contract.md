# `06-SecureCompressionPipeline` · 分层安全无损压缩与防压缩炸弹管线契约

> **核心定位**：统一承载全栈四类高收益压缩场景，严格遵循**「先在锁页 `SecureBuffer` 内压缩 -> 后粗桶填充（L3 场景）-> 最后硬件 AEAD 加密」**顺序铁律，同时彻底豁免实时单条短聊天（`< 1KB`）与已压缩媒体以杜绝压缩侧信道及 iOS NSE `24MB` 爆内存风险。

## 对应未来源码文件（`Sources/LunarBreezeCrypto/Compression/`）
- `CompressionProfile.swift` — 四类受控压缩档位、窗口上限与解压硬配额定义
- `SecureZstdCodec.swift` — 绑定自定义 `SecureBuffer` 内存分配器的 `Zstandard (zstd)` 实时/分块编解码器
- `TransparentMimeWhitelist.swift` — 云盘透明压缩源文件白名单纯函数判定器
- `ColdArchiveHeavyCompressor.swift` — 专供管理员全库离线冷备份包的 `LZMA2 (7z)` / `zstd --ultra (level 22)` 流式重压缩器

## Swift 6 公开接口契约
```swift
public enum SecureCompressionProfile: Sendable, Equatable {
    /// 场景 1：合并转发记录包（FORWARD_BUNDLE）—— 窗口 <= 128 KiB，硬解压上限 2 MiB，压缩后执行 1KiB/4KiB 粗桶填充。
    case mergeForwardBundle
    /// 场景 2：服务端 L4 结构化大列（Wiki blocks_json、多维表 cells_json、审批大表单 form_data_json）—— zstd level 3，硬解压上限 16 MiB。
    case structuredL4JSONColumn
    /// 场景 3：云盘上传白名单未压缩源文件（.log/.csv/.json/.txt/.wav/.bmp/.tsv/.xml/.md）—— 按 .lbvault 分块透明 zstd 压缩。
    case driveTransparentSourceChunk(maxChunkBytes: Int)
    /// 场景 4：管理员导出全库离线冷备份包（PG 快照 + .lbvault 归档元数据）—— 后台流式 LZMA2 (7z) 或 zstd --ultra 极限重压缩。
    case offlineColdBackupHeavyArchive
}

public protocol SecurePayloadCompressing: Sendable {
    /// 判定云盘上传文件是否应开启透明分块 zstd 压缩（已压缩的 JPEG/HEIC/MP4/AAC/Opus/ZIP/DOCX/XLSX 恒返 false）。
    static func shouldTransparentlyCompressDriveFile(fileExtension: String, mimeType: String) -> Bool

    /// 在受保护锁页内存中执行压缩；若压缩后体积 >= 原体积（不可压缩高熵数据），自动标记直通不膨胀。
    func compress(
        plaintext: borrowing SecureBuffer,
        profile: SecureCompressionProfile
    ) throws(CryptoError) -> (codec: VaultCompressionCodec, output: SecureBuffer)

    /// 严格按 profile 对应的硬上限流式解压，一旦输出字节触及配额立即中止清零并抛出 .decompressionLimitExceeded（100% 免疫 Zstd/LZMA 炸弹）。
    func decompress(
        compressed: Data,
        codec: VaultCompressionCodec,
        profile: SecureCompressionProfile
    ) throws(CryptoError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- **实时短聊天零压缩不变量**：普通单条聊天文本（`MessageType.text`）**严禁调用任何压缩器**，恒走 `DeterministicBucketPadder.pad(..., 256)` 直封 AEAD。
- **锁页自定义分配器不变量**：`zstd` / `LZMA2` 的内部工作字典上下文（`ZSTD_customMem` / `ISzAlloc`）必须 100% 挂载至 `mmap + mlock + MADV_DONTDUMP` 分配回调，严禁退回普通 `malloc` 在未锁页堆上遗留明文字典滑窗！
- **粗桶抗侧信道不变量**：`mergeForwardBundle` 压缩完成后，必须补齐至 `1024B`（`<= 16KB` 时）或 `4096B`（`> 16KB` 时）粗分桶边界后再执行 AEAD 加密。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：每一次 `compress` / `decompress` 结束的 `defer` 块内，自定义分配器分配的全部字典工作页立即执行 `memset_s` / `explicit_bzero` 再 `munmap`。
- **测试注入边界**：`CompressionBombDefenseTests` 必测喂入 `1 KiB -> 100 MiB` 恶意高倍率全零 `zstd` 与 `LZMA2` 压缩炸弹，断言内存分配峰值严格卡死在 `profile` 硬上限（如 `2 MiB`）以内并毫秒级返回 `.decompressionLimitExceeded`。
