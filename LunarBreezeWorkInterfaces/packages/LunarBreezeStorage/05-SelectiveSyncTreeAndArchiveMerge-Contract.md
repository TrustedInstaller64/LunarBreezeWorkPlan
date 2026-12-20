# `05-SelectiveSyncTreeAndArchiveMerge` · `3B` 受管同步热集、同加密卷防护与无 UI 云盘 CAS 三路合并契约

> **平台安全边界（`3B` 企业直发受管热集）**：本地同步工作树 `~/LunarBreezeDrive/<tenantShortID>/<space>/` **仅在已通过第 0 步全盘加密（FileVault / BitLocker / LUKS）硬门禁的桌面端（macOS / Windows / Linux GUI & `lbw` CLI）按需检出激活**，严格执行 **`<= 2GiB` 活跃热集硬配额**、**外部编辑器关闭且同步完成后 `30min` 自动收拢销毁明文**，以及 **`O_NOFOLLOW + fstatfs` 强验与本地密文库同处单一加密物理卷 `f_fsid`**。移动端（iOS / iPadOS / visionOS / Android）**禁建任何常驻明文同步目录**，严格维持 `lbvault://` 纯内存预览与锁页 `SecureBuffer` 手机端秒批 PR。

## 对应未来源码文件（`Sources/LunarBreezeStorage/DriveSyncTree/`）
- `SameEncryptedVolumeGuard.swift` — `open(..., O_NOFOLLOW | O_CLOEXEC)` + `fstatfs` 校验检出目标路径与本地密文库 `f_fsid` 物理卷号一致（彻底封死软链逃逸至明文 FAT32/exFAT 外置 U 盘）
- `SelectiveSyncWorkspaceManager.swift` — `~/LunarBreezeDrive/` 初始化（写 `.metadata_never_index`、`0o700`）、过滤 `~$*` / `.~lock.*` 临时锁文件、`<= 2GiB` 活跃热集 LRU 配额管控与外部软件关闭 + 同步完成后 `30min` 自动收拢回收器
- `EncryptedBaseSnapshotStore.swift` — 在 `CompanyRuntimeCache` 本地密文区冻结每个检出文件的 `(fileID, baseVersion, baseSHA384, encryptedBaseVaultURL)` 加密基准快照
- `ArchiveSubpathThreeWayMerger.swift` — 零明文临时盘的压缩包合并判冲器：对 `.zip / .tar.gz` 在锁页 `SecureBuffer` 内执行子路径级无冲突三路重打包；对 `.7z` 仅在锁页 `SecureBuffer` 内流式读取头部目录（`<= 4 MiB`，遇固实压缩头或加密头直接安全兜底）提取变更清单转整版冲突 PR（不引入重型 `CLzmaSDK` 固实压缩编码器）
- `HeadlessDriveCASSyncEngine.swift` — 下沉至 L1 的无 UI 云盘 CAS + 四类办公文档与 `.zip/.tar.gz` `borrowing SecureBuffer` 三路合并（`.7z` `<= 4 MiB` 流式读头判冲转整版 PR）引擎（供 Apple GUI 与 `lbw /sync` 同核零重复复用）
- `WorkspaceSecureShredder.swift` — 退登/切号/`401` 设备吊销毫秒级 `unlink` 粉碎器与 Windows 句柄独占锁启动第 0 步持久化补删队列（`PendingShredJournal`）

