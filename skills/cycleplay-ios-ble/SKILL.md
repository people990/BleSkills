---
name: cycleplay-ios-ble
description: Use when building, porting, analyzing, modifying, or extracting the iOS BLE module in Swift/OC projects — scanning, connecting, reconnecting, sending data, OTA firmware upgrade, with project-specific UUIDs and firmware APIs that vary per device. Trigger for BLE bugs, OTA changes, protocol tracing, new project porting, or refactoring the Bluetooth module into a reusable package.
---

# iOS BLE Module (CyclePlay / Swift + OC + CoreBluetooth)

## 架构分层

```
┌─────────────────────────────────────────┐
│  BLEModule/  ← 项目门面层（每个项目定制）  │
│  XxxBLEService / XxxBLECommandService   │
│  XxxBLEFirmwareService / XxxBLETypes    │
├─────────────────────────────────────────┤
│  SDK/  ← 可复用核心层（跨项目共用）        │
│  BLEManager / NORBluetoothManager       │
│  NORScannedManager / DataSyncManager    │
└─────────────────────────────────────────┘
```

Treat `NORScannedManager`, `BLEManager`, `NORBluetoothManager`, and `DataSyncManager` as separate layers even though the project currently couples them through singletons.

---

## Quick Start — Choose Reference by Task

| Task | Reference |
|------|-----------|
| Scan / connect / reconnect / delegate wiring | [references/architecture.md](references/architecture.md) |
| Service UUIDs, packet headers, `requestType` | [references/protocol-and-commands.md](references/protocol-and-commands.md) |
| STM32 / TI OAD / FRQ firmware upgrade flows | [references/ota-flows.md](references/ota-flows.md) |
| Extracting BLE into a reusable package | [references/extraction-notes.md](references/extraction-notes.md) |

---

## 移植到新项目的必改项

### 1. Service / Characteristic UUID（`NORBluetoothManager.swift`）

**最常变动**，每款设备硬件不同，向硬件团队索取 UUID 表后逐一替换：

```swift
// 主通信服务
public let bt016ServiceUUIDString             = "00005301-0000-0041-4C50-574953450000"
public let bt016WriteCharacteristicUUIDString = "00005302-0000-0041-4C50-574953450000"
public let bt016ReadCharacteristicUUIDString  = "00005303-0000-0041-4C50-574953450000"

// 版本读取服务
public let ReadVersionServiceUUIDString        = "00004301-0000-0041-4C50-574953450000"
public let versionReadCharacteristicUUIDString = "00004302-0000-0041-4C50-574953450000"

// TI OAD 升级（CC2640 芯片）
public let oadServiceUUIDString = "F000FFC0-0451-4000-B000-000000000000"

// FRQ 升级（STM32 芯片）
public let kFRQServiceUUID             = "02F00000-0000-0000-0000-00000000FE00"
public let kFRQWriteCharacteristicUUID = "FF01"
public let kFRQReadCharacteristicUUID  = "FF02"
```

### 2. 固件升级 API（`XxxBLEAdapters.swift`）

实现 `XxxBLEFirmwareServer` 协议对接新服务端，`XxxBLEFirmwareService` 不需要改动：

```swift
protocol XxxBLEFirmwareServer {
    var currentSTM32ImageSize: Int? { get }
    func checkSTM32Version(completion: @escaping (Bool, Int) -> Void)
    func downloadSTM32Firmware(forMACAddress macAddress: String, completion: @escaping (Bool) -> Void)
    func checkCC2640Version(completion: @escaping (Bool, Int) -> Void)
}
```

### 3. 设备存储（`XxxBLEAdapters.swift`）

实现 `XxxBLEDeviceStore` 协议对接新持久化方案（UserDefaults / Realm / CoreData）：

```swift
protocol XxxBLEDeviceStore {
    func saveConnectedDevice(_ device: KNPeripheral)
    func savedDevices() -> [KNPeripheral]
    func removeSavedDevice(_ device: KNPeripheral)
}
```

### 4. 门面类重命名（`BLEModule/`）

将 `CyclePlay` 前缀替换为新项目名，保持文件结构：

