# `01-SpaceACLHeartbeatAndOptimisticDoc` · 空间 ACL、文档树、心跳锁释放与 `Int64` 乐观锁块冲突契约

## 对应未来源码文件（`Sources/ServerWiki/`）
- `WikiSpaceAndACLService.swift` — 空间 CRUD、`wiki_space_acl` 成员权限 CRUD、`wiki:admin` 门禁与供 `ServerDrive` 桥接的 `canUserReadWikiSpace` 实时判定器（单文件 `<= 280` 行）
- `WikiTreeAndCommentService.swift` — 文档树新建、父链防环移动、级联删除与 `wiki_comment` L4 密文评论 CRUD（单文件 `<= 270` 行）
- `WikiOptimisticDocService.swift` — L0 XSS 净化、L4 `zstd + 256B/1024B` 填充 + `HLCInt64IDGenerator` 主键 AAD 加密、统一 `Int64` `expectedVersion` 乐观锁保存（零 `forceOverwrite`，失配组装 `WikiConflictPayloadDTO`）与 `wiki_revision` 列表/回滚器（单文件 `<= 330` 行）
- `WikiPresenceLockService.swift` — `45s` TTL 同屏编辑者心跳获取续期与显式 `releaseHeartbeatLock` 立即释放服务（单文件 `<= 190` 行）
- `WikiController.swift` — `/api/wiki/*` 路由装配（单文件 `<= 290` 行）

## Swift 6 公开接口契约
```swift
// 跨网 Wiki DTO（WikiSpaceACLEntryDTO / WikiRevisionSummaryDTO / WikiCommentRecordDTO）已统一归口至 L0 LunarBreezeModels。

public enum ServerWikiError: Error, Sendable, Equatable {
    case vaultSealed
    case persistence(PersistenceError)
    case spaceOrDocumentNotFound
    case spaceAccessDenied
    case spaceEditPermissionDenied
    case spaceAdminPermissionDenied
    /// 乐观锁 expectedVersion 失配（映射 HTTP 409 LB-SYNC-409）：携带最新 Int64 版本号、编辑人与 WikiBlock 列表驱动客户端块级三路合并，硬禁 forceOverwrite！
    case versionConflict(WikiConflictPayloadDTO)
    case cyclicDocParentHierarchy
    case commentDeletePermissionDenied
}

public protocol WikiDocumentManaging: Sendable {
    // MARK: - 空间与 wiki_space_acl CRUD 及跨包实时读权限校验
    func createOrUpdateSpace(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        existingSpaceID: Int64?,
        name: String,
        visibility: WikiVisibility,
        allowedDeptIDs: [Int64],
        epochMillis: Int64
    ) async throws(ServerWikiError) -> WikiSpaceDTO

    func listAccessibleSpaces(
        caller: AuthenticatedGatewayContext,
        callerDeptID: Int64,
        callerPerms: Set<RBACPermission>
    ) async throws(ServerWikiError) -> [WikiSpaceDTO]

    func deleteSpace(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        spaceID: Int64
    ) async throws(ServerWikiError)

    func upsertSpaceACL(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        spaceID: Int64,
        targetUserID: Int64,
        permission: WikiACLPermission,
        epochMillis: Int64
    ) async throws(ServerWikiError) -> WikiSpaceACLEntryDTO

    func removeSpaceACL(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        spaceID: Int64,
        targetUserID: Int64
    ) async throws(ServerWikiError)

    func listSpaceACLs(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        spaceID: Int64
    ) async throws(ServerWikiError) -> [WikiSpaceACLEntryDTO]

    /// 供顶层宿主 LunarBreezeServer 实现 WikiMediaAccessAuthorizing 桥接至 ServerDrive 调用：实时查询 sys_user / wiki_space / wiki_space_acl 分别核验指定用户的空间读权限（下载配图）与编辑权限（上传配图，阻断只读访客刷爆隐藏媒体空间）。
    func canUserReadWikiSpace(
        userID: Int64,
        spaceID: Int64
    ) async throws(ServerWikiError) -> Bool

    func canUserEditWikiSpace(
        userID: Int64,
        spaceID: Int64
    ) async throws(ServerWikiError) -> Bool

    // MARK: - 文档树查询、详情加载、新建、防环移动与级联删除
    func listDocumentTree(
        caller: AuthenticatedGatewayContext,
        spaceID: Int64
    ) async throws(ServerWikiError) -> [WikiDocDTO]

    func listRecentDocuments(
        caller: AuthenticatedGatewayContext,
        callerDeptID: Int64,
        callerPerms: Set<RBACPermission>,
        limit: Int
    ) async throws(ServerWikiError) -> [WikiDocDTO]

    func getDocumentContent(
        caller: AuthenticatedGatewayContext,
        docID: Int64
    ) async throws(ServerWikiError) -> WikiDocContentDTO

    func createDocument(
        caller: AuthenticatedGatewayContext,
        spaceID: Int64,
        parentID: Int64?,
        sortOrder: Int,
        title: borrowing SecureBuffer,
        initialBlocksJSON: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerWikiError) -> WikiDocDTO

    func moveDocumentPreventingCycle(
        caller: AuthenticatedGatewayContext,
        docID: Int64,
        expectedVersion: Int64,
        newParentID: Int64?,
        newSortOrder: Int,
        epochMillis: Int64
    ) async throws(ServerWikiError) -> WikiDocDTO

    func renameDocumentWithOptimisticLock(
        caller: AuthenticatedGatewayContext,
        docID: Int64,
        expectedVersion: Int64,
        title: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerWikiError) -> WikiDocDTO

    func deleteDocumentSubtree(
        caller: AuthenticatedGatewayContext,
        docID: Int64
    ) async throws(ServerWikiError)

    // MARK: - 45s 心跳协同锁获取续期与显式释放
    func acquireOrRenewHeartbeatLock(
        docID: Int64,
        userID: Int64
    ) async throws(ServerWikiError) -> [Int64]

    /// 用户离开或关闭文档页时显式释放心跳锁（DELETE /api/wiki/docs/{id}/lock -> HDEL lb:wiki:lock:{docId} {userId}），消除残留 45s 虚警编辑提示。
    func releaseHeartbeatLock(
        docID: Int64,
        userID: Int64
    ) async throws(ServerWikiError)

    // MARK: - 统一 Int64 乐观锁保存（彻底禁止 forceOverwrite）、历史快照与评论 CRUD
    func saveDocumentWithOptimisticLock(
        caller: AuthenticatedGatewayContext,
        docID: Int64,
        expectedVersion: Int64,
        title: borrowing SecureBuffer,
        blocksJSON: borrowing SecureBuffer,
        revisionSummary: String,
        epochMillis: Int64
    ) async throws(ServerWikiError) -> WikiDocDTO

    func listRevisions(
        caller: AuthenticatedGatewayContext,
        docID: Int64
    ) async throws(ServerWikiError) -> [WikiRevisionSummaryDTO]

    func rollbackToRevision(
        caller: AuthenticatedGatewayContext,
        docID: Int64,
        expectedCurrentVersion: Int64,
        revisionID: Int64,
        epochMillis: Int64
    ) async throws(ServerWikiError) -> WikiDocDTO

    func addComment(
        caller: AuthenticatedGatewayContext,
        docID: Int64,
        content: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerWikiError) -> WikiCommentRecordDTO

    func listComments(
        caller: AuthenticatedGatewayContext,
        docID: Int64
    ) async throws(ServerWikiError) -> [WikiCommentRecordDTO]

    func deleteComment(
        caller: AuthenticatedGatewayContext,
        commentID: Int64
    ) async throws(ServerWikiError)
}
```

