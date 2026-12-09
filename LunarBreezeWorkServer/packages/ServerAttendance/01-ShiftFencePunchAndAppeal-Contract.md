# `01-ShiftFencePunchAndAppeal` · 考勤围栏打卡、补卡审核与月报契约

## 对应未来源码文件（`Sources/ServerAttendance/`）
- `HaversineAndIPFenceJudge.swift` — 球面距离计算（`1..50,000m`）与 CIDR/前缀白名单软硬双模纯函数判定器
- `AttendancePunchService.swift` — 员工班次解析、`UNIQUE(user_id, work_date)` 打卡记录幂等更新与 L4 坐标/IP 加密器
- `AttendanceAppealAndLeaveSyncService.swift` — 补卡申诉审核修正与请假审批通过后的考勤状态联动写入器
- `AttendanceReportExporter.swift` — 按 `dataScope` 导出防公式注入的月度汇总 `.xlsx` / `.csv`
- `AttendanceController.swift` — `/api/attendance/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerAttendanceError: Error, Sendable, Equatable {
    case outsideHardFenceAndIPWhitelist(distanceMeters: Double)
    case invalidFenceRadius(Int)
    case appealPermissionDenied
}

public protocol AttendanceManaging: Sendable {
    func recordPunch(
        userID: Int64,
        verifiedClientIP: String,
        latitude: Double?,
        longitude: Double?,
        isCheckOut: Bool
    ) async throws(ServerAttendanceError) -> String // "NORMAL" | "LATE" | "EARLY" | "OUTSIDE_SOFT"

    func reviewAppeal(
        reviewerUserID: Int64,
        appealID: Int64,
        approved: Bool,
        reviewNote: borrowing SecureBuffer
    ) async throws(ServerAttendanceError)
}
```

## 前置条件与安全不变量
- **围栏边界不变量**：配置考勤规则时 `fence_radius_m` 严格校验闭区间 `1...50_000`；硬限制模式下当且仅当「地理位置超半径 **且** `verifiedClientIP` 不在白名单内」时阻断抛 `.outsideHardFenceAndIPWhitelist`（满足其一即放行）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：员工瞬时经纬度格式化串、客户端 IP 与补卡理由 `reason` 在完成 `L4ColumnSealing` 封装落库后立即清零。
- **测试注入边界**：固定虚拟时区与时钟（`Asia/Shanghai` 跨零点与容差分钟边界），参数化校验软/硬围栏 × 内外网 IP 组合判定 100% 准确。
