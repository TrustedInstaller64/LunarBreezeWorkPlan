# `01-CustomerPipelineService` · 严守 `DataScope` 客户台账、立项部门固化与 `HMAC-SHA384` 盲索引脱敏防撞单契约

## 对应未来源码文件（`Sources/ServerCRM/`）
- `CRMDataScopePolicy.swift` — 4 级 `DataScope`（基于固化 `owner_dept_id` 与 `owner_id`）读写裁剪与非管理员新建强绑本人纯函数策略器（单文件 `<= 210` 行）
- `CRMBlindIndexHasher.swift` — 租户子密钥 `K_crm_blind_idx` 派生、企业名称规范化与 E.164 手机号 `HMAC-SHA384` 盲索引计算及 `20 req/min` 查重限流守卫（单文件 `<= 220` 行）
- `CRMContactService.swift` — 第 06 表 `crm_contact` 新建（固化 `owner_dept_id`）/编辑/删除/阶段流转、`HLCInt64IDGenerator` 主键 AAD L4 加解密与 `checkDuplicateContact` 脱敏查重服务（单文件 `<= 330` 行）
- `CRMController.swift` — `/api/crm/contacts/*` 与 `/api/crm/contacts/check-duplicate` 路由装配（单文件 `<= 250` 行）

## Swift 6 公开接口契约
```swift
public enum CRMConstants: Sendable {
    /// 脱敏防撞单接口每用户每分钟最大允许查询次数（阻断手机号号段暴力枚举盲索引）。
    public static let duplicateCheckMaxRequestsPerMinute: Int = 20
}

public enum ServerCRMError: Error, Sendable, Equatable {
    case vaultSealed
    case persistence(PersistenceError)
    case contactNotFoundOrOutOfScope
    case contactWritePermissionDenied
    case crossScopeOwnerAssignmentForbidden
    case emptyDuplicateCheckInput
    /// 触发 20 req/min 脱敏查重频率限制（映射 HTTP 429 LB-RATE-429）。
    case duplicateCheckRateLimited
}

public protocol CRMContactManaging: Sendable {
    /// 按调用者 RBAC DataScope 与固化列 owner_dept_id / owner_id 在 SQL 层严格裁剪分页查询（SELF: owner_id == caller.userID AND owner_dept_id == callerDeptID，封死一线销售调岗带走或继续解封原部门历史客户手机号底牌；DEPT: owner_dept_id == callerDeptID；DEPT_AND_SUB: owner_dept_id IN managedDeptIDs；ALL: 全公司）。
    func listContacts(
        caller: AuthenticatedGatewayContext,
        callerDeptID: Int64,
        managedDeptIDs: Set<Int64>,
        callerScope: DataScope,
        stageFilter: CRMStage?,
        page: Int,
        pageSize: Int
    ) async throws(ServerCRMError) -> PageSlice<CRMContactDTO>

    /// 按需读取单名客户的 L4 加密联系方式与跟进纪要（先校验 callerScope 可见性，再解封并封装为 L0 CRMContactSecretsDTO 经轨道二返回客户端转入 SecureBuffer）。
    func getContactSecrets(
        caller: AuthenticatedGatewayContext,
        callerDeptID: Int64,
        managedDeptIDs: Set<Int64>,
        callerScope: DataScope,
        contactID: Int64
    ) async throws(ServerCRMError) -> CRMContactSecretsDTO

    /// 新建客户并立项固化 owner_dept_id：
    /// - 若调用者无 .crmManage 权限且 callerRoleCode != "ADMIN"，强制忽略 requestedOwner*，硬绑定 owner_id = caller.userID、owner_dept_id = callerDeptID；
    /// - 若管理员显式指定负责人，亦必须在 callerScope 管辖部门内；
    /// - 使用 HLCInt64IDGenerator 免查库生成主键，同步计算 company_norm_hmac 与 phone_e164_hmac 并以 crm_contact|<col>|<id> AAD 封装 phone / email / notes。
    func createContact(
        caller: AuthenticatedGatewayContext,
        callerDisplayName: String,
        callerDeptID: Int64,
        managedDeptIDs: Set<Int64>,
        callerRoleCode: String,
        callerPerms: Set<RBACPermission>,
        callerScope: DataScope,
        companyName: String,
        contactName: String,
        stage: CRMStage,
        requestedOwnerUserID: Int64?,
        requestedOwnerDeptID: Int64?,
        phoneE164: borrowing SecureBuffer,
        email: borrowing SecureBuffer,
        notes: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerCRMError) -> CRMContactDTO

    /// 编辑客户资料：在 session.rowWriteLockClause 下校验目标记录属于 callerScope（其中 .selfOnly 与 .deptOnly 均强制校验 row.owner_dept_id == callerDeptID，.deptAndSub 校验 managedDeptIDs.contains(row.owner_dept_id)）且 (row.owner_id == caller.userID || callerPerms.contains(.crmManage) || callerRoleCode == "ADMIN")；
    /// 普通负责人编辑跟进信息时保持原固化 owner_dept_id 不变（即使该销售后续已调往新部门，若原部门不在其新 DataScope 内则无权再改，杜绝调岗带走商机）。
    func updateContact(
        caller: AuthenticatedGatewayContext,
        callerDeptID: Int64,
        managedDeptIDs: Set<Int64>,
        callerRoleCode: String,
        callerPerms: Set<RBACPermission>,
        callerScope: DataScope,
        contactID: Int64,
        companyName: String,
        contactName: String,
        stage: CRMStage,
        reassignedOwnerUserID: Int64?,
        reassignedOwnerDeptID: Int64?,
        phoneE164: borrowing SecureBuffer,
        email: borrowing SecureBuffer,
        notes: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerCRMError) -> CRMContactDTO

    /// 商机四阶段（LEAD -> FOLLOWING -> SIGNED -> ARCHIVED）快捷原子流转（同样在写锁下按 callerDeptID / managedDeptIDs / callerScope 强校验 row.owner_dept_id 归属）。
    func transitionContactStage(
        caller: AuthenticatedGatewayContext,
        callerDeptID: Int64,
        managedDeptIDs: Set<Int64>,
        callerRoleCode: String,
        callerPerms: Set<RBACPermission>,
        callerScope: DataScope,
        contactID: Int64,
        targetStage: CRMStage,
        epochMillis: Int64
    ) async throws(ServerCRMError) -> CRMContactDTO

    /// 删除客户资料（写锁下按 callerDeptID / managedDeptIDs / callerScope 闭合 .selfOnly 与 .deptOnly 的 row.owner_dept_id == callerDeptID 调岗隔离校验）。
    func deleteContact(
        caller: AuthenticatedGatewayContext,
        callerDeptID: Int64,
        managedDeptIDs: Set<Int64>,
        callerRoleCode: String,
        callerPerms: Set<RBACPermission>,
        callerScope: DataScope,
        contactID: Int64
    ) async throws(ServerCRMError)

    /// 租户 HMAC-SHA384 盲索引脱敏防撞单查询（硬限流 20 req/min/user）：
    /// 基于租户专属子密钥 K_crm_blind_idx 计算规范化公司名 company_norm_hmac 与 E.164 手机号 phone_e164_hmac（新建/更新时若手机号为空则落库主键绑定唯一哨兵 HMAC(K, "EMPTY_PHONE|" || id) 防空号互撞；查重传入 0B 空缓冲则仅查公司名），
    /// 基于双单列盲索引 idx_crm_company_hmac / idx_crm_phone_hmac O(1) 匹配，仅返回脱敏 CRMDuplicateCheckResultDTO（exists / matchedOwnerDisplayName / matchedDeptID / matchedStage），0% 解密敏感列！
    func checkDuplicateContact(
        caller: AuthenticatedGatewayContext,
        companyName: String?,
        phoneE164: borrowing SecureBuffer,
        nowEpochMillis: Int64
    ) async throws(ServerCRMError) -> CRMDuplicateCheckResultDTO
}
```

