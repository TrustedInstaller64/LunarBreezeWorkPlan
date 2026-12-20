# `01-DeptRosterAndRBACService` · 部门树 CRUD、角色防提权、调岗/停用脏纪元联动、CSV 导入与 `15min` 恢复码契约

## 对应未来源码文件（`Sources/ServerOrg/`）
- `DepartmentTreeService.swift` — 部门全量 CRUD（创建、编辑、设置部门主管、移动防环检测、非空禁删）与 `DEPT_AND_SUB` 子树递归展开器
- `RoleMatrixGuardService.swift` — 复用 `LunarBreezeModels.RBACPolicyEvaluator` 的角色列表、创建/编辑防提权与自定义角色安全删除器
- `RosterLifecycleAndDirtyEpochService.swift` — 员工创建/编辑、CSV 批量导入、一次性邀请码与 **`15min` 一次性恢复码签发**、以及**员工停用/跨部门调岗同事务自动置位所属群聊（第 14 表）与原部门/公共云盘（第 42 表）`rotation_required = TRUE`** 服务
- `VerifiedDeviceKeyDirectory.swift` — 返回指定成员全部未吊销标准成员设备（硬过滤 `SYSTEM_BOT_ONLY`）交叉签名证书权威目录
- `OrgController.swift` — `/api/org/depts/*`、`/api/org/roles/*` 与 `/api/org/users/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerOrgError: Error, Sendable, Equatable {
    case departmentNotFound(Int64)
    case cyclicDepartmentHierarchy
    case departmentNotEmpty
    case roleNotFound(String)
    case builtinRoleImmutableOrUndeletable(String)
    case roleStillAssignedToMembers(String)
    case userNotFound(Int64)
    case duplicateUsername(String)
    case privilegeEscalationDenied
    case csvImportMalformedOrQuotaExceeded(line: Int, reason: String)
    case vaultSealed
    case persistence(PersistenceError)
}

public protocol OrgAndDirectoryManaging: Sendable {
    static var recoveryCodeTTLSeconds: Int { get } // 900 (15min)

    // MARK: - 部门树全量 CRUD（防环、设主管、非空禁删）
    func listDepartmentTree() async throws(ServerOrgError) -> [DepartmentDTO]
    func createDepartment(
        actorUserID: Int64,
        name: String,
        parentID: Int64?,
        leaderUserID: Int64?,
        sortOrder: Int
    ) async throws(ServerOrgError) -> DepartmentDTO

    func updateDepartment(
        actorUserID: Int64,
        deptID: Int64,
        name: String,
        leaderUserID: Int64?,
        sortOrder: Int
    ) async throws(ServerOrgError) -> DepartmentDTO

    func moveDepartment(
        actorUserID: Int64,
        deptID: Int64,
        newParentID: Int64?
    ) async throws(ServerOrgError)

    /// 强校验目标部门下无任何子部门且无任何归属员工（含停用归档员工），否则抛 .departmentNotEmpty。
    func deleteDepartment(actorUserID: Int64, deptID: Int64) async throws(ServerOrgError)

    // MARK: - 角色全量 CRUD（RBACPolicyEvaluator 防提权）
    func listRoles() async throws(ServerOrgError) -> [RoleDTO]
    func upsertRole(actorUserID: Int64, targetRole: RoleDTO) async throws(ServerOrgError) -> RoleDTO
    func deleteCustomRole(actorUserID: Int64, roleCode: String) async throws(ServerOrgError)

    // MARK: - 员工生命周期、调岗/停用脏纪元联动、CSV 导入与 15min 恢复码
    func listMembers(
        callerUserID: Int64,
        deptID: Int64?,
        includeSubtree: Bool,
        keyword: String?,
        page: Int,
        pageSize: Int
    ) async throws(ServerOrgError) -> PageSlice<UserDTO>

    /// 预建待激活员工并返回仅驻留于 SecureBuffer 的一次性高熵邀请码（emailUTF8 / phoneUTF8 为空时传 byteCount == 0 缓冲，非空经 L4 加密落库）。
    func precreateMemberAndIssueInvite(
        actorUserID: Int64,
        username: String,
        displayName: String,
        deptID: Int64,
        roleCode: String,
        shiftID: Int64?,
        emailUTF8: borrowing SecureBuffer,
        phoneUTF8: borrowing SecureBuffer
    ) async throws(ServerOrgError) -> SecureBuffer

    /// 员工资料与角色变更：若 newRoleCode 导致 DataScope 缩窄（如从 DEPT_AND_SUB 降至 DEPT），同事务按第 42 表 recipient_user_id = targetUserID 反查其不再具备管辖权的全部子部门 DEPT 云盘空间并原子置位 rotation_required = TRUE, dirty_since_epoch_ms = nowMs。
    func updateMemberProfileAndRole(
        actorUserID: Int64,
        targetUserID: Int64,
        displayName: String,
        newRoleCode: String,
        shiftID: Int64?,
        emailUTF8: borrowing SecureBuffer,
        phoneUTF8: borrowing SecureBuffer
    ) async throws(ServerOrgError) -> UserDTO

    /// 员工跨部门调岗：当 oldDeptID != newDeptID 时，在同一数据库事务内更新 sys_user.dept_id、移出原部门专属群，
    /// 并按第 42 表 recipient_user_id = targetUserID 反查该员工曾持有信封的全部原管辖部门及下级子部门云盘空间（WHERE space_type = 'DEPT' AND dept_id != newDeptID）与原部门群聊（第 14 表）
    /// 原子置位 rotation_required = TRUE, dirty_since_epoch_ms = nowMs（注：crm_contact.owner_dept_id 保持立项固化不随调岗迁移）！
    func transferMemberDepartment(
        actorUserID: Int64,
        targetUserID: Int64,
        newDeptID: Int64
    ) async throws(ServerOrgError) -> UserDTO

    /// 员工停用离职：同一数据库事务内设置 status = DISABLED、递增 token_version、吊销名下全部设备并清空 system_blind_slot_envelope，
    /// 同时将该员工所属全部群聊（第 14 表）以及第 42 表中 recipient_user_id = targetUserID 曾持有信封的全部 DEPT 与 SHARED 云盘空间原子置位 rotation_required = TRUE, dirty_since_epoch_ms = nowMs，提交后秒级踢全端下线！
    func disableMemberAndKickAllDevices(
        actorUserID: Int64,
        targetUserID: Int64
    ) async throws(ServerOrgError)

    /// CSV 批量预建员工：单事务校验全批次无重名且无越权角色赋权，以 L0 线性非拷贝批容器 SecureKeyedBufferBatch<String> 返回 (username -> inviteCode)（严禁使用 [String: SecureBuffer]）。
    func batchImportMembersFromCSV(
        actorUserID: Int64,
        csvUTF8: borrowing SecureBuffer
    ) async throws(ServerOrgError) -> SecureKeyedBufferBatch<String>

    /// 签发 15min（900s）一次性恢复码（供全丢机员工配合 24 词主钥签名双因子重绑 Passkey）：库内仅存 SHA-384 哈希与 recovery_expires_at。
    func issueOneTimeRecoveryCode(
        actorUserID: Int64,
        targetUserID: Int64
    ) async throws(ServerOrgError) -> SecureBuffer

    /// 查询成员全部未吊销标准设备证书权威目录快照（snapshotEpochMs 取自只读事务提交可见之后的单调服务端毫秒时间戳，供旋转 CAS 严格小于 `dirty_since_epoch_ms < snapshotEpochMs` 校验防御同毫秒并发吊销/调岗 TOCTOU；硬性排除 revoked_at != nil 与 keyUsage == .systemBotOnly）。
    func listActiveVerifiedDevices(
        forUserIDs userIDs: [Int64]
    ) async throws(ServerOrgError) -> VerifiedDeviceDirectorySnapshotDTO
}
```