## Swift 6 公开接口契约
```swift
public struct CheckedOutSyncEntry: Sendable, Equatable {
    public static let maxActiveHotsetBytes: Int64 = 2_147_483_648 // 2 GiB 硬上限
    public static let postSyncAutoCollapseDelay = DurationSeconds(rawValue: 1_800) // 30 min 自动收拢销毁明文

    public let fileID: Int64
    public let spaceType: DriveSpaceType
    public let localPlaintextURL: URL
    public let baseVersion: Int
    public let basePlaintextSHA384: Data
    public let plaintextSizeBytes: Int64
    public let isPinnedFolderOrFile: Bool
    public let hasUnsyncedLocalEdits: Bool
    public let lastSyncedAndClosedAtEpochMs: Int64?
}

public enum ArchiveMergeOutcome: ~Copyable, Sendable {
    /// 仅限 .zip / .tar.gz 且包内修改子路径完全正交无冲突时，在锁页 SecureBuffer 内直接合成重打包字节流（0 明文磁盘 URL 落盘）。
    case cleanlyRepacked(repackedArchiveBuffer: SecureBuffer, modifiedSubpaths: [String])
    /// 同改包内同一子文件路径（按 Unicode NFC + lowercased 大小写不敏感判冲）、单包实吐解压总长 > 256 MiB，或格式为 .7z（大包仅 Range 读首 32B + 尾 <= 4 MiB NextHeader 判冲，遇固实压缩/加密头直接安全兜底）时，提取 supportsInlinePick == false 的冲突清单转整版 PR 裁决。
    case conflictsOrSafetyFallbackToPR(items: [DriveConflictItemDTO])
}

public protocol SelectiveSyncTreeManaging: Sendable {
    #if os(macOS) || os(Linux) || os(Windows)
    /// 将本地已缓存的密文 .lbvault（encryptedVaultURL）经 O_NOFOLLOW + fstatfs 同加密物理卷校验与 <= 2GiB 热集配额核验后，
    /// 解密检出至 ~/LunarBreezeDrive/ 并冻结加密 Base 基准快照，供外部原生 Office / 编辑器直接编辑。
    func checkoutForLocalEditing(
        file: DriveFileDTO,
        encryptedVaultURL: URL,
        fileKey: borrowing SecureBuffer,
        pinPermanently: Bool
    ) async throws(StorageError) -> CheckedOutSyncEntry

    func listDirtyEntriesPendingSync(tenantHash: String) async throws(StorageError) -> [CheckedOutSyncEntry]

    /// 扫描已完成同步且无外部编辑器打开句柄满 30min（1800s）的热集文件，自动销毁本地明文文件回退为纯 .lbvault 密文态。
    @discardableResult
    func collapseIdleSyncedEntries(nowEpochMs: Int64) async throws(StorageError) -> Int

    /// 压缩包纯锁页内存三路合并与判冲（彻底移除明文磁盘 URL 入参；不做包内套娃递归合并；单包解压总长 > 268_435_456 字节自动转 PR；.zip/.tar.gz 无冲突时内存重打包，.7z 仅流式读头 <= 4 MiB 判冲转整版 PR）。
    func mergeArchiveSubpathsThreeWay(
        archiveExtension: String,
        baseArchive: borrowing SecureBuffer,
        remoteArchive: borrowing SecureBuffer,
        localArchive: borrowing SecureBuffer
    ) async throws(StorageError) -> ArchiveMergeOutcome
    #endif

    /// 启动第 0 步优先执行：排空上次退登/吊销时因外部软件（如 Windows EXCEL.EXE 独占句柄锁）未能即时删除的持久化待粉碎日志队列。
    func replayPendingStartupShredJournal() async throws(StorageError)

    /// 退登、切号或收到 401 单设备吊销时：毫秒级 unlink 移除该租户全部本地受管热集与 Base 快照（句柄占用项自动写入启动第 0 步补删队列）。
    func shredTenantSyncWorkspace(tenantHash: String) async throws(StorageError)
}

public enum DriveCASCommitAttemptResult: Sendable, Equatable {
    case committed(newVersion: Int)
    /// 命中服务端 LB-DRIVE-CAS-409，返回远端当前最新版本号以触发本机三路合并。
    case baseVersionConflict(latestRemoteVersion: Int)
}

public enum HeadlessDriveSyncOutcome: Sendable, Equatable {
    case fastForwardCommitted(newVersion: Int)
    case autoMergedThreeWayAndCommitted(newVersion: Int, summary: String)
    case conflictsRequirePullRequest(latestRemoteVersion: Int, conflicts: [DriveConflictItemDTO])
}

/// 承载本地存储/合并错误与上层注入网络回调错误 E（如 401 设备吊销、LB-EPOCH-DIRTY-409 脏纪元写屏障）的零擦除联合错误。
public enum DriveSyncScopedError<E: Error>: Error, Sendable {
    case storage(StorageError)
    case remote(E)
}

/// 由上层注入的网络 CAS 提交与远端主版拉取泛型 Typed Throws 回调（保持 LunarBreezeStorage 零网络包耦合且 100% 保留上层强类型错误）。
public struct DriveRemoteCASCallbacks<RemoteError: Error>: Sendable {
    public let tryCommitEncryptedVault: @Sendable (_ candidateEncryptedVaultURL: URL, _ expectedBaseVersion: Int) async throws(RemoteError) -> DriveCASCommitAttemptResult
    /// CAS 409 时流式拉取远端最新主版并直接解密入锁页 SecureBuffer（0 临时明文落盘）。
    public let fetchRemoteMainIntoBuffer: @Sendable (_ latestRemoteVersion: Int) async throws(RemoteError) -> SecureBuffer

    public init(
        tryCommitEncryptedVault: @escaping @Sendable (_ candidateEncryptedVaultURL: URL, _ expectedBaseVersion: Int) async throws(RemoteError) -> DriveCASCommitAttemptResult,
        fetchRemoteMainIntoBuffer: @escaping @Sendable (_ latestRemoteVersion: Int) async throws(RemoteError) -> SecureBuffer
    )
}

/// 下沉至 L1 的无 UI 云盘 CAS 同步器协议：按次调用 makeFreshFileKey 现生全新随机 32B FileKey（杜绝首轮 Fast-Forward 409 后三路合并新包复用同一密钥），供 Apple GUI 与 `lbw /sync` 同核复用。
public protocol HeadlessDriveCASSyncing: Sendable {
    func syncCheckedOutEntry<RemoteError: Error>(
        entry: CheckedOutSyncEntry,
        baseFileKey: borrowing SecureBuffer,
        makeFreshFileKey: @Sendable () throws(CryptoError) -> SecureBuffer,
        documentMerger: any StructuredDocumentThreeWayMerging,
        remoteCallbacks: DriveRemoteCASCallbacks<RemoteError>
    ) async throws(DriveSyncScopedError<RemoteError>) -> HeadlessDriveSyncOutcome
}
```

