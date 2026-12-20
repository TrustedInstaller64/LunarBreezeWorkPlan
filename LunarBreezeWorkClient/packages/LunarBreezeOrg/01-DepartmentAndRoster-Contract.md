# `01-DepartmentAndRoster` · 部门树、花名册、脏纪元联动与恢复码签发契约

## 对应未来源码文件（`Sources/LunarBreezeOrg/Public/`、`Stores/`、`Views/`）
- `Public/OrgModule.swift` — 实现 `FeatureModuleContract`（`.org`）与模块依赖注入入口
- `Public/OrgRosterError.swift` — 组织架构、花名册与一次性凭据签发领域错误枚举
- `Stores/DepartmentTreeStore.swift`、`Views/DepartmentTreeEditorView.swift` — 多级树形部门增删改排状态机与视图
- `Stores/RosterStore.swift`、`Views/RosterManagementView.swift` — 花名册管理、跨部门调岗与停用（联动脏纪元提示）
- `Views/CSVImportSheet.swift` — 批量员工 CSV 校验导入弹窗
- `Views/InviteAndRecoveryCodeSheet.swift` — 一次性邀请码及 `15min` 全丢机恢复码 `< 0.5ms` 光栅化即焚展示弹窗

## Swift 6 公开接口契约
```swift
public enum OrgRosterError: Error, Sendable, Equatable {
    case departmentNotEmpty
    case cyclicDepartmentHierarchy
    case insufficientPermission(RBACPermission)
    case targetMemberNotActive
    case invalidCSVFormat(line: Int)
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

/// 内存中瞬时持有的一次性邀请凭据（非 Codable、~Copyable 绑定锁页 SecureBuffer，禁止明文 String 常驻）。
public struct IssuedInviteSecret: ~Copyable, Sendable {
    public let userID: Int64
    public let oneTimeCodeBuffer: SecureBuffer
    public let expiresAtEpochMs: Int64
}

public struct CSVImportSummary: Sendable, Equatable {
    public let importedCount: Int
    public let skippedUsernames: [String]
}

@MainActor
public protocol OrgRosterManaging {
    func createDepartment(name: String, parentID: Int64?, leaderUserID: Int64?) async throws(OrgRosterError) -> DepartmentDTO
    /// 前置条件：部门下仍存在未迁移员工或子部门时服务端拒绝删除。
    func deleteDepartment(id: Int64) async throws(OrgRosterError)

    func createMemberAndIssueInvite(
        username: String,
        displayName: String,
        deptID: Int64,
        roleCode: String
    ) async throws(OrgRosterError) -> IssuedInviteSecret

    /// 为全丢机员工签发有效期硬锁 15min（900s）的一次性恢复码（需 org:manage 权限且不可越自身 DataScope）：
    /// 响应码字节直接解入 ~Copyable SecureBuffer，界面仅允许经 RasterizeAndZeroizeTextView 光栅化展示或 30s 自清剪贴板交付本人核销。
    func issueOneTimeRecoveryCode(forUserID: Int64) async throws(OrgRosterError) -> SecureBuffer

    /// 跨部门调岗或角色变更：当 deptID 发生变更时，服务端同事务自动将该员工关联业务群聊与原归属部门 DEPT 云盘空间置位 rotation_required = true 持久化脏纪元写屏障。
    func transferMemberDepartment(
        userID: Int64,
        newDeptID: Int64,
        newRoleCode: String
    ) async throws(OrgRosterError) -> UserDTO

    /// 停用离职员工：递增 token_version、吊销全部活跃设备并清空第 2 盲槽，同时自动将所有关联群聊与原部门 DEPT / SHARED 云盘置位 rotation_required = true 脏纪元屏障。
    func deactivateMember(userID: Int64) async throws(OrgRosterError)

    func importMembersCSV(csvUTF8: borrowing SecureBuffer) async throws(OrgRosterError) -> CSVImportSummary
}
```

## 前置条件与安全不变量
- **权限与范围防越权不变量**：调用 `issueOneTimeRecoveryCode`、`transferMemberDepartment` 与 `deactivateMember` 前必须持有 `.orgManage` 权限且目标员工处于操作者 `DataScope` 管辖范围内；普通管理员严禁对 `ADMIN` 超管账号签发恢复码或执行停用。
- **调岗与停用自动脏纪元屏障不变量**：凡执行 `deactivateMember` 或 `transferMemberDepartment`（`newDeptID != oldDeptID`），服务端原子将受影响的 `im_conversation.rotation_required` 与原部门第 42 表 `drive_space_key_envelope.rotation_required` 置为 `true`，确保被调离/停用人员无法获取后续任何新纪元聊天与云盘版本密钥（旧静态分享口令亦不泄露升版新 `FileKey`）。
- **`15min` 恢复码单因子不足以夺号不变量**：`issueOneTimeRecoveryCode` 签发的恢复码 TTL 硬锁 `15min` 且单次使用即作废，仅能配合员工本人持有的 24 词 `MasterSigningPrivateKey` 挑战签名完成无损重绑（或显式触发全群黄牌的身份世代重置）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`issueOneTimeRecoveryCode` 返回的 `SecureBuffer` 与 `IssuedInviteSecret.oneTimeCodeBuffer` 严禁转换为 Swift `String` 属性，在 `InviteAndRecoveryCodeSheet` 关闭或收到锁屏零化通知 `< 5ms` 内立即 `zeroizeNow()` 并销毁光栅化纹理。
- **离线单元测试注入边界**：注入可控 `EncryptedTransporting` Mock 与不同 `RoleDTO` 操作者上下文，断言 ① 非 `.orgManage` 或跨部门 `deptOnly` 越权签发恢复码在端侧被前置拦截；② 调岗/停用成功后本地缓存中关联群与原部门空间同步标记脏纪元待轮换；③ 关闭恢复码弹窗后 `SecureBuffer` 字节 100% 归零。
