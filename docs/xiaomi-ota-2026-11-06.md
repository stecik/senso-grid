# First Xiaomi LYWSD03MMC: OTA and BTHome verification

Verified on November 6, 2026 with one of the user's devices. At this stage SensoGrid did not yet support this protocol; neither its production collector nor the Debian deployment was changed.

## Identification

- Packaging: LYWSD03MMC, SKU NUN4106CN, manufactured 2025.10.
- Original GATT metadata: HW B1.5, software 0159, firmware 2.1.1_0159.
- After installing ATC: HW B1.1, firmware 5.9, identification github.com/pvvx.
- Current BLE name: ATC_5E0001.
- MAC before and after the update: 02:00:00:5E:00:01.

The hardware designation differs between the original and alternative firmware. In the author's flasher, B1.1 corresponds to index 14, commented as a 2025 B1.6 variant. This is not a physical board change; the actual PCB marking was not verified. The user confirmed that temperature and humidity displayed correctly on the LCD after the update.

## Procedure performed

1. The user added one sensor to Xiaomi Home, Czech Republic/Europe region.
2. Xiaomi Cloud Tokens Extractor v1.5.1 was downloaded from its official release; SHA-256 matched the GitHub asset metadata. Sign-in used a QR code and then the de server was selected. The extractor was closed after obtaining the data.
3. Device ID, the 12-byte Mi Token, and the 16-byte BLE Bindkey were entered in TelinkMiFlasher. Sign-in returned “Login successful.” This document contains none of those credentials.
4. First OTA: Original_OTA_Xiaomi_LYWSD03MMC_v2.1.1_0159c.bin, 105,760 bytes, completed in 104.544 seconds. The device reconnected after restarting.
5. Second sign-in and OTA: bin/ATC_v59.bin, 86,308 bytes before the signature file was added, completed in 88.22 seconds.
6. After restarting and two automatic reconnection attempts, the flasher read firmware V5.9. A short notification test confirmed live readings; notifications were then stopped and the connection closed.

Credentials were not saved to a file. The default ATC configuration was retained; encryption, record deletion, MAC, PIN, and calibration settings were not changed.

## Current configuration

- BTHome v2, service UUID 0xFCD2.
- Default advertisement packets are unencrypted. Devices in Bluetooth range can read them.
- Advertising interval 2,500 ms; measurements every 10 seconds.
- Transmit power about 0 dBm; LE Long Range disabled.
- Reception needs no persistent or periodic GATT connection.

## Advertisement verification without a connection

A standalone Windows Bleak scanner received advertisements only, without BleakClient or GATT operations. A successful 35-second capture contained eight processed packets from the sensor. This is not a radio packet-loss measurement because Windows/Bleak may merge or filter repeated advertisements. The scanner used active mode, so it may have sent scan requests; this did not prove purely passive radio operation.

Example received 0xFCD2 service payload:

\`\`\`text
40 00 21 01 5a 02 63 09 03 dd 10
\`\`\`

- BTHome v2, unencrypted.
- Packet ID 33.
- Battery 90% (firmware estimate).
- Temperature 24.03 °C.
- Humidity 43.17%.
- RSSI at reception about -57 dBm, specific to this test position.

An auxiliary packet carrying 2.925 V and power/opening states was also received. A packet need not contain all values at once. A future collector must merge individual fields by MAC and must not clear temperature/humidity when an auxiliary packet arrives. Voltage or GPIO-state packets alone must not refresh the climate measurement's age.

Long-term stability and battery life had not yet been measured. This test did not establish that the SensoGrid app already stored these data.

## References

- [Firmware and device support](https://github.com/pvvx/ATC_MiThermometer)
- [First OTA for 0159 and newer hardware variants](https://github.com/pvvx/ATC_MiThermometer/issues/602)
- [TelinkMiFlasher](https://pvvx.github.io/ATC_MiThermometer/TelinkMiFlasher.html)
- [Token extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor/releases/tag/v1.5.1)
- [BTHome v2 format](https://bthome.io/format/)

A working screenshot and temporary verification scanner are in the ignored .logs/xiaomi-tools/v1.5.1/ directory. Credentials do not belong in the repository.