| 文件 | 职责 |
|------|------|
| `XxxBLEService.swift` | 扫描 / 连接 / 断开 / 重连 |
| `XxxBLECommandService.swift` | 发送指令给设备 |
| `XxxBLEFirmwareService.swift` | OTA 固件升级流程 |
| `XxxBLEAdapters.swift` | 协议定义（设备存储 / 固件服务器） |
| `XxxBLETypes.swift` | 枚举 / 结构体 / delegate 协议 |

---

## 核心流程速查

### 扫描 → 连接
```swift
BLEService.shared.startScanning()
// delegate: didUpdateScannedDevices
BLEService.shared.connect(device)
// delegate: didChangeConnectionState(.connected, deviceName:)
```

### 重连（App 启动 / 后台恢复）
```swift
BLEService.shared.setReconnectUUID(savedUUID)
BLEService.shared.reconnectIfNeeded()
```

### 发数据
```swift
BLECommandService.shared.setDeviceDate()   // 高层指令
BLECommandService.shared.sendRaw(data)     // 原始数据
```

### 接收数据
```swift
// delegate: didReceive(_ data: [UInt8])
// 解析由 DataSyncManager 负责，通过各 delegate 分发
```

### OTA 升级
```swift
// CC2640（TI OAD）
BLEFirmwareService.shared.startLegacyOAD(delegate: self)

// STM32（FRQ）
BLEFirmwareService.shared.startFRQUpgrade(delegate: self)
```

---

## Working Rules

- Check both Swift and OC code before changing OTA logic. The upgrade flow crosses `FirmwareUpgrade2ViewController`, `BLEManager`, `NORBluetoothManager`, `DataSyncManager`, `SelfTools`, `TIOADClient`, and `FRIUpdateOTAManager`.
- Preserve reconnect state intentionally. `BLEManager` persists the last connected UUID in `UserDefaults` under `preConnectedUUID_Key`, and several OTA flows depend on reconnect side effects.
- Preserve protocol symmetry. When changing a sent command, inspect the matching receive branch in `DataSyncManager.DataReceived(data:)`.
- Verify whether a device is in the normal BLE path, TI OAD path, or FRQ path before modifying services or upgrade logic.
- Expect UI controllers to reassign delegates on view load. Delegate ownership is not centralized.

---

## 移植检查清单

- [ ] 替换 `NORBluetoothManager` 中所有 UUID 常量
- [ ] 实现 `XxxBLEFirmwareServer` 协议对接新服务端 API
- [ ] 实现 `XxxBLEDeviceStore` 协议对接新持久化方案
- [ ] 重命名 `BLEModule/` 下所有文件前缀
- [ ] 更新 `Info.plist`：`NSBluetoothAlwaysUsageDescription`
- [ ] 确认 `BLEManager.UUID_Key`（`preConnectedUUID_Key`）不与旧项目冲突
- [ ] 确认 `isFRQ` 判断逻辑适用新设备（按 FRQ 服务 UUID 判断）
- [ ] 移除 app 专属耦合：`LibraryAPI`、`RealmTools`、`CustomAlertView`、`NotificationCenter` 广播

---

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 扫描不到设备 | UUID 过滤或名称过滤错误 | 检查 `NORScannedManager` 扫描时传入的 serviceUUIDs 和设备名过滤逻辑 |
| 连接后无数据 | Characteristic UUID 错误 | 用 nRF Connect 抓包确认实际 UUID |
| OAD 升级失败 | 固件下载 API 返回格式变更 | 检查 `XxxBLEFirmwareServer` 实现，确认 `imgSTM32Data` 解析正确 |
| 重连不生效 | UUID 未持久化 | 确认 `saveCurrentConnectedDevice()` 在连接成功后被调用 |
| FRQ 设备识别失败 | `isFRQ` 判断依赖服务 UUID | 确认 `kFRQServiceUUID` 与新设备匹配 |
| OTA 后无法重连 | reconnect UUID 被 OTA 流程清空 | 参考 `restoreLegacyReconnect()` 和 `oldUUID` 恢复逻辑 |

---

## References

- [references/architecture.md](references/architecture.md)
- [references/protocol-and-commands.md](references/protocol-and-commands.md)
- [references/ota-flows.md](references/ota-flows.md)
- [references/extraction-notes.md](references/extraction-notes.md)