## 前置条件与安全不变量
- **双向逐级 `openat(..., O_NOFOLLOW) + fstatfs` 同加密卷与 `ftruncate(0)` 断硬链铁律**：`checkoutForLocalEditing` 检出写出与 `syncCheckedOutEntry` 同步读回**双向**必须从受管根 fd 逐级执行 `openat(..., O_NOFOLLOW | O_CLOEXEC)` + `S_ISREG` + `fstatfs` `f_fsid` 同卷校验（Windows 逐级拦截 Reparse Point / Junction），彻底封死检出后换软链骗传宿主机 `~/.ssh` 私钥及指向外置未加密 U 盘；退登/`401` 粉碎与 `30min` 自动收拢必须先对打开的 `O_NOFOLLOW` fd 执行 `ftruncate(fd, 0)`（斩断同卷硬链接 `st_nlink > 1` 明文残留）再覆写/`unlink`，且 `30min` 收拢在加密库保留轻量 `(fileID, subpath, lastBaseVersion, sha384)` 墓碑锚点供 `open-read-close` 编辑器迟延保存时无损拉回 Base。
- **`<= 2GiB` 活跃配额与 `30min` 自动收拢不变量**：同一租户在 `~/LunarBreezeDrive/` 下检出的明文总字节数硬上限为 `2 GiB`（超限先自动收拢无脏改未固定旧项，仍不足则抛 `.activeHotsetQuotaExceeded`）；任何未勾选永久固定的文件在外部编辑进程关闭句柄且同步上云满 `30min` 后自动 `unlink` 收拢回纯 `.lbvault`；创建根目录首步必写 `.metadata_never_index` 并过滤 `~$*`、`.~lock.*`、`*.tmp`、`.DS_Store`、`Thumbs.db`。
- **零明文临时盘压缩包策略（`.zip/.tar.gz` 内存重打包 vs `.7z` 读头转 PR）与升版换钥不变量**：`mergeArchiveSubpathsThreeWay` 全程仅借用 `borrowing SecureBuffer`（硬禁生成 `/tmp` 明文包副本）；`.zip / .tar.gz` 子路径正交且总长 `<= 256 MiB` 时产出 `.cleanlyRepacked`，`.7z`（流式读头 `<= 4 MiB` 判冲或固实/加密头兜底）、超 `256 MiB` 或同子路径冲突时 100% 返回 `.conflictsOrSafetyFallbackToPR`；`HeadlessDriveCASSyncing` 每次升版必须使用全新随机 `32B freshUploadFileKey` 封装新 `.lbvault`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`HeadlessDriveCASSyncing` 三路合并期间加载的 `baseBuffer`、`remoteMainBuffer`、`localModifiedBuffer` 与 `mergedBuffer` 均驻留于 `SecureBuffer`，封装完新 `.lbvault` 后的同一栈帧 `defer` 内立即 `zeroizeNow()`；退登或收到 `401` 吊销时毫秒级执行 `unlink`（Windows 若遇 `ERROR_SHARING_VIOLATION` 独占句柄锁则原子登记至加密 `PendingShredJournal`，并在下次进程启动第 0 步 `replayPendingStartupShredJournal()` 强制补删）。
- **离线单元测试注入边界**：单测注入隔离沙盒与模拟跨卷 `f_fsid` 探针，验证 ① 软链指向异卷路径 100% 抛出 `.crossFilesystemOrSymlinkEscapeBlocked`；② 检出超出 `2 GiB` 自动触发空闲项 LRU 收拢及超额阻断；③ 模拟 `CAS 409` 下 `HeadlessDriveCASSyncing` 调用 `StructuredDocumentThreeWayMerging` 完成 `.xlsx` 异格无感合并与同格冲突转 PR；④ 模拟文件句柄占用写入 `PendingShredJournal` 并在重启第 0 步 100% 补删干净。
