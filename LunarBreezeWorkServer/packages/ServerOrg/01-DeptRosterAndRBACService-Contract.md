# `01-DeptRosterAndRBACService` · 组织架构、RBAC 防提权与公钥目录契约

## 对应未来源码文件（`Sources/ServerOrg/`）
- `DepartmentTreeService.swift` — 部门 CRUD、父子防环检测与子树 `DEPT_AND_SUB` ID 集合递归展开器
- `RosterAndInviteService.swift` — 员工预建、CSV 批量导入、一次性邀请码生成（仅存 `SHA-384`）与账号停用（递增 `token_version` 踢全端）
- `RoleMatrixGuardService.swift` — 复用 `RBACPolicyEvaluator` 的角色 CRUD 与防越权校验服务
- `VerifiedDeviceKeyDirectory.swift` — 返回指定成员全部未吊销设备的 `(HybridKEMPublicKey, senderSigningPub, masterSignature)` 权威目录
- `OrgController.swift` — `/api/org/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerOrgError: Error, Sendable, Equatable {
    case cyclicDepartmentHierarchy
    case departmentNotEmpty
    case privilegeEscalationDenied
    case duplicateUsername(String)
}

public protocol OrgAndDirectoryManaging: Sendable {
    func moveDepartment(deptID: Int64, newParentID: Int64?) async throws(ServerOrgError)
    func precreateMemberAndIssueInvite(actorUserID: Int64, username: String, displayName: String, deptID: Int64, roleCode: String) async throws(ServerOrgError) -> SecureBuffer
    func upsertRole(actorUserID: Int64, targetRole: RoleDTO) async throws(ServerOrgError)
    func disableMemberAndKickAllDevices(actorUserID: Int64, targetUserID: Int64) async throws
    func listActiveVerifiedDevices(forUserIDs userIDs: [Int64]) async throws -> [Int64: [DeviceDTO]]
}
```

## 前置条件与安全不变量
- **防提权铁律不变量**：任何拥有 `role:manage` 或 `org:manage` 但非 `ADMIN` 的管理员，试图授予自己未持有的 `RBACPermission`、提升目标 `DataScope` 超过自身 `rank`、或修改 `ADMIN` 角色时，100% 抛出 `.privilegeEscalationDenied`（HTTP `403`）。
- **联系方式 L4 密文不变量**：`sys_user.email` 与 `sys_user.phone` 读写统一经 `L4ColumnSealing` 绑定 `sys_user|<col>|<id>` AAD 加解密。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`precreateMemberAndIssueInvite` 生成的一次性邀请码明文封装于 `SecureBuffer` 返回给管理员响应流后立即清零，数据库仅落盘 `SHA-384`。
- **测试注入边界**：参数化权限矩阵单测遍历 `ADMIN / MANAGER / 自定义受限角色` × `10 权限 × 4 DataScope` 全部交叉组合，断言 0 处越权漏放。
