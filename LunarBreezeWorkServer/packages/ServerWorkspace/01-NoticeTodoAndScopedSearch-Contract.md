# `01-NoticeTodoAndScopedSearch` · 工作台、公告信箱与受控检索契约

## 对应未来源码文件（`Sources/ServerWorkspace/`）
- `WorkspaceDashboardAggregator.swift` — 待审计数、今日考勤状态、未读公告/通知与近期待办四合一聚合器
- `AnnouncementAndInboxService.swift` — `sys_announcement` 置顶/已读回写与 `sys_notification` L4 密文存取
- `PersonalTodoService.swift` — `todo_item` 仅本人可见 CRUD（L4 `title` 绑定 `user_id`）
- `DataScopeSearchService.swift` — 同事、可见审批单、可见多维表、有权限 Wiki、公共/部门盘与可见 CRM 的受控检索器
- `WorkspaceController.swift` — `/api/workspace/*`、`/api/notices/*`、`/api/todos/*` 与 `/api/search` 路由装配

## Swift 6 公开接口契约
```swift
public protocol ScopedWorkspaceSearching: Sendable {
    func executeScopedSearch(
        callerUserID: Int64,
        callerDeptID: Int64,
        callerScope: DataScope,
        queryKeyword: borrowing SecureBuffer,
        limitPerCategory: Int
    ) async throws -> Data // L2 加密出站的分类命中 DTO JSON
}
```

## 前置条件与安全不变量
- **先鉴权裁剪后解密不变量**：`executeScopedSearch` 必须在 SQL 层先按 `callerScope`（`SELF / DEPT / DEPT_AND_SUB / ALL`）与 `wiki_space_acl` 锁定当前用户有权访问的行主键集合，仅解密授权行进行关键词比对，彻底杜绝跨部门搜索侧信道。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`queryKeyword` 与每批次瞬时解密的标题缓冲在组装完命中结果 JSON 并交由 L2 网关密封后立即清零，严禁将用户搜索词写入任何日志。
- **测试注入边界**：构造 A/B 两独立部门测试数据，断言 `DataScope.deptOnly` 的 A 部门员工搜索 B 部门私有 Wiki/审批/CRM 关键词命中数恒为 `0`。
