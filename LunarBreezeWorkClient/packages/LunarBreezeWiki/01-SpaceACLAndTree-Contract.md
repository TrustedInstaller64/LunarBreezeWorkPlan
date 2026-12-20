# `01-SpaceACLAndTree` · 知识空间 ACL、防环无限文档树与 `Int64` 版本元数据契约

## 对应未来源码文件（`Sources/LunarBreezeWiki/Public/`、`Stores/`、`Views/` · 单文件 `<= 300` 行）
- `Public/WikiModule.swift` — 实现 `FeatureModuleContract`（`.wiki`），响应 `AppRoute.wikiDocument(spaceID:docID:)`
- `Public/WikiClientError.swift` — 知识库客户端编译级错误枚举（零跨网 `Codable` 定义）
- `Stores/WikiSpaceStore.swift` — 三级可见性知识空间、成员 ACL 授权矩阵与父子文档树（统一 `WikiDocDTO.version: Int64`）状态管理
- `Views/WikiSplitView.swift`、`Views/WikiSpaceACLSheet.swift`、`Views/WikiDocumentTreeSidebar.swift`

## Swift 6 公开接口契约
```swift
public enum WikiClientError: Error, Sendable, Equatable {
    case spaceAccessDenied
    case cyclicDocumentHierarchy
    case unresolvedBlockConflictsRemaining(count: Int)
    case mediaSpaceACLRejected
    case invalidMediaVaultContainer(CryptoError)
    case network(NetworkError)
}

@MainActor
public protocol WikiSpaceManaging {
    func listSpaces() async throws(WikiClientError) -> [WikiSpaceDTO]

    func createSpace(
        name: String,
        visibility: WikiVisibility,
        allowedDeptIDs: [Int64],
        description: String?
    ) async throws(WikiClientError) -> WikiSpaceDTO

    func updateSpaceACL(
        spaceID: Int64,
        grants: [Int64: WikiACLPermission]
    ) async throws(WikiClientError)

    func listDocumentTree(spaceID: Int64) async throws(WikiClientError) -> [WikiDocDTO]

    /// 新建文档返回初始 version: Int64 == 1 的 WikiDocDTO（全链路主键与乐观锁版本号统一为 Int64）。
    func createDocument(
        spaceID: Int64,
        parentID: Int64?,
        title: String
    ) async throws(WikiClientError) -> WikiDocDTO

    /// 调整文档父节点或同级排序：强制校验非自身/子孙节点防环，并绑定 expectedVersion: Int64 乐观锁防止并发移动错乱。
    func moveDocument(
        docID: Int64,
        newParentID: Int64?,
        newSortOrder: Int,
        expectedVersion: Int64
    ) async throws(WikiClientError) -> WikiDocDTO

    func renameDocument(
        docID: Int64,
        title: String,
        expectedVersion: Int64
    ) async throws(WikiClientError) -> WikiDocDTO

    func deleteDocument(id: Int64) async throws(WikiClientError)
}
```

## 前置条件与安全不变量
- **全栈 `Int64` 版本号大一统不变量**：客户端 `WikiSpaceStore`、`WikiDocDTO.version` 与全部乐观锁入参 `expectedVersion` 100% 锁定 `Int64`，彻底根除 `Int32` 与 `Int64` 跨网编解码失配或超长生命周期版本溢出隐患。
- **父子文档树无环与空间 ACL 隔离不变量**：`moveDocument` 在客户端预检并在服务端事务复核 `newParentID` 不得为 `docID` 自身或其任意后代节点（违者抛出 `.cyclicDocumentHierarchy`）；变更 `updateSpaceACL` 立即生效并同步作用于该空间名下全部文档与 `WIKI_MEDIA` 配图流票据核验。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：知识空间目录树标题缓存受 `VaultLifecycleZeroizer` 统一纳管，在用户退登、切号或系统锁屏/挂起 `< 5ms` 抢占零化时同步清空内存文档树状态。
- **离线单元测试注入边界**：`WikiSpaceAndTreeStoreTests` 注入 Mock `EncryptedTransporting`，验证 ① 将父文档拖入孙级子目录在发网前 100% 拦截并抛出 `.cyclicDocumentHierarchy`；② `Int64` 大版本号（`> Int64(Int32.max)`）在创建、重命名、移动全链路无损往返。
