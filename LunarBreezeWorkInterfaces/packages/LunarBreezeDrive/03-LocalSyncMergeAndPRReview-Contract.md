# `03-LocalSyncMergeAndPRReview` · `3B` 受管热集同步、`SecureBuffer` 三路合并与冲突 PR 三模裁决契约

> **核心交互定位**：以「桌面 `3B` 同加密卷受管热集按需检出（`<= 2GiB` + 关闭同步 `30min` 自动收拢回密文）+ 点击『同步』端侧 `borrowing SecureBuffer` 四类办公文档（`md/xlsx/docx/pptx`）与 `.zip/.tar.gz` 无感三路合并（`.7z` `<= 4 MiB` 流式读头判冲转整版 PR）+ 并发冲突转管理人员 PR（经 L1 `EncryptedCardDispatching` 发卡，`PERSONAL` 硬限本人裁决）三模极简裁决」实现 **服务端 100% 零文档解析（`[L3 E2EE]`）** 与 **100% 零文件损坏**。

## 对应未来源码文件（`Sources/LunarBreezeDrive/Stores/`、`Views/`、`Components/` · 单文件 `<= 300` 行）
- `Stores/DriveSpaceEpochKeyCoordinator.swift` — `DEPT / SHARED` 4/8 槽位后量子纪元信封解封、禁合并 `409` CAS 重生成、`ColdBackupHybridPublicKey` `append-cas` 冷备追加与 `ReadOnlyGrace` 协调器
- `Stores/DriveHotSetCheckoutGuard.swift` — 桌面 `3B` 热集守卫：`O_NOFOLLOW + statfs` 同全盘加密卷校验、`<= 2GiB` 活跃热集 LRU 配额、外部软件关闭同步后 `30min` 空闲收拢回纯密文、退登/`401` 毫秒级 `unlink` 粉碎器
- `Stores/DriveGitLikeSyncStore.swift` — 一键「同步」（及 `lbw /sync`）三分支状态机：全程 `borrowing SecureBuffer` 消费 L0 `ThreeWayMergeOutcome: ~Copyable` 并携带 `uploadSessionID` 消费服务端租约提交 `sync-cas`
- `Stores/DrivePullRequestReviewStore.swift` — PR 列表兜底、`PERSONAL` 盘本人自审硬锁、经 L1 `EncryptedCardDispatching` 投递 `DRIVE_PR_CARD`、以及经 L1 `downloadHistoricalVersionStream` & `downloadPRCandidateStream` 流拉取的三模冲突裁决器
- `Views/DrivePendingSyncBannerView.swift`、`Views/DriveSubmitPRSheet.swift`、`Views/DrivePRReviewDetailView.swift`
- `Components/EligibleReviewerPicker.swift`、`Components/InlineConflictCherryPickCard.swift`

