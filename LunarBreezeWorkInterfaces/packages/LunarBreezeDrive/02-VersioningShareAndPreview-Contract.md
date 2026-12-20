# `02-VersioningShareAndPreview` · 升版换钥、静态版本分享吊销、`CGDataProvider` PDF 预览与 OnlyOffice（保留备选）契约

## 对应未来源码文件（`Sources/LunarBreezeDrive/Stores/`、`Views/` · 单文件 `<= 300` 行）
- `Stores/DriveShareAndVersionStore.swift` — 多版本列表、每次升版强制生成全新 `32B FileKey` + 新 `storageBlobUUID`、绑定静态 `(boundVersionNo, boundSpaceEpoch)` 的 `#fileKey` 分享创建与显式吊销 `revokeShareLink`
- `Stores/DrivePDFMemoryPreviewCoordinator.swift` — 基于自定义 `CGDataProvider` 直绑借用 `SecureBuffer` 锁页内存的零落盘 PDF 渲染桥接器（引用计数联动 `SecureBuffer` 活跃读者锁页保护）
- `Views/DriveVersionHistorySheet.swift`、`Views/DriveShareLinkSheet.swift`、`Views/DriveInMemoryPreviewSheet.swift`
- `Views/OnlyOfficeWebSheet.swift` — **`[Reserved Option · 保留备选方案：归档保留设计契约，不参与实际项目编码、测试与部署执行]`**

## Swift 6 公开接口契约
```swift
/// 零知识分享创建结果（本地非 Codable 值元组封装）：shareDTO 来自 L0 LunarBreezeModels，fullShareURL 在客户端内存拼接 `#base64url(versionFileKey)`（# 后绝不发往服务端）。
public struct CreatedZeroKnowledgeShare: Sendable, Equatable {
    public let share: DriveShareLinkDTO
    public let fullShareURLWithFragment: URL
}

@MainActor
public protocol DriveShareAndVersioning {
    func listVersions(fileID: Int64) async throws(DriveClientError) -> [DriveFileVersionDTO]

    /// 每次上传同名新版本时，客户端强制由 CSPRNG 重新生成全新随机 32B FileKey 与全新 storageBlobUUID（严禁跨版本复用旧 FileKey）。
    func uploadNewVersionWithFreshFileKey(
        fileID: Int64,
        expectedBaseVersion: Int,
        localPlaintextURL: URL,
        onProgress: @Sendable (ChunkTransferProgress) -> Void
    ) async throws(DriveClientError) -> DriveFileDTO

    /// 回滚至历史版本：因 29B 物理块级 AAD 仅绑定不可变 storageBlobUUID 解耦逻辑版本号，客户端先校检当前干净空间纪元并将目标历史版本的 FileKey 以当前最新 SpaceEpochKey 重封为 rewrappedEncryptedMetaBlob，连同 expectedCurrentVersion 乐观锁提交服务端 CAS 晋升为新头版（零错位恢复且跨纪元 100% 可解）。
    func restoreVersion(
        fileID: Int64,
        targetVersionNo: Int,
        expectedCurrentVersion: Int
    ) async throws(DriveClientError) -> DriveFileDTO

    /// 全三层云盘（PERSONAL / DEPT / SHARED）统一 [L3 E2EE] 静态版本分享（服务端硬禁 WIKI_MEDIA / IM_* 建链，并在事务内精确固化指定 boundVersionNo 以防并发升版 TOCTOU 密钥错配）：
    /// 客户端仅将该静态版本的 FileKey 拼入 URL Fragment `#base64url(fileKey)`，可选提取码以 borrowing SecureBuffer 经轨道二提交由服务端算慢哈希（空缓冲 count == 0 代表无提取码）。
    func createShareLink(
        fileID: Int64,
        boundVersionNo: Int,
        accessCode: borrowing SecureBuffer,
        expireDuration: DurationSeconds
    ) async throws(DriveClientError) -> CreatedZeroKnowledgeShare

    func listShareLinks(fileID: Int64) async throws(DriveClientError) -> [DriveShareLinkDTO]

