# Protocol And Commands

## Services And Characteristics

Normal custom BLE channel in `NORBluetoothManager`:

- Service: `00005301-0000-0041-4C50-574953450000`
- Write characteristic: `00005302-0000-0041-4C50-574953450000`
- Read/notify characteristic: `00005303-0000-0041-4C50-574953450000`

Version service:

- Service: `00004301-0000-0041-4C50-574953450000`
- Characteristic: `00004302-0000-0041-4C50-574953450000`

Legacy TI OAD services:

- OAD service: `F000FFC0-0451-4000-B000-000000000000`
- OAD image notify: `F000FFC1-0451-4000-B000-000000000000`
- OAD image block request: `F000FFC2-0451-4000-B000-000000000000`
- OAD count: `F000FFC3-0451-4000-B000-000000000000`
- OAD status: `F000FFC4-0451-4000-B000-000000000000`
- OAD control: `F000FFC5-0451-4000-B000-000000000000`
- Additional write service: `F000FFD0-0451-4000-B000-000000000000`
- Additional write characteristic: `F000FFD1-0451-4000-B000-000000000000`

FRQ OTA channel:

- Service: `02F00000-0000-0000-0000-00000000FE00`
- Write characteristic: `FF01`
- Read/notify characteristic: `FF02`

## Device Name Filters

Scanning currently treats these names as relevant:

- `E-bike_`
- `OAD Persistent App`
- `OAD Persistent APP`

The scanner also checks prefixes and substrings, so name matching is part exact and part fuzzy.

## `DataSyncManager` Receive Headers

Key receive headers defined in `BaseDataSyncManager`:

- `0x81`: memory metadata
- `0x82`: step count record
- `0x83`, `0x84`, `0x85`, `0x96`: reused across real-time or record flows
- `0x90`: update status
- `0x91`: OTA ack or update permission response
- `0x92`: next OTA block request/ack
- `0x93`: OTA completion response
- `0x94`: OTA failure
- `0x98`: device running, OTA blocked
- `0xB0`: firmware version
- `0xB1`: MAC address

## `DataSyncManager` Send Headers

Headers that matter most for BLE and OTA work:

- `0x60`: request firmware version
- `0x67`: get MAC address
- `0x6A`: request device settings/bootstrap data
- `0x71`: notify device about upgrade stage
- `0x7A`: request hardware version
- `0x8A`: query DFU mode
- `0x8E`: start STM32 OTA
- `0x8F`: send STM32 OTA payload block
- `0x9D`: query MM32 update status on FRQ devices
- `0x9E`: start MM32 OTA

## `requestType` Meanings

`DataSyncManager.requestType` multiplexes several asynchronous conversations:

- `1`: sending STM32/MM32 image data
- `2`: waiting for MM32 `0x91` ack after `getDfuMode()`
- `3`: querying whether FRQ/MM32 is already in update state
- `4`: app-specific mode switch flow
- `5`: app-specific real-time flow
- `6`: waiting for `0x71` upgrade permission ack before CC2640/FRQ OTA

If you change OTA or bootstrap flows, inspect every branch conditioned on `requestType`.

## Characteristic Discovery Rules

`NORBluetoothManager` treats a peripheral as "ready" only when:

- the normal custom read characteristic is found
- the normal custom write characteristic is found
- notify is enabled on the normal read characteristic

FRQ characteristics are discovered independently:

- if both `FF01` and `FF02` are present, `isFRQ = true`
- FRQ detection does not replace the normal ready callback

This means a device can expose both the normal channel and an FRQ OTA channel at the same time.

## Version Bootstrap Sequence

After a normal connection becomes ready:

1. `BLEManager.peripheralReady()` calls `setParameFirst()`
2. `DataSyncManager.setParame2Device()` calls `getDfuMode()`
3. `getDfuMode()` sends `0x8A` and then usually calls `getVersion()`
4. Version response `0xB0` causes `receivedVersion`, then `getHwVersionFor()`, then `getMacAddress(...)`
5. On FRQ devices, the manager additionally probes MM32 update state before requesting full device settings

## Persistence And Identifiers

- `BLEManager` stores the reconnect identifier in `UserDefaults`
- `DataManager` stores a lightweight `KNPeripheral` with `name` and `uuid`
- OTA flows temporarily mutate reconnect state, so identifier handling matters during refactors