## Swift 6 公开接口契约
```swift
/// 本地同步执行结果（非跨网 Codable 类型，严格遵守 L3 零 Codable 红线）。
public enum DriveSyncExecutionResult: Sendable, Equatable {
    /// 分支 1：远端版本未变，生成全新 32B FileKey + 新 storageBlobUUID 并携带 uploadSessionID 经 sync-cas 直接原子升版为 newVersion。
    case fastForwardUploaded(newVersion: Int)
    /// 分支 2：远端已被抢先更新，客户端拉取远端头版与本地 Base 至 SecureBuffer 完成零冲突三路合并（消费 ThreeWayMergeOutcome.cleanlyMerged），以全新 FileKey + uploadSessionID 原子升版合入同一文件。
    case autoMergedThreeWayAndUploaded(newVersion: Int, summary: String)
    /// 分支 3：命中同单元格/公式偏移/PPT 同页/同子路径冲突，引导用户提交 PR（PERSONAL 盘 eligibleReviewers 恒锁死为 [authorUserID]）。
    case conflictRequiresPullRequest(
        fileID: Int64,
        baseVersion: Int,
        latestRemoteVersion: Int,
        conflicts: [DriveConflictItemDTO],
        eligibleReviewers: [DriveEligibleReviewerDTO]
    )
}

@MainActor
public protocol DriveLocalSyncAndPRReviewing {
    /// 桌面端活跃编辑热集硬上限：2 GiB（2_147_483_648 字节），且外部编辑器关闭并同步完成后满 30 分钟自动零字节覆写 unlink 收拢回纯密文。
    static var maxDesktopHotWorkingSetBytes: Int64 { get }
    static var idleAutoReclaimSeconds: Int { get } // 1_800 (30min)

    /// 推进 DEPT 或 SHARED 空间纪元（禁合并 409 CAS），成功后自动用 ColdBackupHybridPublicKey 调 append-cas 追加冷备帧。
    func rotateDriveSpaceEpoch(
        space: DriveSpaceType,
        deptID: Int64?
    ) async throws(DriveClientError) -> UInt32

    #if os(macOS) || os(Linux) || os(Windows)
    /// 桌面端按需检出至 ~/LunarBreezeDrive/<tenantShortID>/：
    /// 强制执行 O_NOFOLLOW 防软链逃逸 + statfs 校验与主库处于同一已启用 FileVault/BitLocker/LUKS 全盘加密物理卷，并受 <= 2GiB 热集配额与 30min 空闲自动收拢管控。
    func openInExternalNativeApplication(
        fileID: Int64,
        pinLocally: Bool
    ) async throws(DriveClientError) -> URL

    /// 扫描并回收已关闭外部进程且同步完成满 30min 的干净检出文件（先零字节覆写再 unlink，恢复纯 .lbvault 密文态）。
    func reclaimIdleSyncedHotSetEntries() async throws(DriveClientError) -> Int

    /// 一键同步本地修改：
    /// 四类办公文档（md/xlsx/docx/pptx）全程以 borrowing SecureBuffer 调用 L0 StructuredDocumentThreeWayMerging.mergeThreeWay 消费 ThreeWayMergeOutcome: ~Copyable；压缩包调用 L1 mergeArchiveSubpathsThreeWay（全借用 SecureBuffer：.zip/.tar.gz 无冲突内存重打包，.7z 流式读头 <= 4 MiB 判冲转整版 PR）；升版提交 sync-cas 强制携带 uploadSessionID 消费服务端第 35 表分片租约。
    func syncLocalChanges(fileID: Int64) async throws(DriveClientError) -> DriveSyncExecutionResult
    #endif

    /// PR 列表查询兜底（供云盘 PR 待审中心或离线漏收 IM 卡片时按空间与状态筛选拉取）。
    func listPullRequests(
        spaceType: DriveSpaceType?,
        status: DrivePullRequestStatus?
    ) async throws(DriveClientError) -> [DrivePullRequestDTO]

    /// 提交冲突合并请求（PR）：
    /// 1. 先将候选修改版以全新 32B FileKey 分片上传取得 candidateUploadSessionID 租约，创建 PR 时强制携带该 uploadSessionID 供服务端事务原子核销租约；
    /// 2. 当 spaceType == .personal 时，selectedReviewerIDs 强制锁定为本人 [authorUserID]（硬禁 ADMIN 超管介入）；
    /// 3. 创建成功后通过 L1 EncryptedCardDispatching（零横向 import LunarBreezeMessaging）向所选审核人投递加密 DRIVE_PR_CARD 互动卡片（深链指向 AppRoute.drivePullRequest(prID:)）。
    func submitConflictPullRequest(
        fileID: Int64,
        baseVersion: Int,
        candidateUploadSessionID: UUID,
        conflicts: [DriveConflictItemDTO],
        selectedReviewerIDs: [Int64],
        authorNote: String
    ) async throws(DriveClientError) -> DrivePullRequestDTO

    /// 模式 ①（桌面 + iOS/Android 移动端通用逐项勾选裁决）：
    /// 移动端或未检出异机通过 L1 FileChunkTransferring.downloadHistoricalVersionStream（拉取 baseVersion）与 downloadPRCandidateStream（拉取 PR 候选流）及当前主版流直接解入锁页 SecureBuffer，调用 L0 synthesizeResolvedDocument 合成定稿，换全新 32B FileKey + 新 uploadSessionID 原子 CAS 合入关闭 PR。
    func resolvePRByInlineCherryPick(
        prID: Int64,
        decisionsByConflictID: [String: Bool],
        reviewNote: String
    ) async throws(DriveClientError) -> DriveFileDTO

    /// 模式 ②（桌面 + 移动端通用整版采纳或驳回）：
    /// 因 .lbvault 的 29B 物理块 AAD 仅绑定不可变 storageBlobUUID 解耦逻辑版本号，整版采纳 PR 时审核端先校验 expectedCurrentHeadVersion 防审核期间主分支并发升版盲覆，再以 pr.spaceEpoch 解封 pr.prEncryptedMetaBlob 取出候选 FileKey 并用当前空间最新干净 SpaceEpochKey（mergedSpaceEpoch）重封为 mergedEncryptedMetaBlob 提交，服务端对 prHeadStorageUUID 执行 O(1) 物理指针切换晋升为新主版本（免重传整包大文件且跨纪元轮换 100% 可解）。
    func resolvePRWholeDecision(
        prID: Int64,
        acceptPRWholeFile: Bool,
        expectedCurrentHeadVersion: Int,
        mergedSpaceEpoch: UInt32?,
        mergedEncryptedMetaBlob: Data?,
        reviewNote: String
    ) async throws(DriveClientError) -> DrivePullRequestDTO

    #if os(macOS) || os(Linux) || os(Windows)
    /// 模式 ③（重版式如 PPT 同页冲突）：在 O_NOFOLLOW + statfs 同加密卷对比沙盒借外部 Office 定稿后，携带全新 32B FileKey 与 uploadSessionID 合入关闭 PR。
    func exportPRPairForExternalComparison(prID: Int64) async throws(DriveClientError) -> (mainURL: URL, prCandidateURL: URL)
    func finalizePRWithExternalMergedFile(
        prID: Int64,
        finalizedLocalURL: URL,
        reviewNote: String
    ) async throws(DriveClientError) -> DriveFileDTO
    #endif
}
```

