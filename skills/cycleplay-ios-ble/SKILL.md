---
name: cycleplay-ios-ble
description: Analyze, modify, or extract the Bluetooth stack in the CyclePlay iOS app. Use when working on CoreBluetooth scanning, connection and reconnection, characteristic discovery, packet send and receive logic, saved device handling, or firmware update flows in `CyclePlay/SDK`, `CyclePlay/FirmwareUpgrade`, and the Objective-C OAD helpers bridged into Swift. Trigger this skill for BLE bugs, OTA changes, protocol tracing, or efforts to refactor the Bluetooth module into a reusable package or skill.
---

# CyclePlay iOS BLE

## Overview

Use this skill to navigate CyclePlay's mixed Swift and Objective-C Bluetooth implementation without re-discovering the architecture each time. Start from the reference that matches the task, then read only the relevant source files.

## Quick Start

Choose the reference by task:

- Read [references/architecture.md](references/architecture.md) for scan, connect, reconnect, delegate wiring, and singleton ownership.
- Read [references/protocol-and-commands.md](references/protocol-and-commands.md) for service UUIDs, characteristic mapping, packet headers, and `requestType` semantics.
- Read [references/ota-flows.md](references/ota-flows.md) for STM32/MM32 updates, TI OAD, FRQ OTA, server lookups, and reconnect behavior after firmware updates.
- Read [references/extraction-notes.md](references/extraction-notes.md) before extracting BLE code into a package, module, or reusable skill.

## Working Rules

- Treat `NORScannedManager`, `BLEManager`, `NORBluetoothManager`, and `DataSyncManager` as separate layers even though the project currently couples them through singletons.
- Check both Swift and Objective-C code before changing OTA logic. The upgrade flow crosses `FirmwareUpgrade2ViewController`, `BLEManager`, `NORBluetoothManager`, `DataSyncManager`, `SelfTools`, `TIOADClient`, and `FRIUpdateOTAManager`.
- Preserve reconnect state intentionally. `BLEManager` persists the last connected UUID in `UserDefaults`, and several flows depend on reconnect side effects after disconnects or upgrades.
- Preserve protocol symmetry. When changing a sent command, inspect the matching receive branch in `DataSyncManager.DataReceived(data:)`.
- Verify whether a device is in the normal BLE path, TI OAD path, or FRQ path before modifying services, names, or upgrade logic.
- Expect UI controllers to reassign delegates on view load and view appearance. Delegate ownership is not centralized.

## Extraction Workflow

When asked to encapsulate the BLE module:

1. Read [references/architecture.md](references/architecture.md) and [references/extraction-notes.md](references/extraction-notes.md) first.
2. Separate reusable BLE concerns from app concerns:
   - Reusable: scanning, connection, service discovery, packet transport, OTA orchestration.
   - App-specific: alerts, view controller state, Realm cleanup, `LibraryAPI`, `NotificationCenter`, analytics, and localized strings.
3. Keep protocol and firmware-server adapters explicit instead of hiding them inside one manager.
4. Keep the two OTA families separate during refactoring: STM32/MM32 custom packets versus CC2640/FRQ OAD.

## References

- [references/architecture.md](references/architecture.md)
- [references/protocol-and-commands.md](references/protocol-and-commands.md)
- [references/ota-flows.md](references/ota-flows.md)
- [references/extraction-notes.md](references/extraction-notes.md)
