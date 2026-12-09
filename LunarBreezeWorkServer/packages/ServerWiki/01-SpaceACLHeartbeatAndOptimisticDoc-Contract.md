# `01-SpaceACLHeartbeatAndOptimisticDoc` · 空间 ACL、心跳锁与乐观锁文档契约

## 对应未来源码文件（`Sources/ServerWiki/`）
- `WikiSpaceACLAuthorizer.swift` — 空间可见性、部门白名单、`wiki_space_acl` 与 `wiki:admin` 综合权限判定器
- `WikiOptimisticDocService.swift` — 双轨净化、L4 行列绑定加密、`WHERE id = $1 AND version = $2` 乐观锁保存与 `wiki_revision` 快照归档器
- `WikiPresenceLockService.swift` — `45s` TTL 同屏编辑者心跳登记与过期自动释放服务
- `WikiController.swift` — `/api/wiki/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerWikiError: Error, Sendable, Equatable {
    case spaceAccessDenied
    case optimisticVersionConflict(latestVersion: Int32)
    case cyclicDocParentHierarchy
}

public protocol WikiDocumentManaging: Sendable {
    func verifySpaceReadPermission(userID: Int64, deptID: Int64, spaceID: Int64) async throws -> Bool
    func saveDocumentWithOptimisticLock(
        editorUserID: Int64,
        docID: Int64,
        expectedVersion: Int32,
        title: borrowing SecureBuffer,
        blocksJSON: borrowing SecureBuffer,
        revisionSummary: String
    ) async throws(ServerWikiError) -> Int32
    func rollbackToRevision(editorUserID: Int64, docID: Int64, revisionID: Int64) async throws(ServerWikiError) -> Int32
}
```

## 前置条件与安全不变量
- **乐观锁零覆盖不变量**：双人同时编辑同一文档保存时，慢提交方的 `expectedVersion` 必不匹配当前 `version`，服务端绝不静默覆写，100% 抛出 `.optimisticVersionConflict(latestVersion)`（HTTP `409`）交由客户端双栏合并视图处理。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`title`、`blocksJSON` 及转换生成的净化 `content_html` / `content_text` 在完成 `L4ColumnSealing` 封装后立即清零。
- **测试注入边界**：并发提交相同 `expectedVersion = 3` 的两笔更新，断言严格 1 笔升至 `4` 并生成 `wiki_revision`，另 1 笔精准返回 `.optimisticVersionConflict(4)`。
