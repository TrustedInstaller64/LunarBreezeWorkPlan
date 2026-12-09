# `ServerDrive` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：`SHARED / DEPT / PERSONAL / WIKI_MEDIA / IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT` 六大空间物理隔离、**仅本地加密 POSIX 挂载卷（`LocalPOSIXBlobBackend`，零外部 S3 容器依赖）**、`.lbvault`（`"LBVE"` `39B` 帧头 + 白名单未压缩源文件分块 `zstd` 透明压缩标志）`4MB` 分片断点续传（上限 `2GB / 4096` 片）与 `Hummingbird 2` `AsyncSequence<ByteBuffer>` 零内存缓冲流式读写、**`IM_*` 与 `PERSONAL` 空间强制 `X-LB-Blind-Pubkey / Ts / Sig` 无状态盲签通道（访问日志零 `user_id`）**、同名多版本、目录移动防环、级联回收站、以及仅限 `DEPT / SHARED` 的 OnlyOffice JWT 签名回调。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：严禁将原始文件名拼入服务器物理磁盘路径（落盘文件名恒为 `<uuid>.lbvault`，防路径穿越与磁盘文件名泄密）；`PERSONAL` 空间严禁接入服务端 OnlyOffice 解密预览；所有下载强制附加 `X-Content-Type-Options: nosniff` 与 `Content-Disposition: attachment`。

## 本包内分模块契约文件
1. `01-LBVaultStreamAndBlindHeaderAuth-Contract.md` — `.lbvault` 零缓冲分片流、`BlobStorageBackend` 与盲化签名头鉴权契约
