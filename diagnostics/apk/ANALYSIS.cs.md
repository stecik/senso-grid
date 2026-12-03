# SensoGrid: static analysis of LT_Thermometer 1.2.3

Date: October 22, 2026. The APK was neither installed nor run. This section records the state before the live test. The later connection and measurement read are confirmed in diagnostics/ble/RESULT.cs.md.

## Result

The app's communication path can be reproduced: BLE GATT, FFE5 service, FFE8 notifications, and FFE9 commands. Frames, checksum, current measurements, and history were identified. The connection path contains no application login, key exchange, or encryption. No explicit createBond was found in the app classes.

This is evidence from the downloaded APK's code. A live BLE scan and sensor response must confirm compatibility with the actual CX0726B devices. Unverified: device-side GATT permissions, any pairing required by firmware, notification interval, need to initialize time, measurements in advertisements, battery behavior, and multiple concurrent connections.

## File and provenance

- Landing page: https://d.ihunuo.com/app/dqwu (website name: qaqa).
- Android link: https://newdownload.ihunuo.com/61c5338c57538b0aa31af962/LT_Thermometer-V1.2.3.apk
- HTTPS download failed with ERR_TLS_CERT_ALTNAME_INVALID; the certificate did not cover newdownload.ihunuo.com.
- Downloaded through the same HTTP path instead. The transport therefore did not authenticate the origin.
- Size: 3,285,388 bytes.
- SHA-256: 7ffd370999326caa60cc9847fc57ebed91555f6d9e5a5395b8bcef5077e585b9
- Package: com.ihunuo.lt.thermometer; versionName 1.2.3; versionCode 6.
- minSdk 21, targetSdk 34.
- One classes.dex; no assets or native lib/ libraries.
- JADX 1.5.6 completed with six reported errors. Error markers occurred in AndroidX library classes, none in the com.ihunuo app package. Decompilation remains an interpretation of bytecode.

## Limited security assessment

The manifest declares BLUETOOTH, BLUETOOTH_ADMIN, BLUETOOTH_CONNECT, BLUETOOTH_SCAN, ACCESS_COARSE_LOCATION, ACCESS_FINE_LOCATION, and GET_TASKS. It does not declare INTERNET. Location permission also relates to older Android BLE scanning rules and alone does not prove location tracking. GET_TASKS is unnecessary/legacy for this feature.

No network endpoints, dynamic DEX loading, process launches, or native libraries were found in the examined application path. Bundled libraries correspond to Android UI, Material, FastBle, and MPAndroidChart. The manifest has no services, receivers, or providers. Some activities are exported=true; allowBackup=true. This is neither a complete security audit nor a guarantee that the app is harmless.

Android apksig 8.7.3: VERIFIED=true, V1=true, V2=true, V3=false. Self-signed certificate CN=Hunuo, OU=Hunuo, O=Hunuo. Certificate SHA-256 fingerprint:
720bfde9785307b0bbc25929dcea61d19937b84d44bdad8050f6f7f826c9fb44

JDK keytool reports a 1024-bit RSA key and SHA1withRSA certificate signature. A valid file signature does not establish the manufacturer's identity; there is no independently trusted reference fingerprint. A typical self-signed Android certificate alone is not evidence of malware.

Jarsigner also reported ZIP/JAR reading differences and many warnings, so the Android APK verifier was used and confirmed v1/v2 without errors. Its full output is signature-verification.txt, including warnings for META-INF entries in v1. These results do not replace an audit of malicious behavior.

## BLE identification

The app filters devices whose names contain LT_ (not necessarily as a prefix).

| Purpose | UUID |
|---|---|
| Service | 0000ffe5-0000-1000-8000-00805f9b34fb |
| Notify | 0000ffe8-0000-1000-8000-00805f9b34fb |
| Write | 0000ffe9-0000-1000-8000-00805f9b34fb |

After connecting, the app requests MTU 500. It enables notifications 100 ms after negotiation. After another 100 ms it:
1. Sets the current local date/time (A1).
2. Sends A2 with payload 01 after 100 ms.
3. Sends A3 with the current date/time after 200 ms.

MTU 500 is app behavior, not a verified firmware requirement. The small requests fit below the normal ATT frame limit; fragmentation support needs live verification. The app assembles received blocks in a buffer.

