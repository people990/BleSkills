---
name: ios-ble-module
description: Use when building or porting an iOS BLE module in Swift/OC projects — scanning, connecting, reconnecting, sending data, OTA firmware upgrade, with project-specific UUIDs and firmware APIs that vary per device.
---

# iOS BLE Module (Swift + CoreBluetooth)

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

**门面层**对外暴露干净 API，**核心层**处理 CoreBluetooth 细节。新项目只需替换门面层配置，核心层不动。

---

## 移植到新项目的必改项

### 1. Service / Characteristic UUID（`NORBluetoothManager.swift`）

这是**最常变动**的部分，每款设备硬件不同：

```swift
// 主通信服务
public let bt016ServiceUUIDString        = "00005301-0000-0041-4C50-574953450000"
public let bt016WriteCharacteristicUUIDString = "00005302-0000-0041-4C50-574953450000"
public let bt016ReadCharacteristicUUIDString  = "00005303-0000-0041-4C50-574953450000"

// 版本读取服务
public let ReadVersionServiceUUIDString       = "00004301-0000-0041-4C50-574953450000"
public let versionReadCharacteristicUUIDString = "00004302-0000-0041-4C50-574953450000"

// TI OAD 升级服务（CC2640 芯片）
public let oadServiceUUIDString = "F000FFC0-0451-4000-B000-000000000000"
// TI_OAD_IMAGE_NOTIFY / BLOCK_REQUEST / COUNT / STATUS / CONTROL

// FRQ 升级服务（STM32 芯片）
public let kFRQServiceUUID              = "02F00000-0000-0000-0000-00000000FE00"
public let kFRQWriteCharacteristicUUID  = "FF01"
public let kFRQReadCharacteristicUUID   = "FF02"
```

**操作**：向硬件团队索取新设备的 UUID 表，逐一替换上述常量。

---

### 2. 固件升级 API（`CyclePlayBLEAdapters.swift`）

`CyclePlayBLEFirmwareServer` 协议隔离了服务端 API，新项目只需实现此协议：

```swift
protocol CyclePlayBLEFirmwareServer {
    var currentSTM32ImageSize: Int? { get }
    func checkSTM32Version(completion: @escaping (Bool, Int) -> Void)
    func downloadSTM32Firmware(forMACAddress macAddress: String, completion: @escaping (Bool) -> Void)
    func checkCC2640Version(completion: @escaping (Bool, Int) -> Void)
}
```

新项目替换实现类（当前为 `CyclePlayBLESelfToolsFirmwareServer`），对接自己的服务端接口即可，`CyclePlayBLEFirmwareService` 不需要改动。

---

### 3. 设备存储（`CyclePlayBLEAdapters.swift`）

`CyclePlayBLEDeviceStore` 协议隔离了持久化层：

```swift
protocol CyclePlayBLEDeviceStore {
    func saveConnectedDevice(_ device: KNPeripheral)
    func savedDevices() -> [KNPeripheral]
    func removeSavedDevice(_ device: KNPeripheral)
}
```

当前实现 `CyclePlayBLELibraryDeviceStore` 依赖 `LibraryAPI`。新项目替换为自己的存储实现（UserDefaults / Realm / CoreData）。

---

### 4. 门面类命名（`BLEModule/`）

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
// 开始扫描
BLEService.shared.startScanning()

// delegate 回调扫描结果
func bleService(_ s: XxxBLEService, didUpdateScannedDevices devices: [XxxBLEScannedDevice])

// 连接选中设备
BLEService.shared.connect(device)

// delegate 回调连接状态
func bleService(_ s: XxxBLEService, didChangeConnectionState state: XxxBLEConnectionState, deviceName: String?)
```

### 重连（App 启动 / 后台恢复）
```swift
BLEService.shared.setReconnectUUID(savedUUID)   // 设置上次连接的 UUID
BLEService.shared.reconnectIfNeeded()            // 触发重连
```

### 发数据
```swift
// 高层指令（推荐）
BLECommandService.shared.setDeviceDate()
BLECommandService.shared.setUnit(1)

// 原始数据
BLECommandService.shared.sendRaw(data)
```

### 接收数据
```swift
// delegate
func bleService(_ s: XxxBLEService, didReceive data: [UInt8])
// 解析交给 DataSyncManager，通过各 delegate 分发
```

### OTA 升级（两种芯片）
```swift
// CC2640（TI OAD）
let client = BLEFirmwareService.shared.startLegacyOAD(delegate: self)

// STM32（FRQ）
BLEFirmwareService.shared.startFRQUpgrade(delegate: self)
```

---

## 移植检查清单

- [ ] 替换 `NORBluetoothManager` 中所有 UUID 常量
- [ ] 实现 `XxxBLEFirmwareServer` 协议对接新服务端 API
- [ ] 实现 `XxxBLEDeviceStore` 协议对接新持久化方案
- [ ] 重命名 `BLEModule/` 下所有文件前缀
- [ ] 更新 `Info.plist`：`NSBluetoothAlwaysUsageDescription` / `NSBluetoothPeripheralUsageDescription`
- [ ] 确认 `BLEManager.UUID_Key` 存储 key 不与旧项目冲突（UserDefaults）
- [ ] 验证 `isFRQ` 判断逻辑是否适用新设备（`NORBluetoothManager` 中按服务 UUID 判断）

---

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 扫描不到设备 | UUID 过滤错误 | 检查 `NORScannedManager` 扫描时传入的 serviceUUIDs，或改为 `nil` 扫全部 |
| 连接后无数据 | Characteristic UUID 错误 | 用 nRF Connect 抓包确认实际 UUID |
| OAD 升级失败 | 固件下载 API 返回格式变更 | 检查 `XxxBLEFirmwareServer` 实现，确认 `imgSTM32Data` 解析正确 |
| 重连不生效 | UUID 未持久化 | 确认 `saveCurrentConnectedDevice()` 在连接成功后被调用 |
| FRQ 设备识别失败 | `isFRQ` 判断依赖服务 UUID | 确认 `kFRQServiceUUID` 与新设备匹配 |
