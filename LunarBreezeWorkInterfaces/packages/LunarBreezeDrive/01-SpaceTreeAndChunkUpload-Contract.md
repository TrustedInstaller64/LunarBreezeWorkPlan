# `01-SpaceTreeAndChunkUpload` · 三层空间、防环移动与 `.lbvault` 续传契约

## 对应未来源码文件（`Sources/LunarBreezeDrive/Public/`、`Stores/`、`Views/`、`Components/`）
- `Public/DriveModule.swift` — 实现 `FeatureModuleContract`（`.drive`）
- `Stores/DriveBrowserStore.swift`、`Stores/ChunkTransferStore.swift`
- `Views/DriveBrowserView.swift`、`Views/DriveTrashView.swift`、`Components/TransferProgressOverlay.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol DriveSpaceOperating {
    /// 严禁传入 .wikiMedia（私有隔离空间不得在云盘列表暴露）。
    func listFiles(space: DriveSpaceType, parentFolderID: Int64?, trashed: Bool) async throws -> [DriveFileDTO]
    func createFolder(space: DriveSpaceType, parentFolderID: Int64?, name: String) async throws -> DriveFileDTO
    /// 禁止跨空间移动或将文件夹移入自身/下级子目录（防环形死锁）。
    func moveItem(fileID: Int64, toParentFolderID: Int64?) async throws
    func trashItem(fileID: Int64) async throws
    func restoreSubtree(fileID: Int64) async throws
    func permanentlyDelete(fileID: Int64) async throws
    func enqueueEncryptedUpload(localURL: URL, space: DriveSpaceType, parentFolderID: Int64?) async throws -> DriveFileDTO
}
```
