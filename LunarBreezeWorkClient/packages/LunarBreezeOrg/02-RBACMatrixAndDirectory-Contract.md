# `02-RBACMatrixAndDirectory` · 角色权限矩阵与企业通讯录契约

## 对应未来源码文件（`Sources/LunarBreezeOrg/Stores/`、`Views/`、`Components/`）
- `Stores/RoleMatrixStore.swift`、`Views/RoleMatrixEditorView.swift`
- `Stores/ContactsDirectoryStore.swift`、`Views/ContactsDirectoryView.swift`、`Components/ColleagueProfileCard.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol RoleMatrixManaging {
    func fetchRoles() async throws -> [RoleDTO]
    /// 端侧先以 RBACPolicyEvaluator 预拦截越权勾选，服务端再次强校验（非 ADMIN 严禁操作 ADMIN 或超自身边界角色）。
    func saveRole(code: String, name: String, permissions: Set<RBACPermission>, dataScope: DataScope) async throws -> RoleDTO
    func deleteCustomRole(code: String) async throws // 内置 ADMIN/MANAGER/MEMBER 不可删
}
```