## 前置条件与安全不变量
- **防提权铁律不变量**：所有涉及角色增改与员工赋权的操作（含 `batchImportMembersFromCSV` 每行 `roleCode` 与 `issueOneTimeRecoveryCode` 目标员工角色），必须调用 `RBACPolicyEvaluator.canActor(...)`；非 `ADMIN` 操作 `ADMIN` 或授予超出自身权限子集/`DataScope.rank` 的请求 100% 抛 `.privilegeEscalationDenied`（HTTP `403`）。
- **调岗与离职同事务脏纪元隔离不变量**：`transferMemberDepartment` 与 `disableMemberAndKickAllDevices` 必须在同一数据库事务内原子置位关联群（第 14 表）与关联云盘空间（第 42 表）`rotation_required = TRUE` 并即时失效 `lb:cache:org`，从根源封死调岗或离职人员继续解封原部门后续新版云盘文件与群消息的窗口。
- **联系方式 L4 密文与主键预生不变量**：新建部门、角色与员工一律由 `HLCInt64IDGenerator` 免查库预生 `Int64` 主键，先绑定 `sys_user|email|<id>` / `sys_user|phone|<id>` AAD 完成 L4 加密再单条 `INSERT`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：一次性邀请码、`15min` 一次性恢复码、`csvUTF8` 及批量 `SecureKeyedBufferBatch<String>` 在写入 L2 加密响应流后的 `defer` 内立即 `zeroizeNow()` / `zeroizeAll()`，数据库恒只存 `SHA-384`。
- **测试注入边界**：单测覆盖 ① 把父部门移入孙部门抛 `.cyclicDepartmentHierarchy`、删非空部门抛 `.departmentNotEmpty`；② `ADMIN / MANAGER / 自定义角色` 交叉赋权防提权矩阵 0 漏放；③ 员工从研发部调往市场部后，研发部群与研发部 `DEPT` 云盘 `rotation_required` 同事务立即置 `true` 且原名下 CRM 商机 `owner_dept_id` 仍留研发部。
