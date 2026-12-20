# `01-CustomerPipeline` · `RBAC DataScope` 客户台账、固化部门归属与 `HMAC-SHA384` 脱敏防撞单契约

## 对应未来源码文件（`Sources/LunarBreezeCRM/Public/`、`Stores/`、`Views/`、`Components/` · 单文件 `<= 300` 行）
- `Public/CRMModule.swift` — 实现 `FeatureModuleContract`（`.crm`），响应 `AppRoute.crmContacts(contactID:)`
- `Public/CRMClientError.swift` — CRM 客户端编译级错误枚举（零跨网 `Codable` 定义）
- `Stores/CRMContactStore.swift` — 严格对齐当前角色 `RBAC DataScope` 的客户列表加载、非管理员新建强绑本人 + 固化立项 `ownerDeptID`、`HMAC-SHA384` 盲索引脱敏防撞单查询及敏感字段 `SecureBuffer` 按需解封管理
- `Views/CRMContactListView.swift`、`Views/CRMContactDetailView.swift`、`Views/CRMContactEditorSheet.swift`
- `Components/CRMStageBadge.swift`、`Components/DuplicateCheckStatusBanner.swift`

## Swift 6 公开接口契约
```swift
public enum CRMClientError: Error, Sendable, Equatable {
    case contactOutOfDataScopeOrNotFound
    case writeOrReassignPermissionDenied
    case duplicateCheckRateLimited // 服务端盲索引查重限流 20 req/min
    case emptyCompanyAndPhoneForDuplicateCheck
    case cryptoFailed(CryptoError)
    case network(NetworkError)
}

/// 单个客户敏感联系方式的瞬时锁页内存载体（~Copyable 非拷贝，零普通 String 堆残留，关闭详情页或锁屏 < 5ms 立即清零）。
public struct CRMDecryptedContactSecrets: ~Copyable, Sendable {
    public var phoneE164UTF8: SecureBuffer
    public var emailUTF8: SecureBuffer
    public var notesUTF8: SecureBuffer

    public consuming func zeroizeAll() {
        phoneE164UTF8.zeroizeNow()
        emailUTF8.zeroizeNow()
        notesUTF8.zeroizeNow()
    }
}

@MainActor
public protocol CRMContactManaging {
    /// 严格按当前登录者角色的 RBAC DataScope（.selfOnly 同时校验 ownerDeptID == callerDeptID / .deptOnly / .deptAndSub / .allCompany）分页返回可见范围内的客户列表（对齐服务端 PageSlice<CRMContactDTO>）。
    func listContacts(
        stageFilter: CRMStage?,
        page: Int,
        pageSize: Int
    ) async throws(CRMClientError) -> PageSlice<CRMContactDTO>

    /// 跨部门脱敏防撞单查询（POST /api/crm/contacts/check-duplicate，限流 20 req/min）：
    /// 服务端基于租户密钥计算 company_norm_hmac / phone_e164_hmac 盲索引检索全库，仅返回 CRMDuplicateCheckResultDTO（是否存在撞单、归属部门 ID、跟进人显示名与当前阶段），0% 泄露客户手机号、邮箱与跟进纪要。
    func checkDuplicateContact(
        companyName: String,
        phoneE164: borrowing SecureBuffer
    ) async throws(CRMClientError) -> CRMDuplicateCheckResultDTO

    /// 新建客户台账：
    /// - 无 crm:manage 且非 ADMIN 的普通员工新建时，assignedOwnerUserID 强制锁定为本人（服务端同步固化立项时刻的 ownerDeptID，防后续跨部门调岗带走原部门客户底牌）；
    /// - 敏感 phoneE164 / email / notes 全程以 borrowing SecureBuffer 传入封装。
    func createContact(
        companyName: String,
        contactName: String,
        stage: CRMStage,
        assignedOwnerUserID: Int64?,
        phoneE164: borrowing SecureBuffer,
        email: borrowing SecureBuffer,
        notes: borrowing SecureBuffer
    ) async throws(CRMClientError) -> CRMContactDTO

    /// 修改客户信息或推进阶段：仅归属负责人本人（且处于自身 DataScope 内）、具备 crm:manage 权限者或系统 ADMIN 可执行。
    func updateContact(
        contactID: Int64,
        companyName: String,
        contactName: String,
        stage: CRMStage,
        ownerUserID: Int64,
        phoneE164: borrowing SecureBuffer,
        email: borrowing SecureBuffer,
        notes: borrowing SecureBuffer
    ) async throws(CRMClientError) -> CRMContactDTO

    /// 按需拉取指定客户的 L4 敏感联系方式至 ~Copyable 锁页缓冲供防截屏详情卡片借用渲染。
    func loadContactSecrets(
        contactID: Int64
    ) async throws(CRMClientError) -> CRMDecryptedContactSecrets

    func deleteContact(id: Int64) async throws(CRMClientError)
}
```

## 前置条件与安全不变量
- **端云一致 `RBAC DataScope` 与固化 `ownerDeptID` 不变量**：客户端与服务端 100% 统一遵循当前角色 `RoleDTO.dataScope`（`.selfOnly` 仅见本人、`.deptOnly` 仅见本部门 `ownerDeptID`、`.deptAndSub` 见本部门及下级部门、`.allCompany` 见全司）；客户在首次立项创建时固化 `CRMContactDTO.ownerDeptID`，即使原销售后续调往其他部门，原部门按 `ownerDeptID` 依然保有可见权而调离者不可越权带走底牌；非 `crm:manage` / 非 `ADMIN` 员工新建客户时 `ownerUserID` 恒强绑本人，任何跨人指派在端云双重拦截并抛出 `.writeOrReassignPermissionDenied`。
- **`HMAC-SHA384` 盲索引脱敏防撞单零泄密不变量**：为解决严格 `DataScope` 隔离下的销售跨部门撞单问题，录单前调用 `checkDuplicateContact(companyName:phoneE164:)`——`phoneE164` 全程以 `borrowing SecureBuffer` 经轨道二加密送达服务端计算租户级 `HMAC-SHA384` 盲索引比对，响应 `CRMDuplicateCheckResultDTO` 严格仅含 `(exists, matchedOwnerDisplayName, matchedDeptID, matchedStage)`，**0 字节返回手机号、邮箱或跟进备注**，且客户端配合 `500ms` 防抖遵守服务端 `20 req/min` 防遍历限流。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`checkDuplicateContact`、`createContact` 与 `updateContact` 借用的 `phoneE164 / email / notes` `SecureBuffer` 在请求信封加密完成后立即由调用方 `zeroizeNow()`；`loadContactSecrets` 返回的 `CRMDecryptedContactSecrets` 绑定详情页防截屏表面生命周期，退出客户详情页或触发锁屏 `< 5ms` 抢占零化时立即执行 `zeroizeAll()`（复制电话号码走 `30s` 自动清空安全剪贴板）。
- **离线单元测试注入边界**：`CRMCustomerPipelineStoreTests` 注入 Mock `EncryptedTransporting`，验证 ① `DataScope.selfOnly` 普通员工新建客户传入他人 `assignedOwnerUserID` 在本地前置拦截抛 `.writeOrReassignPermissionDenied`；② `checkDuplicateContact` 命中其他部门已立项客户时精准展示归属跟进人显示名且响应与内存 0 字节暴露对方联系方式；③ 触发 `429` 精准映射 `.duplicateCheckRateLimited`；④ 关闭详情页后 `CRMDecryptedContactSecrets` 内存 100% 归零。
