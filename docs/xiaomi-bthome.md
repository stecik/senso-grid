# Xiaomi LYWSD03MMC / pvvx ATC / BTHome v2

Since November 6, 2026, the app has collected BLE measurements only from **unencrypted BTHome v2** advertisements.
The first device was verified with **pvvx ATC v5.9**, original hardware string B1.5.
[OTA record](xiaomi-ota-2026-11-06.md).

## Thermometer settings

- Advertising type: **BTHome v2**.
- Encrypted beacon: **0**.
- AdFlags: **1** (particularly needed by BlueZ).
- Verified default profile: advertisement every 2.5 seconds, measurement every 10 seconds.
- Disconnect the flasher/Xiaomi Home after configuration. The app needs no connection, token, or bindkey.

Stock Xiaomi MiBeacon, encrypted BTHome, and other advertisement formats are not supported yet.
Anyone within radio range can receive unencrypted values.

## Migrating an existing installation

1. Deploy your build. Debian needs the same D-Bus permissions and
   \`compose.ble.yaml\` as before; Windows uses native Bleak.
2. In Settings, discover BLE sensors (15 seconds). Actually received data is displayed.
3. Add your \`ATC_…\` sensor and assign it to a room in the floor-plan editor.
4. You can delete old LT records in the UI. The app neither overwrites nor reconnects
   them automatically; old history remains intact. The new device has a different MAC/ID.
5. Set the **history storage** interval, for example 60 seconds. Existing saved intervals
   are unchanged; the old increase to 300 seconds no longer occurs.

\`SENSOGRID_BLE_CONCURRENCY\` no longer has any effect and can be removed from \`.env\`.
The optional BlueZ rescue helper now counts only BTHome sensors. If it is installed,
rerun its original installer to update the host copy. Changes in the repository alone
do not modify an installed copy or the running server.

## Behavior and diagnostics

One scanner receives advertisements from all sensors concurrently. Active scanning
may send BLE scan requests, but does not connect, pair, or perform GATT operations.
Discovery and manual preview share it. “Wait for a new advertisement” waits up to
30 seconds for new temperature/humidity data; it does not force a measurement or
bypass the history interval.

Live values update on a new climate packet. History records the first new packet
after the configured interval. It stores UTC receipt time, actual values, and RSSI.
A duplicate packet is not a new measurement. Packet ID can wrap from 255 to 0.
Voltage/GPIO packets are merged by MAC but do not reset climate-data age.
Temperature and humidity arriving slightly apart are combined if no more than
30 seconds separate them.

Missing advertisements do not create replacement samples. Last values remain
visible with their original timestamps; availability expires according to the
configured staleness threshold. A new packet restores availability without a cooldown.
After a room change, the app waits for new climate data.
A scanner error causes a restart after 15 seconds, not a BlueZ restart.
If no BTHome packet arrives for 120 seconds, a watchdog closes and restarts the
scanner. This also covers a silent adapter stop after a successful start. It applies
even with no nearby devices; only scanning restarts, not devices or system services.

The diagnostic ZIP contains the decoder hash, scanner state, and counts of BTHome
packets, invalid/encrypted frames, duplicates, and climate frames. With
\`SENSOGRID_DIAGNOSTICS=true\`, decoded objects and MAC/RSSI are also logged.

The original LT driver, protocol, and radio scheduler remain only for historical
benchmarks; the production runtime does not import them. [Incident archive](legacy-lt-bluetooth.md).

## Verification on November 6, 2026

In an isolated Windows test, the new production driver and collector received
23.94 °C, 42.67% RH, 95% battery, 2.962 V, and RSSI −53 dBm from the first
flashed device. The sample was stored in a test outbox with source \`bthome_v2\`.
During the run, six packets were processed: one duplicate and no invalid frames.
The test did not write production data or InfluxDB. It demonstrates real reception
and local queuing, not deployment, writes to the live history database, or long-term
stability.

The first live attempt exposed an unsuitable WinRT \`service_uuids\` filter: FCD2
Service Data does not necessarily mean FCD2 appears in the advertised-services list.
The scanner therefore avoids the backend UUID filter and checks FCD2 in the
callback. A regression test covers this case.

Protocol: [BTHome v2](https://bthome.io/format/).
Scanner: [Bleak](https://bleak.readthedocs.io/en/latest/api/scanner.html).