    /// 显式吊销指定内部分享链接（服务端立即置位 revoked_at，后续凭该 token 换取下载 X-LB-Capability 流票据 100% 拒绝）。
    func revokeShareLink(id: Int64) async throws(DriveClientError)

    /// 消费企业内部分享链接（轨道二已登录态）：提交 token 与可选提取码换取绑定静态版本 boundVersionNo 的只读 X-LB-Capability 流票据，结合客户端 URL `#fragment` 内的静态版本 FileKey 将 .lbvault 解密入锁页 SecureBuffer（原文件移入回收站或链接已吊销立即拒绝）。
    func openSharedFileIntoBuffer(
        token: String,
        accessCode: borrowing SecureBuffer,
        fragmentFileKey: borrowing SecureBuffer
    ) async throws(DriveClientError) -> SecureBuffer

    /// PDF 纯内存安全预览：凭短期 X-LB-Capability 流票据将 .lbvault 解密入锁页 SecureBuffer，由 CGDataProvider(directInfo:size:callbacks:) 直绑 SecureBuffer 内存构造 CGPDFDocument（零磁盘临时文件、零普通 CoW Data 拷贝）。
    func openPDFDocumentBackedBySecureBuffer(
        fileID: Int64,
        versionNo: Int?
    ) async throws(DriveClientError) -> SecureBuffer

    func exportFileAfterConsent(
        fileID: Int64,
        consent: UserExportConsentToken
    ) async throws(DriveClientError) -> URL

    /// [Reserved Option · 保留备选方案，不参与实际项目执行] 原 DEPT / SHARED 服务端 OnlyOffice 在线协同会话入口。
    func requestOnlyOfficeSessionURLReserved(fileID: Int64) async throws(DriveClientError) -> URL
}
```

## 前置条件与安全不变量
- **升版必换全新 `32B FileKey` 与 `storageBlobUUID` 不变量**：对任意文件创建 `v(N+1)` 时，客户端必须重新生成全新随机 `32B FileKey` 与全新物理 `storageBlobUUID`，并用当前空间最新 `SpaceEpochKey` 封装 `encryptedMetaBlob`；已调离部门的员工或仅持有旧版分享链接的访客即便获知 `fileID`，也物理上无法解密后续任何升版内容。
- **静态 `(boundVersionNo, boundSpaceEpoch)` 分享与即时吊销不变量**：`createShareLink` 提交给服务端的请求体严禁包含任何 `FileKey` 字节（仅含 `fileID`、`boundVersionNo`、经轨道二加密的可选提取码原码与 `expireDuration`）；调用 `revokeShareLink(id:)` 或原文件移入回收站后，该分享 `token` 立即失效。
- **PDF `CGDataProviderDirectCallbacks` 直绑锁页内存不变量**：预览 PDF 时严禁写入 `NSTemporaryDirectory()` 或转换构造 `Foundation.Data` 喂给 `PDFDocument(data:)`；必须通过 `CGDataProviderDirectCallbacks`（硬置 `getBytePointer = nil`、仅开放受 `Mutex` 保护的 `getBytesAtPosition`）按页拷贝渲染。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`createShareLink` 解封出的静态版本 `FileKey` 在拼完内存 `URL` 后立即 `zeroizeNow()`；预览 Sheet 关闭或收到 `< 5ms` 锁屏抢占零化信号时，立即在 `SecureBufferCGDataProvider` 的 `Mutex` 锁内同步执行底层 `SecureBuffer.zeroizeNow()` 并置 `isZeroized = true`（虚拟页空壳延后至 `releaseInfo` 终结回调安全释放）。
- **离线单元测试注入边界**：`DriveVersionShareAndPDFPreviewTests` 验证 ① 连续升版 `v1 -> v2` 产出的 `storageBlobUUID` 与加密头 `fileSalt` / `FileKey` 100% 相异，且 `v1` 分享链接无法读取 `v2`；② 发往服务端的创建分享请求报文 0 字节包含 `#fragment` 密钥且调用 `revokeShareLink(id:)` 后访问即返 `403/404`；③ `CGDataProvider` 关闭销毁回调 100% 触发 `SecureBuffer` 物理抹零且文件系统零临时 `.pdf` 残留。
