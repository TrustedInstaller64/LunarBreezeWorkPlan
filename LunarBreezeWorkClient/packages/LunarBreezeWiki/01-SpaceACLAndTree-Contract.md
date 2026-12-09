# `01-SpaceACLAndTree` · 知识空间 ACL 与文档树契约

## 对应未来源码文件（`Sources/LunarBreezeWiki/Public/`、`Stores/`、`Views/`）
- `Public/WikiModule.swift` — 实现 `FeatureModuleContract`（`.wiki`）
- `Stores/WikiSpaceStore.swift`、`Views/WikiSplitView.swift`、`Views/WikiSpaceACLSheet.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol WikiSpaceManaging {
    func listSpaces() async throws -> [WikiSpaceDTO]
    func createSpace(name: String, visibility: WikiVisibility, description: String?) async throws -> WikiSpaceDTO
    func updateSpaceACL(spaceID: Int64, grants: [Int64: WikiACLPermission]) async throws
    func createDocument(spaceID: Int64, parentID: Int64?, title: String) async throws -> WikiDocDTO
    func deleteDocument(id: Int64) async throws
}
```
