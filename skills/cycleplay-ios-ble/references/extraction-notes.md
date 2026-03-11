# Extraction Notes

## Goal

If you want to turn the Bluetooth portion of CyclePlay into a reusable module or a high-value skill, do not copy files wholesale. Extract explicit responsibilities and leave app-specific policy behind.

## Recommended Module Split

Create boundaries like these:

- `DeviceScanner`
  - wrap `CBCentralManager` scanning and name filtering
  - replace `NORScannedManager`
- `BluetoothSession`
  - own connect, disconnect, service discovery, characteristic discovery, and notify enablement
  - replace most of `NORBluetoothManager`
- `ProtocolEngine`
  - own packet constants, send helpers, receive parsing, and request-state transitions
  - split out of `DataSyncManager`
- `FirmwareCoordinator`
  - orchestrate version checks, permission notifications, and OTA branch selection
  - replace view-controller-owned upgrade policy
- `PersistenceAdapter`
  - abstract `UserDefaults`, saved UUID, cached versions, and saved device list
- `FirmwareServerAdapter`
  - abstract `SelfTools` and `HttpsManager`

## App-Specific Couplings To Remove

These should not stay inside a reusable BLE module:

- `UIViewController` alerts and loading indicators
- `KNLibs`
- `CustomAlertView`
- `LibraryAPI` and `DataManager`
- `RealmTools`, `RealTimeModel`, and trip cleanup
- direct `NotificationCenter` broadcasting for sync UI
- localized strings and screen-specific decisions

## Swift And Objective-C Boundary

The current OTA implementation depends on Objective-C classes imported through the bridging header. A reusable extraction has three realistic options:

- keep a mixed-language package/module
- rewrite the Objective-C OTA helpers in Swift
- keep OTA as adapter interfaces and leave implementation in the app

Do not pretend the current module is pure Swift.

## Safe Extraction Order

1. Extract constants and packet headers out of `BaseDataSyncManager`.
2. Extract scanning and connection without changing behavior.
3. Extract protocol parsing and command sending next.
4. Isolate OTA into:
   - STM32/MM32 custom OTA
   - TI OAD
   - FRQ OTA
5. Move persistence and app cleanup behind interfaces.
6. Move UI-specific handling out of BLE delegates last.

## High-Risk Behaviors

- `DataSyncManager` uses one `requestType` integer to track unrelated asynchronous conversations.
- `BLEManager.didDisconnectPeripheral()` combines reconnect logic with UI delegate updates and data cleanup.
- Firmware flows depend on reconnect side effects after a disconnect.
- Controllers reassign `BLEManager.deviceStatedelegate`, so changing screen order can change BLE callback behavior.

## What A Skill Should Preserve

A good skill for this codebase should preserve:

- the file map
- the normal connect bootstrap sequence
- the two OTA families and FRQ variant
- the UUIDs and packet headers that define protocol behavior
- the list of app-level couplings that must be removed during extraction

That is the minimum context another agent needs to modify or extract this BLE stack safely.