## 前置条件与安全不变量
- **立项固化 `owner_dept_id` 防调岗带走客户不变量**：查询与写权限范围判定一律绑定第 06 表物理列 `crm_contact.owner_dept_id`（而非 `JOIN sys_user.dept_id` 动态实时部门！）。当销售甲从一部调往二部后，其调岗前立项的客户因 `owner_dept_id == 一部` 完整留在一部部门资产池内；同时非管理角色调用 `createContact` 即使在报文里伪造他人 `requestedOwnerUserID`，服务端亦 100% 强制覆写为本人。
- **`20 req/min` 盲索引查重零泄密抗枚举不变量**：`company_norm_hmac` 与 `phone_e164_hmac` 由 `HKDF-SHA384(MasterKey, "LB-CRM-BLIND-INDEX-V1")` 派生的租户级密钥计算（离线拖库无主钥无法彩虹表反推手机号）；接口对每名登录员工施加滑动窗口 `20 req/min` 硬限流（第 21 次立即抛 `.duplicateCheckRateLimited` 返 `429`），且命中撞单时绝不触碰 `L4ColumnSealing.decryptColumn`，仅返回负责人显示名、所属部门与当前阶段。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`phoneE164`、`email`、`notes` 及瞬时盲索引 HMAC 输入缓冲均驻留于锁页 `SecureBuffer`，完成 `HMAC-SHA384` 计算与 L4 `crm_contact|<column>|<id>` AAD 加密落盘后立即清零。
- **离线单元测试注入边界**：使用 `Swift Testing` 验证 ① 普通销售 `DataScope.selfOnly` 新建客户传入他人 `requestedOwnerUserID` 被强制修正为本人且固化当前部门；② 销售调岗至新部门后，旧部门主管（`DataScope.deptOnly`）仍可见该客户而新部门主管不可见；③ 跨部门员工调用 `checkDuplicateContact` 命中手机号时返回 `exists == true` 与归属人姓名且 `0` 敏感字节泄露，连续第 `21` 次调用精准返回 `.duplicateCheckRateLimited`。