## 前置条件与安全不变量
- **`3B` 双向逐级 `O_NOFOLLOW` 同加密卷热集与 `ftruncate(0)` 粉碎不变量**：桌面端检出写出与同步读回**双向**必须从受管根 fd 逐级执行 `openat(..., O_NOFOLLOW)` 与 `statfs` `f_fsid` 同全盘加密卷校验（防软链逃逸与本地换软链骗传私钥）；活跃明文热集总字节硬锁 `<= 2 GiB`，外部编辑器关闭且同步完毕满 `30min` 先 `ftruncate(fd, 0)` 断同卷硬链再覆写 `unlink` 收拢（保留加密轻量墓碑锚点供迟延保存自愈拉取 Base）；收到退登、切号或 `401 / 410` 设备吊销信号时同样执行 `ftruncate(0)` + 覆写 `unlink` 粉碎全租户工作树（Windows 独占锁项登记启动第 0 步补删队列）。
- **租约原子核销与零横向依赖发卡不变量**：`sync-cas` 与 `submitConflictPullRequest` 必须携带有效 `uploadSessionID` 消费第 35 表分片租约（悬空孤儿块由服务端定时 GC 清除）；PR 通知卡统一委派 L1 `EncryptedCardDispatching` 投递 `MessageType.drivePRCard`，严禁 `import LunarBreezeMessaging`；同时提供 `listPullRequests(spaceType:status:)` 确保不依赖聊天卡片也能 100% 闭环处理所有待审 PR。
- **`PERSONAL` 盘纯本人自裁决与防跨空间泄密不变量**：`PERSONAL` 空间 PR 的 `selectedReviewerIDs` 恒等于 `[authorUserID]`，客户端与服务端双重**硬禁 `ADMIN` 超管出现在候选列表或介入裁决**；`DEPT / SHARED` 空间可选审核人必须同时满足拥有该空间访问权且具备管理/负责身份。
- **异机流拉取、整包内存配额降级与 `29B` 物理块 AAD `O(1)` 整版晋升不变量**：移动端或异机裁决时，全程通过 L1 `downloadHistoricalVersionStream` 与 `downloadPRCandidateStream` 凭短期 `X-LB-Capability` 将 `.lbvault` 解入锁页 `SecureBuffer`（移动端不建常驻明文盘，合并核内部额外工作集 `< 20 MiB`；超大单包明文超移动端 `32 MiB` / 桌面端 `128 MiB` 内存合并阈值或压缩包 `supportsInlinePick == false` 时自动路由至模式 ② 整版裁决）；模式 ② 整版采纳依托 `29B` 块 AAD 解耦逻辑 `versionNo` 与 `prEncryptedMetaBlob` 跨纪元重封，`O(1)` 切换后 100% 通过块级 AEAD 验签。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`mergeThreeWay` 与 `synthesizeResolvedDocument` 借用的 Base / RemoteMain / Candidate `SecureBuffer` 以及 `ThreeWayMergeOutcome.cleanlyMerged` 产出的 `mergedBuffer` 在分片加密上传完结或关闭 PR 裁决页的 `defer` 内立即 `zeroizeNow()`，亮屏 RAM Dump 普通 ARC 堆 0 字节办公文档明文。
- **离线单元测试注入边界**：`DriveLocalSyncAndPRReviewTests` 验证 ① 软链目录检出与超 `2 GiB` 热集检出 100% 拦截，模拟空闲满 `30min` 自动收拢 `unlink`；② 双人改同一 `.xlsx` 不同单元格消费 `ThreeWayMergeOutcome: ~Copyable` 携带 `uploadSessionID` 无感升版；③ `PERSONAL` 盘冲突传入 `ADMIN` `userID` 100% 抛 `.personalSpaceReviewerMustBeSelf`；④ 模拟手机端经 Mock `downloadHistoricalVersionStream` + `downloadPRCandidateStream` 完成模式 ① 勾选合成与模式 ② `O(1)` 整版晋升且 `29B` AAD 解密 100% 验签通过、L1 `EncryptedCardDispatching` 精确捕获 1 张 `DRIVE_PR_CARD`。
