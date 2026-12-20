# `01-ShiftAndGeoFencePunch` · `dayCutoffHour` 跨零点多班次与电子围栏打卡契约

## 对应未来源码文件（`Sources/LunarBreezeAttendance/Public/`、`Stores/`、`Views/`、`Components/` · 单文件 `<= 300` 行）
- `Public/AttendanceModule.swift` — 实现 `FeatureModuleContract`（`.attendance`），响应 `AppRoute.attendanceHome(month:)`
- `Public/AttendanceClientError.swift` — 考勤客户端编译级错误与非 `Codable` 本地视图快照定义
- `Stores/ShiftRuleResolver.swift` — 班次覆盖全局规则优先级解析器与基于 `AttendanceShiftDTO.dayCutoffHour` 的跨零点归属考勤日纯函数计算器
- `Stores/AttendancePunchStore.swift` — 注入 `LocationCoordinateProviding` 的软/硬电子围栏与 IP 白名单双模打卡状态管理
- `Views/AttendancePunchView.swift`、`Views/ShiftManagementSheet.swift`、`Components/FenceDistanceCard.swift`

## Swift 6 公开接口契约
```swift
public enum AttendanceClientError: Error, Sendable, Equatable {
    case locationPermissionDeniedOrUnavailable
    case invalidFenceRadius(Int) // 必须处于 1...50_000m
    case invalidDayCutoffHour(Int) // 必须处于 0...12
    case outsideStrictGeoFenceAndIPWhitelist(distanceMeters: Double)
    case appealPermissionDenied
    case spreadsheetFailed(SpreadsheetError)
    case exportFailed(ExportError)
    case cryptoFailed(CryptoError)
    case network(NetworkError)
}

// 上/下班打卡槽位枚举 AttendancePunchSlot 已统一归口至 L0 LunarBreezeModels 同源共享。

/// 已解封的当日双槽位考勤本地视图快照（非跨网 Codable 类型；底层跨网传输归口于 L0 LunarBreezeModels）。
public struct AttendanceTodayStatusSnapshot: Sendable, Equatable {
    public let attributedWorkDateISO: String
    public let effectiveShift: AttendanceShiftDTO
    public let fenceMode: AttendanceFenceMode
    public let checkInEpochMs: Int64?
    public let checkInStatus: String?
    public let checkOutEpochMs: Int64?
    public let checkOutStatus: String?
}

public struct LocationFixSample: Sendable, Equatable {
    public let latitude: Double
    public let longitude: Double
    public let horizontalAccuracyM: Double
}

public protocol LocationCoordinateProviding: Sendable {
    func requestCurrentCoordinate() async throws(AttendanceClientError) -> LocationFixSample
}

@MainActor
public protocol AttendancePunchOperating {
    /// 按生效班次的 dayCutoffHour（默认凌晨 4 点）纯函数推导当前时刻归属的考勤日 YYYY-MM-DD（防跨零点夜班凌晨签退错绑次日）。
    func resolveAttributedWorkDateISO(
        punchDate: Date,
        shift: AttendanceShiftDTO,
        timeZone: TimeZone
    ) -> String

    /// 获取当日考勤态势（消费服务端 GET /api/attendance/today 返回的 L0 TodayPunchStatusDTO 结合生效 AttendanceShiftDTO 构造本地快照）：服务端与端侧统一按「员工专属班次 (UserDTO.shiftID) > 默认班次 (AttendanceShiftDTO.isDefault) > 全局兜底规则」优先级匹配生效 AttendanceShiftDTO。
    func fetchTodayStatus() async throws(AttendanceClientError) -> AttendanceTodayStatusSnapshot

    /// 按指定上/下班槽位打卡：strict_geo 模式下当且仅当非公司白名单 IP 且球面距离超出围栏半径（1...50_000m）时拒绝打卡。
    func punch(
        slot: AttendancePunchSlot,
        coordinate: LocationFixSample?
    ) async throws(AttendanceClientError) -> AttendanceTodayStatusSnapshot

    /// 保存或更新班次（需 attendance:manage 权限，强制校验 dayCutoffHour ∈ 0...12）。
    func saveShift(_ shift: AttendanceShiftDTO) async throws(AttendanceClientError) -> AttendanceShiftDTO

    func updateFenceRule(
        mode: AttendanceFenceMode,
        officeLat: Double,
        officeLng: Double,
        radiusM: Int,
        ipPrefixes: [String]
    ) async throws(AttendanceClientError)
}
```

## 前置条件与安全不变量
- **`dayCutoffHour` 跨零点切日线不变量**：所有夜班及凌晨打卡必须以当前生效 `AttendanceShiftDTO.dayCutoffHour`（合法区间 `0...12`，默认 `4`）作为考勤日切换分界线——本地班次时区小时数 `< dayCutoffHour` 的凌晨签退恒归属前一自然日 `workDateISO`，彻底消除跨零点夜班下班卡冲掉次日上班卡或误判前日缺卡。
- **班次覆盖全局规则严格优先级不变量**：考勤上下班标准时间、`lateToleranceMinutes`、`dayCutoffHour` 与工作日集合严格遵循 **`员工专属绑定班次（UserDTO.shiftID 非空） > 组织默认班次（AttendanceShiftDTO.isDefault == true） > 企业全局基础考勤配置`** 三级覆盖链，高优先级显式字段 100% 覆盖低优先级全局默认值。
- **围栏半径与双模防作弊不变量**：`radiusM` 前置校验闭区间 `1...50_000`；`.strictGeo` 模式下满足「位于白名单 IP 前缀内」**或**「Haversine 距离 `<= radiusM`」任一条件即放行，两者皆不满足必抛 `.outsideStrictGeoFenceAndIPWhitelist`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`LocationCoordinateProviding` 采集的高精度经纬度仅在打卡请求序列化栈帧内瞬时封装进 L2 会话 AEAD 信封（服务端落库即转 L4 加密），严禁写入客户端明文日志、`UserDefaults` 或未加密本地缓存；锁屏 `< 5ms` 零化时清空内存今日打卡坐标快照。
- **离线单元测试注入边界**：`AttendanceShiftAndPunchTests` 注入虚拟时钟与 Mock `LocationCoordinateProviding`，参数化验证 ① `dayCutoffHour = 4` 时 `02:30` 签退精准归入前一日班次、`04:05` 上班打卡归入当日班次；② 员工专属夜班覆盖全局朝九晚六默认规则；③ `strictGeo` × 内外网 IP × 围栏内外四象限判定 100% 精确。
