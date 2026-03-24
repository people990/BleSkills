# OTA Flows

## OTA Families

CyclePlay currently supports two firmware-update families plus one FRQ-specific variant:

- STM32/MM32 update over the normal custom BLE transport using `DataSyncManager`
- Legacy TI OAD update using `TIOADClient`
- FRQ update using `FRIUpdateOTAManager` over the FRQ OTA characteristics

Do not merge these mentally. They share screens and helpers, but the transport and state machines differ.

## Shared Server Dependency

Firmware checks and downloads are not purely local BLE operations.

- `SelfTools.currentFirmwareVersionServerSuccess(...)`
  - checks server version for CC2640 or FRQ depending on `SelfTools.isFRQ`
- `SelfTools.requestServerVersionForSTM32Success(...)`
  - checks server version for STM32
- `SelfTools.requestSTM32ServerDataForMacaddress(...)`
  - downloads the STM32/MM32 image and converts hex text into `imgSTM32Data`
- `FRIUpdateOTAManager.requestServerDataForDevice(...)`
  - downloads the FRQ image
- `TIOADClient.requestServerDataForMacaddress(...)`
  - downloads the TI OAD image

If you extract BLE into a reusable module, treat firmware download as an injected dependency, not a hidden side effect.

## STM32/MM32 Custom OTA

Primary path:

1. `FirmwareUpgrade2ViewController.startSTM32Version()` checks server version.
2. `SelfTools.requestSTM32ServerDataForMacaddress(...)` downloads the image and fills `imgSTM32Data`.
3. `BLEManager.setBikeBinFile()` delegates to `DataSyncManager.setBikeBinFile(...)`.
4. `DataSyncManager` sends:
   - `0x8E` for STM32, or
   - `0x9E` for MM32/FRQ
5. Device responds with `0x91`.
6. The app sends repeated `0x8F + 32-byte block` payloads.
7. Device responds with `0x92` between blocks.
8. The manager waits for final completion or timeout handling.

Important flags:

- `START_M32_FLAG`
- `M32_UPDATE_SUCCESS_FLAG`
- `start32TimeOut`
- `requestTimeOut`
- `otaState`

Timeouts:

- overall update timeout: 310 seconds
- delayed retry of the start packet: 10 seconds
- final completion wait after the last block: 60 seconds

## Legacy CC2640 TI OAD

This path uses `TIOADClient`.

Normal flow:

1. Firmware screen checks whether the connected device is already advertising as `OAD Persistent App` or `OAD Persistent APP`.
2. If not, it sends `BLEManager.setOTAMode()`, which calls `DataSyncManager.setOTAMode(...)`.
3. The device reboots into OAD mode and disconnects.
4. The app reconnects to the OAD peripheral and starts `TIOADClient`.
5. `TIOADClient` discovers OAD characteristics and pushes the image.
6. On success, the app sends `BLEManager.startUpdateVersionNoti(Type: 3)` and reconnects to the normal device UUID.

Important implementation detail:

- `FirmwareUpgrade2ViewController` stores `BLEManager.oldUUID` before OAD mode so it can restore reconnect behavior after the OAD peripheral disconnects.

## FRQ OTA

FRQ devices expose the dedicated OTA service `02F00000-0000-0000-0000-00000000FE00` with `FF01` and `FF02`.

Flow:

1. `NORBluetoothManager` detects both FRQ characteristics and sets `isFRQ = true`.
2. Firmware screen starts `startFRQDeviceUpdate()`.
3. `FRIUpdateOTAManager.requestServerDataForDevice(...)` downloads the image and notifies its delegate with `onOTAUpdateStart`.
4. The screen responds by calling `BLEManager.startUpdateVersionNoti(Type: 2)`.
5. `DataSyncManager.setVersionNoti(..., Type: 2)` sends `0x71 0x02` and waits for `0x91`.
6. When `DataSyncManager` receives the `0x91` ack under `requestType == 6`, it raises `OTAErrorCode.allowUpdate`.
7. The screen handles `.allowUpdate` by calling `BLEManager.bluetoothManager?.allowFRQUpdate()`.
8. `FRIUpdateOTAManager` performs the actual block transfer over `FF01` and `FF02`.
9. On completion, the screen sends `BLEManager.startUpdateVersionNoti(Type: 3)`.

This handshake means the FRQ OTA transport is split across two systems:

- permission and status notifications through `DataSyncManager`
- payload transfer through `FRIUpdateOTAManager`

## Failure Signals

Watch these sources when debugging OTA failures:

- `DataSyncManager.didDisconnectPeripheral()`
- `DataSyncManager.OTA_DEVICE_RUNNING_HEADER`
- `DataSyncManager.UPDATE_FAIL_HEADER`
- `TIOADClient` states such as `tiOADClientDisconnectedDuringDownload`, `tiOADClientImageTransferFailed`, and `tiOADClientCompleteFeedbackFailed`
- `FRIUpdateOTAManagerDelegate.onOTAUpdateStatusFailure`

## Reconnect And State Quirks

- OTA logic mutates saved UUID state to force reconnect behavior.
- OAD mode changes the peripheral name and sometimes requires a fresh scan.
- `BLEManager` cleans up trip and Realm data on some disconnect paths, so upgrade-time disconnects are not isolated from the rest of the app.
- FRQ and normal BLE services may coexist on the same peripheral.
