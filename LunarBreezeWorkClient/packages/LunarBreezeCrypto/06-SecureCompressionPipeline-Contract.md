# `06-SecureCompressionPipeline` · 分层安全无损压缩与防压缩炸弹管线契约

> **核心定位**：统一承载全栈四类高收益压缩场景，严格遵循**「先在锁页 `SecureBuffer` 内压缩 -> 后分桶填充（L3 转发包 `1KB/4KB`、L4 JSON 列 `256B/1KB`）-> 最后硬件 AEAD 加密」**顺序铁律；离线冷备全程在**密文域**对快照/索引流做外层 `zstd --ultra` 压缩、高熵 `.lbvault` 块直通写入（免 `mlock` 百兆明文字典）；彻底豁免实时单条短聊天（`< 1KB`）与已压缩媒体。

## 对应未来源码文件（`Sources/LunarBreezeCrypto/Compression/`）
- `CompressionProfile.swift` — 四类受控压缩档位、窗口上限与解压硬配额定义
- `CompressedSecurePayload.swift` — `~Copyable` 压缩输出容器（消灭 Tuple 含 `~Copyable` 编译错误）
- `SecureZstdCodec.swift` — 绑定自定义 `SecureBuffer` 内存分配器（`<= 128KB` 窗口）的 `Zstandard (zstd)` 编解码器
- `TransparentMimeWhitelist.swift` — 云盘透明压缩源文件白名单纯函数判定器
- `ColdCipherArchivePacker.swift` — 专供管理员全库离线冷备的密文域外层 `zstd --ultra` 归档打包与验签解包器（内存 `0` 明文字典）

## Swift 6 公开接口契约
```swift
public enum SecureCompressionProfile: Sendable, Equatable {
    /// 场景 1：合并转发记录包（FORWARD_BUNDLE）—— 窗口 <= 128 KiB，硬解压上限 2 MiB，压缩后执行 1KiB/4KiB 粗桶填充。
    case mergeForwardBundle
    /// 场景 2：服务端 L4 结构化大列（Wiki blocks_json、多维表 cells_json、审批大表单 form_data_json）—— zstd level 3，硬解压上限 16 MiB，压缩后统一执行 256B(<=4KB)/1024B(>4KB) 分桶填充防长度预言机。
    case structuredL4JSONColumn
    /// 场景 3：云盘上传白名单未压缩源文件（.log/.csv/.json/.txt/.wav/.bmp/.tsv/.xml/.md）—— 按 .lbvault 分块透明 zstd 压缩。
    case driveTransparentSourceChunk(maxChunkBytes: Int)
    /// 场景 4：全库离线冷备密文域外层归档 —— 对已加密 PG 快照与索引流执行外层 zstd --ultra，对高熵 .lbvault 块零解压直通写入。
    case offlineColdCipherArchive
}

/// 非拷贝压缩结果结构体（Swift 6.4 严禁将 ~Copyable SecureBuffer 放入 Tuple 返回值）。
public struct CompressedSecurePayload: ~Copyable, Sendable {
    public let effectiveCodec: VaultCompressionCodec // 单块不可压缩高熵数据自动回退 .none
    public let buffer: SecureBuffer
    public init(effectiveCodec: VaultCompressionCodec, buffer: consuming SecureBuffer)
}

public protocol SecurePayloadCompressing: Sendable {
    /// 判定云盘上传文件是否应开启透明分块 zstd 压缩（已压缩的 JPEG/HEIC/MP4/AAC/Opus/ZIP/DOCX/XLSX 恒返 false）。
    static func shouldTransparentlyCompressDriveFile(fileExtension: String, mimeType: String) -> Bool

    /// 在受保护锁页内存中执行压缩（含场景 1/2 自动分桶填充）；若压缩后体积 >= 原体积自动回退 .none。
    func compress(
        plaintext: borrowing SecureBuffer,
        profile: SecureCompressionProfile
    ) throws(CryptoError) -> CompressedSecurePayload

    /// 接收 borrowing SecureBuffer（零 CoW Data 堆残留），严格按 profile 硬上限与可选精确块长流式解压，触及上限立即清零抛 .decompressionLimitExceeded。
    func decompress(
        compressed: borrowing SecureBuffer,
        codec: VaultCompressionCodec,
        profile: SecureCompressionProfile,
        expectedExactOutputBytes: Int?
    ) throws(CryptoError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- **实时短聊天零压缩不变量**：普通单条聊天文本（`MessageType.text`）**严禁调用任何压缩器**，恒走 `DeterministicBucketPadder.pad(..., 256)` 直封 AEAD。
- **锁页自定义分配器与配额安全不变量**：实时 `zstd` 内部工作字典（`<= 128 KiB`）通过 `ZSTD_customMem` 100% 挂载至 `mmap + mlock`（`#if os(Linux)` 附加 `MADV_DONTDUMP`）；离线冷备全程处理密文字节流，不将任何明文装入重型压缩字典，彻底杜绝数百 MiB `mlock` 配额耗尽。
- **L3 & L4 统一填充抗侧信道不变量**：`mergeForwardBundle` 压缩后补齐 `1024B/4096B` 边界；`structuredL4JSONColumn` 压缩后必须补齐 `256B`（`<= 4096B` 时）或 `1024B`（`> 4096B` 时）边界后再执行 L4 AEAD，根除公开表单输入驱动的 CRIME/BREACH 长度侧信道。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：每一次 `compress` / `decompress` 结束的 `defer` 块内，自定义分配器分配的全部字典工作页立即执行 `MemoryZeroizer.wipe` 再 `munmap`。
- **离线单元测试注入边界**：`CompressionBombDefenseTests` 必测喂入 `1 KiB -> 100 MiB` 恶意高倍率全零 `zstd` 炸弹与 `expectedExactOutputBytes` 伪造帧，断言内存分配峰值严格卡在 `profile` 硬上限以内并毫秒级返回 `.decompressionLimitExceeded`；验证 L4 JSON 压缩输出字节数恒为 `256B/1024B` 整数倍。
