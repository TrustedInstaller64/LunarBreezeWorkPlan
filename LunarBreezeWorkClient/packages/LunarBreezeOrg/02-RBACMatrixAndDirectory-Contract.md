# `02-RBACMatrixAndDirectory` · 角色权限矩阵与企业通讯录契约

## 对应未来源码文件（`Sources/LunarBreezeOrg/Stores/`、`Views/`、`Components/`）
- `Public/OrgDirectoryError.swift` — 角色防提权校验与通讯录查询错误枚举
- `Stores/RoleMatrixStore.swift`、`Views/RoleMatrixEditorView.swift` — 10 项 `RBACPermission` × 4 级 `DataScope` 矩阵编辑器状态机与视图
- `Stores/ContactsDirectoryStore.swift`、`Views/ContactsDirectoryView.swift` — 按 `DataScope` 隔离的企业通讯录检索与部门树联动浏览
- `Components/ColleagueProfileCard.swift` — 同事名片抽屉（支持抛出 `AppRoute.messagingDirectWithUser(targetUserID:)` 深链、展示 `identityGeneration` 世代徽章及授权管理员快捷签发 `15min` 一次性恢复码）

## Swift 6 公开接口契约
```swift
public enum OrgDirectoryError: Error, Sendable, Equatable {
    case privilegeEscalationBlocked
    case builtinRoleImmutable(code: String)
    case outOfOperatorDataScope
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

@MainActor
public protocol RoleMatrixManaging {
    func fetchRoles() async throws(OrgDirectoryError) -> [RoleDTO]

    /// 端侧先以 LunarBreezeModels.RBACPolicyEvaluator.canActor(...) 预拦截越权勾选，服务端再次强校验：
    /// 非 ADMIN 严禁操作 ADMIN 或赋予超出操作者自身 permissions / dataScope 边界的权限组合。
    func saveRole(
        code: String,
        name: String,
        permissions: Set<RBACPermission>,
        dataScope: DataScope
    ) async throws(OrgDirectoryError) -> RoleDTO

    /// 内置 ADMIN / MANAGER / MEMBER 三大基础角色硬性禁止删除。
    func deleteCustomRole(code: String) async throws(OrgDirectoryError)
}

@MainActor
public protocol ContactsDirectoryBrowsing {
    /// 按当前登录者 DataScope 拉取可见部门树与在职成员名录（已停用成员过滤隐藏）。
    func loadScopedDirectory(deptID: Int64?) async throws(OrgDirectoryError) -> [UserDTO]

    /// 在同事详情名片上供持有 org:manage 权限且满足 DataScope 的管理员为全丢机同事签发 15min 一次性恢复码（返回锁页 SecureBuffer 光栅化即焚展示）。
    func issueOneTimeRecoveryCodeFromProfile(forUserID: Int64) async throws(OrgDirectoryError) -> SecureBuffer

    /// 点击同事名片“发起加密会话”时构造 AppRoute.messagingDirectWithUser(targetUserID:) 交由薄壳主工程路由至 IM 模块查找或新建 1v1 会话（彻底消除 targetUserID 与 conversationID 混用，且与 LunarBreezeMessaging 保持 0 横向 import）。
    func makeDirectChatRoute(targetUserID: Int64) -> AppRoute
}
```

## 前置条件与安全不变量
- **双端同源防提权不变量**：`saveRole` 在发起网络请求前必调 `RBACPolicyEvaluator.canActor`；若操作者试图授予自身未持有的 `RBACPermission` 或高于自身 `DataScope.rank` 的数据范围，必须立即抛出 `.privilegeEscalationBlocked`。
- **零横向依赖与脏纪元一致性不变量**：`LunarBreezeOrg` 不得 `import LunarBreezeMessaging` 或 `LunarBreezeDrive`；通过通讯录管理入口触发员工跨部门调岗或停用时，统一依赖服务端原子置位关联群与原部门云盘 `rotation_required = true` 脏纪元屏障，各业务模块在下次写操作时凭 `ConversationDTO.rotationRequired` / `LB-EPOCH-DIRTY-409` 自治完成纪元轮换。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`issueOneTimeRecoveryCodeFromProfile(forUserID:)` 返回的 `15min` 一次性恢复码 `SecureBuffer` 仅由光栅化卡片瞬时借用绘制位图，名片抽屉收起或应用失焦锁屏时 `< 5ms` 同步抹除缓冲与纹理。
- **离线单元测试注入边界**：参数化注入 `MEMBER / MANAGER / ADMIN` 三档操作者夹具与 `EncryptedTransporting` Mock，断言 ① `MANAGER`（`deptAndSub`）尝试保存 `allCompany` 角色或对跨部门员工调用 `issueOneTimeRecoveryCodeFromProfile` 100% 抛出越权错误；② 删除 `"ADMIN"` / `"MANAGER"` / `"MEMBER"` 恒抛 `.builtinRoleImmutable`；③ `makeDirectChatRoute` 产出 `category == .messaging` 的精确 `AppRoute`。