## 前置条件与安全不变量
- **全栈 `Int64` 乐观锁与零 `forceOverwrite` 不变量**：`saveDocumentWithOptimisticLock` 与 `rollbackToRevision` 在单事务内执行 `UPDATE wiki_doc SET version = version + 1, ... WHERE id = $1 AND version = $2`；凡受影响行数为 `0`，绝不提供任何强制覆盖开关，立即在同一事务内读取最新 `version`、`updated_by` 并解密最新 `blocks_json` 构造 `WikiConflictPayloadDTO`，抛出 `.versionConflict(payload)`（HTTP `409`）交由客户端 `WikiBlockThreeWayMerger` 按 `WikiBlock.id` 无损合并。
- **父链防环移动不变量**：`moveDocumentPreventingCycle` 在 `session.rowWriteLockClause` 行锁下沿 `newParentID` 向上回溯直至根节点，若途中命中 `docID` 自身或跨 `space_id` 立即回滚抛出 `.cyclicDocParentHierarchy`。
- **空间权限收窄即时生效不变量**：`canUserReadWikiSpace` 核验用户账号处于 `.active` 态，并结合 `wiki:admin`、`space.owner_user_id`、`space.visibility`（`PUBLIC_EDIT / PUBLIC_READ` 结合 `allowed_dept_ids_json`，`PRIVATE` 显式查 `wiki_space_acl`）实时判定，空间一旦转为 `PRIVATE` 或撤销成员 ACL，关联 `WIKI_MEDIA` 配图流票据签发立即阻断。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`title`、`blocksJSON`、评论 `content` 以及经 L0 `WikiDocumentConverting` 净化派生的 `content_html` / `content_text` 在完成锁页 `zstd + 256B/1024B` 填充与 L4 加密落库（或构造加密出站冲突载荷）后立即于 `defer` 内清零。
- **离线单元测试注入边界**：使用 `Swift Testing` 验证 ① 双人并发基于 `expectedVersion: Int64 = 7` 提交修改，第 1 人升至 `8` 并归档 `wiki_revision`，第 2 人精准捕获 `.versionConflict` 且 `payload.latestVersion == 8`；② 调用 `releaseHeartbeatLock` 后活跃编辑者列表毫秒级移除该 `userID`；③ 将父文档移入孙子文档 100% 抛 `.cyclicDocParentHierarchy`。