## Frame

AA AA CMD LEN_H LEN_L PAYLOAD CHECKSUM 55

- LEN: unsigned 16-bit big-endian payload length.
- CHECKSUM: sum of all preceding bytes modulo 256.
- Total length: LEN + 7.
- A receiver should reassemble fragments, split multiple frames, and validate length, checksum, and terminator.
- The original parser validates the header and checksum; no check of the trailing 55 was found.

| CMD | Meaning and payload |
|---|---|
| A1 | Set time: year−2000, month 1–12, day, hour, minute, second |
| A2 | 01 = query; response contains current measurement and unit. 02 UNIT = change unit (0 C, 1 F) |
| A3 | History; payload uses the same date/time format as A1 |
| A4 | Version; payload 00 00; the app interprets the response as text |
| A5 | Factory reset — DO NOT USE for diagnostics |

Current-state query:
AA AA A2 00 01 01 F8 55

Version query:
AA AA A4 00 02 00 00 FA 55

The method name getTemperatureUnit is misleading: the A2 response parser also reads temperature, humidity, and battery state.

## A2 response

Zero-based offsets from the start of the entire frame:

| Offset | Meaning |
|---|---|
| 0–1 | AA AA |
| 2 | A2 |
| 3–4 | Payload length |
| 5–6 | Signed int16 big-endian / 10: temperature |
| 7–8 | Unsigned int16 big-endian / 10: relative humidity |
| 9 | Raw battery state; range and unit unverified, do not automatically label as % |
| 10 | Display unit: 0 C, otherwise the app uses F |
| LEN+5 | Checksum |
| LEN+6 | 55 |

The UI formatter converts Celsius to Fahrenheit with C*1.8+32, supporting an interpretation that the wire format remains Celsius when the display uses Fahrenheit. Confirm on a device.

Constructed example, not a captured packet:
AA AA A2 00 06 FF CC 01 C8 03 00 93 55
Decodes to −5.2 °C, 45.6% RH, raw battery 3, and unit C.

## A3 history

The app divides the response payload into 4-byte records:
- Signed int16 big-endian / 10: temperature.
- Unsigned int16 big-endian / 10: humidity.

The app reconstructs hourly timestamps relative to the query date: for N records it first subtracts N hours and then adds an hour before appending each record. The last record receives the query time. This parser has no separate per-record timestamps. Verify actual accuracy, retention, order, and meaning of the final time; do not treat the app's estimate as an exact UTC measurement time.

## First test without the vendor app

Use nRF Connect for Mobile by Nordic Semiconductor, with one nearby sensor.

1. Scan: find LT_ and record name, address, raw advertisements, display value, and time.
2. Connect: confirm FFE5, FFE8, FFE9 and their properties.
3. Enable notifications on FFE8.
4. Write HEX AA AA A2 00 01 01 F8 55 to FFE9; choose the write type based on actual characteristic properties.
5. Save notifications. Warm the sensor gently and compare several readings with the display.
6. Disconnect.

According to the code, A2 requests state; it does not change units, time, or history. If there is no response, save the GATT dump and log; do not try random commands. Assess the need for A1, MTU, or other initialization from the result. Do not factory-reset or update firmware.

This test was not run at the time. PCAPdroid is not needed for this BLE path.

## Source evidence

Paths relative to decompiled/sources/com/ihunuo/lt/thermometer/:
- manager/MyBleManager.java:37–41 — UUIDs.
- manager/MyBleManager.java:115–120 — LT_ filter.
- manager/MyBleManager.java:294–295 — MTU.
- manager/MyBleManager.java:330–337 — initialization sequence.
- manager/MyBleManager.java:348–361 — notifications and writes.
- utils/ProtocolManager.java:28–81 — commands, date, frame, checksum.
- analysis/Resource.java:82–125 — buffer and validation.
- analysis/Resource.java:152–195 — current and historical measurements.
- utils/TemperatureFormatter.java:11 — conversion from C to F.
- decompiled/resources/AndroidManifest.xml — permissions and components.

Verified locally: repeat SHA-256, APK v1/v2 signature, absence of INTERNET in the manifest, A2/A4 query calculations, signed negative temperature and unsigned RH in a synthetic frame. This was not a device integration test.
