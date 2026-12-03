# LT/CX0726B firmware and connection initialization — October 23, 2026

## Verified device versions

One-time reads from Windows with Bleak, 20:19–20:21 CEST. The Debian app was not stopped, changed, or restarted. Two scans (12 and 35 seconds) were followed by short individual connections. No reset, unit change, time setting, bootloader command, or firmware was sent.

| Room | BLE name | LT version (A4) | HW (2A27) | Software (2A28) |
| --- | --- | --- | --- | --- |
| Pantry | LT_4AF3 | V2.3 | 1.0.0.0 | 2.0.0.9 |
| Living Room | LT_831C | V2.3 | 1.0.0.0 | 2.0.0.9 |
| Kitchen | LT_7506 | V2.3 | 1.0.0.0 | 2.0.0.9 |
| Bedroom | LT_5A0B | V2.3 | 1.0.0.0 | 2.0.0.9 |
| Bathroom | LT_530B | V2.3 | 1.0.0.0 | 2.0.0.9 |

Manufacturer (2A29): \`Beijing OnMicro Electronics Co., Ltd.\`.
The standard Firmware Revision characteristic (2A26) was not exposed. We therefore distinguish the **LT version V2.3**, also used by the original app, from the standard Software Revision string **2.0.0.9**. The relationship between these versions and their build dates is unknown.

PnP ID is \`01020304050607\` on all devices and does not look like a reliable identifier of a specific board. The chip had not yet been checked physically.

Evidence: [firmware-metadata-20261023.json](../diagnostics/ble/firmware-metadata-20261023.json). Original scans, run details, and one-off scripts are locally in the ignored \`.logs/firmware-20261023/\`.

The version query comes from the original app: \`ProtocolManager.getVersionInfo()\` returns \`encapsulateData(164, new byte[2])\`. Frame sent to FFE9:

\`\`\`text
AA AA A4 00 02 00 00 FA 55
\`\`\`

The A4 response via FFE8 contains \`V2.3\` (hex \`56322e33\`). It is a metadata query, not an update. Four devices missing from the first short scan were not necessarily offline; the second scan and subsequent reads verified all four.

## Update availability

- [CX0726B on pvvx](https://pvvx.github.io/CX0726B/) analyzes the device with an **OM6621DB** chip; it is not an update page.
- At the time of inspection, the [CX0726B repository directory](https://github.com/pvvx/pvvx.github.io/tree/master/CX0726B) contained only \`index.html\` and \`img/\`.
- [ATC_MiThermometer](https://github.com/pvvx/ATC_MiThermometer) lists supported **Telink** chips. CX0726B is not listed as a supported model. Its presence on the same website does not imply compatibility with TelinkMiFlasher.
- The [app vendor's page](https://d.ihunuo.com/app/dqwu) links to mobile apps; no public firmware catalog or changelog was found there.
- No OTA update path was found in the app package or resources of the available decompiled **qaqa 1.2.3, versionCode 6**. This does not audit another or later version.

All five devices expose FE59 with 8EC90001/8EC90002 characteristics, whose names correspond to Nordic Secure DFU. The [Nordic UUID database](https://github.com/nordicsemi/bluetooth-numbers-database/blob/master/v1/service_uuids.json) assigns FE59 to this service. The UUID alone proves neither the chip, a working OTA path, accepted file format, nor compatibility with arbitrary firmware.

**Result:** no verified compatible newer firmware was found. We could not confirm V2.3 was latest or safely select an update without more evidence from the manufacturer or a project explicitly supporting this board. No firmware was downloaded or installed.

## Initialization differences: original app versus SensoGrid

Original app sources: \`diagnostics/apk/decompiled/sources/com/ihunuo/lt/thermometer/\`, especially \`manager/MyBleManager.java\`, \`utils/ProtocolManager.java\`, and \`activity/SettingActivity.java\`.

| Step | Original qaqa 1.2.3 app | SensoGrid |
| --- | --- | --- |
| Connect | BLE GATT connection | BLE GATT connection |
| MTU | Requests MTU 500 about 100 ms later and uses the negotiated value | Does not request a fixed MTU |
| Notifications | Enables FFE8 after successful MTU negotiation and another delay | Enables FFE8 |
| Initialization | After another delay sends A1 to set time, A2 query 100 ms later, A3 history 200 ms later | Sends A2 for current measurement |
| Battery | Simple original indicator in A2 response | Standard 2A19 about once per hour |
| Version | A4 when settings open | One-off A4 in this diagnostic |
| Connection lifetime | The analyzed path does not imply automatic disconnection after one reading; the app holds the connection | Disables notifications and closes the connection after a sample |

Neither A1/A3 nor the MTU request proves an authentication handshake. No separate “confirm app” or “light Bluetooth icon” command was found in this path. That does not exclude side effects of a firmware command.

Valid A2 responses in the app and A4 during this diagnostic confirm working BLE and app-layer exchange, not full parity with the vendor's initialization or long-term stability.

## LCD icon and further comparison

Neither the manual nor firmware confirmed the meaning of the circle icon or its relation to the Bluetooth symbol. Possible explanations include a short versus persistent connection, a different LCD/hardware revision, or a different initialization sequence. These are hypotheses, not established causes.

A useful comparison on one sensor:
1. Note the LCD state before connecting the original app.
2. Connect the original app and record the symbol immediately and after 30 seconds.
3. Record the symbol after an explicit disconnect.
4. If behavior differs, compare short/persistent connections separately from A1, MTU, and other commands. Do not change every variable at once.

The phone connection may compete with SensoGrid reads. Disconnect the sensor afterward so the phone does not affect overnight monitoring. Android Bluetooth HCI snoop is better suited to a BLE comparison than a VPN/HTTP PCAP.

## Google Play app

The [official qaqa listing](https://play.google.com/store/apps/details?id=com.ihunuo.lt.thermometer) had the same package ID and vendor as the analyzed APK. At the time of inspection, it listed October 9, 2026 as the last update. It was not verified whether the distributed file matched the previously analyzed APK 1.2.3.

The earlier static check of that APK is not a safety guarantee for it or any later version.

## Physical board identification — update from photograph 20261023_211039.jpg

The back of the user's board is marked **0726B_V6**. U2 beside the antenna is marked **OM6621DB**, confirming the previously inferred Bluetooth SoC for the photographed device. The other four devices were not opened.

Another circuit is under black potting compound. Based on its traces to the LCD and sensors, it probably handles measurements and/or the LCD. Its type and interface with OM6621DB remain unverified. Replacing BLE firmware therefore cannot be assumed to directly control every sensor or eliminate all idle power draw. Keeping the measurement/LCD part while changing only the BLE part depends on mapping their interface.

The PCB has GND, VCC, RST, 40/41, and J1–J5 jumper labels. Labels 40/41 **are not a verified SWD pinout**; no programmer was connected or wiring recommended.

The vendor lists SWD and OTA for OM6621D: https://www.onmicro.com.cn/enBLE/85.html . An official SDK User Guide post for the correct D family was found at https://bbs.onmicro.com.cn/OM6621D/95.html and a brief datasheet at https://bbs.onmicro.com.cn/OM6621D/94.html . Both attachment links redirected to sign-in, so neither the guides nor a usable SDK were obtained.

## Public sources outside the forum — research on October 23, 2026

Public English and Chinese web results, GitHub repositories for OM6621/HS6621, and distributor listings were searched. No complete verified SDK for OM6621D/OM6621DB was found and obtained. This does not prove that none exists publicly.

### Obtained datasheet for the correct family

A public mirror of the vendor document: [OM6621Dx datasheet V1.3](http://rafavi.com/images/chips/datasheet/OM6621Dx_datasheet_V1.3.pdf). The file was downloaded, opened in a PDF parser, and its cover visually checked. Revision V1.3 is dated August 4, 2021. The PDF has 182 physical pages: a cover and 181 numbered pages. It covers OM6621DB/QFN20, peripheral registers, memory map, and power control. It is an older document; specifications may differ from the vendor's newer product page.

A local working copy (ignored by Git): .logs/om6621-public-research/OM6621Dx-datasheet-V1.3.pdf, 8,781,283 bytes, SHA-256 8334e97c65c20ea594eb2800d90eaa66e526ce96c673e7a2dfa1446078270ae5. The original mirror worked over HTTP and was not a cryptographically authenticated vendor release. Attempts to download from yikouzu.com and bluetooth.com.cn mirrors failed.

The datasheet provides neither a ready BLE stack/SDK nor a verified OTA procedure for this thermometer's firmware.

### SDK and related chips

- [Shhmotion — HS6621 development materials](https://www.shhmotion.com/supportDetail.html?docId=2111121068351352) published a link to a documentation and SDK package. The exact HTML link was https://pan.baidu.com/s/1PE9iqcj96-0sWVzciEF1Lg?pwd=shhm . Direct access returned an HTML page titled “百度网盘-链接不存在” (“link does not exist”). Neither package contents nor supported variants were verified.
- [OM6621E SDK User Guide V1.2, a public copy of the vendor manual](https://docs.gtai-tech.com/static-file/eb200d4b-e47d-45c1-b1a5-562700c54cd7/fbc01b51-c130-4eec-a6fe-b414f7c2110c.pdf) was downloaded and verified: 50 pages, 3,230,171 bytes, SHA-256 eff56bd8656a7b9f3009dbf23079f77adc6a64b527e0ed08abb3e204e374b901. Page 50 describes D/E differences in SRAM and placement of the BLE stack in ROM/flash. The manual is not an SDK and does not establish that its code or binaries work on the D family.
- [SoCXin/OM6621](https://github.com/SoCXin/OM6621) and the apache21/OM6621 fork are small overview repositories for OM6621EM, not an SDK found for the D family.
- [kagaimiq/huntersun](https://github.com/kagaimiq/huntersun) researches HS6620D and links to other related chips; it is not a verified SDK for OM6621DB.

### Effect on an OTA-only approach

A detailed hardware document for the correct family was obtained. A verified SDK/BLE stack for D and documentation of this thermometer's bootloader (image format, possible signature, recovery after failure) are still missing. Building and safely installing custom firmware over the air cannot be promised on the basis of the datasheet and the DFU service alone. No firmware or DFU activation command was sent in this investigation; nothing on Debian was changed.
