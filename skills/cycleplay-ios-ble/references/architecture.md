# Architecture

## Scope

This document maps the Bluetooth implementation used by the app today. The code is split across Swift UI controllers, Swift BLE managers, a protocol/state manager, and Objective-C OTA helpers exposed through the bridging header.

## Layer Map

- `CyclePlay/SDK/Scan/NORScannedManager.swift`
  - Owns scanning with its own `CBCentralManager`.
  - Filters discovered devices by name.
  - Publishes scan results through `NORScannedManagerDelegate`.
- `CyclePlay/SDK/Demo/eBikeOAD/BLESDK/BLEManager.swift`
  - App-facing singleton.
  - Owns reconnect state, top-level device state, and delegates used by screens.
  - Wraps `NORBluetoothManager`.
- `CyclePlay/SDK/Demo/eBikeOAD/BLESDK/NORBluetoothManager.swift`
  - Core transport layer.
  - Connects peripherals, discovers services/characteristics, enables notifications, and forwards raw packets.
  - Detects whether FRQ OTA characteristics are present.
- `CyclePlay/SDK/Demo/eBikeOAD/BLESDK/DataSyncManager.swift`
  - Protocol state machine.
  - Parses incoming packets, sends device commands, syncs history and settings, tracks OTA state, and raises OTA errors.
- `CyclePlay/FirmwareUpgrade/FirmwareUpgrade2ViewController.swift`
  - High-level OTA coordinator used by the app.
  - Chooses STM32/MM32 versus CC2640/FRQ upgrade branches.
- `CyclePlay/SDK/Demo/eBikeOAD/Classes/*.m`
  - Objective-C helpers for firmware server access and OTA execution.
  - Main classes: `SelfTools`, `TIOADClient`, `FRIUpdateOTAManager`, `FRIBluetooth`, `HttpsManager`.

## Entry Points

- Pairing screen: `Controllers/Device/AddDevice/AddDeviceStep2ViewController.swift`
  - Starts scans through `NORScannedManager.singleInstance`.
  - Passes the scanned `CBCentralManager` into `BLEManager.firstConnect`.
- Saved devices screen: `Controllers/Device/MyDevices/MyDevicesViewController.swift`
  - Uses stored `KNPeripheral` metadata from `LibraryAPI`.
  - Calls the same `BLEManager` connect and disconnect APIs.
- Firmware screen: `FirmwareUpgrade/FirmwareUpgrade2ViewController.swift`
  - Calls version-check APIs, starts OTA, handles progress and reconnect prompts.

## Normal Connection Lifecycle

1. `NORScannedManager` creates a `CBCentralManager` on a background queue.
2. When Bluetooth becomes `.poweredOn`, it retrieves already connected peripherals for DFU/ANCS/OAD-related services and starts scanning.
3. The scan UI selects a `CBPeripheral` and passes both the selected peripheral and the scanner's central manager into `BLEManager.firstConnect`.
4. `BLEManager` creates `NORBluetoothManager` with that manager, sets delegates, and stores the peripheral UUID in `UserDefaults`.
5. `NORBluetoothManager` connects, discovers services, discovers characteristics, enables notifications, and forwards `peripheralReady()`.
6. `BLEManager.peripheralReady()` resets OTA flags and immediately calls `setParameFirst()`.
7. `setParameFirst()` delegates to `DataSyncManager.setParame2Device`, which starts the version and DFU-mode handshake.

## Reconnect Lifecycle

- Reconnect state lives in `BLEManager.UUID_Key` (`preConnectedUUID_Key`).
- `BLEManager.reConnect()` creates a fresh `CBCentralManager` and immediately calls `didDisconnectPeripheral()` to reuse the reconnect branch.
- If a stored UUID exists, `BLEManager.didDisconnectPeripheral()` calls `retrievePeripherals(withIdentifiers:)` on the active central manager and reconnects automatically.
- Manual disconnect clears the saved UUID and stops the reconnect path.

## Singleton and Persistence Dependencies

- `NORScannedManager.singleInstance`
- `BLEManager.singleInstance`
- `DataSyncManager.singleInstance`
- `SelfTools.shareInstance()`
- `LibraryAPI.shared`

Important persistence behavior:

- Saved devices in `DataManager` and `LibraryAPI` store only `name` and `uuid`, not a live `CBPeripheral`.
- Live peripherals are rebuilt later by rescanning or by `retrievePeripherals(withIdentifiers:)`.
- Version numbers and hardware version are cached in `UserDefaults`.

## Mixed Swift and Objective-C Boundary

The bridging header imports:

- `SelfTools`
- `TIOADClient`
- `TIOAD`
- `FRIUpdateOTAManager`
- `FRIBluetooth`
- `HttpsManager`

Do not treat OTA as a pure Swift subsystem. Any extraction or refactor has to account for these Objective-C classes and the bridging header.

## Refactor Pressure Points

- `DataSyncManager` is not just a parser. It mixes packet parsing, command sending, history sync, version bootstrap, and OTA control flags.
- View controllers own too much OTA policy.
- Delegate assignment is screen-driven, so multiple screens can overwrite BLE callbacks.
- Device cleanup on disconnect reaches into Realm and trip storage through `BLEManager.deviceAutoDisconnectClearRealmData`.
