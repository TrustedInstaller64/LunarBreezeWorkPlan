# `01-CustomerPipelineService` · 客户台账四阶段流转与 L4 密文保护契约

## 对应未来源码文件（`Sources/ServerCRM/`）
- `CRMAuthorizationPolicy.swift` — 客户读取 `dataScope` 过滤与写删权限（`owner_id == caller || crm:manage || ADMIN`）纯函数判定器
- `CRMContactService.swift` — `crm_contact` CRUD、阶段变更与 `phone` / `email` / `notes` L4 绑定加解密服务
- `CRMController.swift` — `/api/crm/contacts/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerCRMError: Error, Sendable, Equatable {
    case contactNotFoundOrOutOfScope
    case contactWritePermissionDenied
    case invalidPipelineStage(String)
}

public protocol CRMContactManaging: Sendable {
    func upsertContact(
        callerUserID: Int64,
        callerPerms: Set<RBACPermission>,
        existingContactID: Int64?,
        companyName: String,
        contactName: String,
        stage: String,
        ownerID: Int64,
        phone: borrowing SecureBuffer,
        email: borrowing SecureBuffer,
        notes: borrowing SecureBuffer
    ) async throws(ServerCRMError) -> Int64

    func deleteContact(callerUserID: Int64, callerPerms: Set<RBACPermission>, contactID: Int64) async throws(ServerCRMError)
}
```

## 前置条件与安全不变量
- **防跨行移植与越权不变量**：`phone`、`email`、`notes` 三列分别绑定 `crm_contact|<column>|<id>` AAD 执行硬件 `AES-256-GCM` 加密；非 `owner_id` 且无 `crm:manage` 的员工执行 `upsertContact`（针对既有 ID）或 `deleteContact` 必 100% 抛 `.contactWritePermissionDenied`（HTTP `403`）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：客户手机、邮箱与跟进备注在 L4 密封落库后于同一作用域内立即 `zeroizeNow()`。
- **测试注入边界**：单测验证普通员工 A 尝试修改员工 B 名下客户阶段 100% 返回 `.contactWritePermissionDenied`，赋予 `crm:manage` 后成功流转并写入审计记录。
