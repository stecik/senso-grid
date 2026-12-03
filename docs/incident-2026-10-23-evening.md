# BLE outage — evening of October 23, 2026

## Findings

Diagnostics confirm **repeated bluetoothd crashes** and **continued unavailability of two specific sensors**. Neither the exact crash mechanism nor why Living Room/Kitchen disappeared from scans was established. The record does not prove a firmware memory leak.

[Machine-readable evidence](../diagnostics/ble/incident-20261023-evening.json).

## Timing and archive completeness

The file is named \`sensogrid-diagnostics-2026-10-23T17-52-35-533Z.zip\`, but its internal manifest and snapshot were created at **18:44:52 UTC / 20:44:52 CEST**. The host snapshot is from 20:44:32 CEST, about 19 seconds old. The timeline uses internal records rather than the filename.

The app log has 264 entries from 19:49:12 to 20:44:51 CEST and was not truncated. The Bluetooth journal was capped at its last 48,000 bytes, leaving its beginning incomplete. The kernel journal was not truncated. coredumpctl was missing, the controller section could not open mgmt_socket, and the USB section failed during libusb initialization. These collection failures alone do not prove a faulty adapter.

## State at export

| Sensor | Last successful measurement CEST | Status |
| --- | --- | --- |
| Pantry | 20:44:20 | ready, available |
| Living Room | 20:23:23 | unavailable |
| Kitchen | 20:23:48 | unavailable |
| Bedroom | 20:43:28 | ready, available |
| Bathroom | 20:44:37 | ready, available |

Pantry had therefore recovered since the earlier screenshot. A phone may have blocked its reads temporarily; the archive does not record the exact phone connection interval.

Runtime: concurrency 2, **5 attempts**, 60-second interval, 1000-second staleness. The collector was degraded but still running. The Influx task was running, storage ready, outbox 0. There is no evidence here of a saturated writer or a stopped collector.

## Confirmed BlueZ crashes

The host used \`bluez 5.82-1.1+sensogrid1\`. Both systemd and the kernel confirm SIGSEGV:

- 19:31:41 CEST (before the current app log began).
- **20:04:13, 20:08:32, 20:13:46, 20:15:53, 20:33:57, and 20:39:14 CEST**.

This amounts to **six crashes during this app session** and seven captured in the host log. NRestarts=16 was a cumulative counter, not 16 crashes in this window.

bluetoothd last started automatically at 20:39:15 CEST. For every listed event, systemd recorded \`Main process exited, code=killed, status=11/SEGV\`. These were not ordinary intentional restarts by the rescue timer. The captured rescue journal had no script message reporting a restart; some devices also had fresh measurements, so the complete-outage condition was not met.

Read-only SSH checks identified the running binary:
- Build ID \`2ac9eba7f42650f9b5e888a2b314cde9e6878dce\`.
- SHA-256 \`855b151b4bfd0b3be14a6e946daa60c9e04574be651ddab1fc63f7c26a70a5d4\`.

The matching debug package was read into anonymous memory (memfd), without installing or unpacking it on the server filesystem. \`addr2line\` mapped offsets **0xf7c1f / 0xf7c22 to gatt_db_attribute_read.part.0**. A full stack and source line were unavailable. Two other captured crashes were in libc.

This narrows the location of some crashes; it does not prove a specific use-after-free or a single cause for all crashes. The two earlier backported fixes were therefore not a complete stability fix.

## How reads failed

Living Room after its last successful reading:
- 20:24:55 timeout and retry.
- 20:25:17 another timeout.
- 20:25:31 after five attempts: \`device 'dev_F1_51_5B_34_83_1C' not found\`.

Kitchen:
- 20:26:04 timeout.
- 20:26:36 another timeout.
- 20:26:50 after five attempts: \`device 'dev_C4_ED_04_7D_75_06' not found\`.

The kernel also recorded \`hci0: Opcode 0x200e failed: -16\` at 20:24:57 and 20:26:06. These lines alone do not identify a faulty component or why a sensor became stuck.

All **38 terminal Python tracebacks** end in Bleak \`manager._check_device\`: the device object did not exist in BlueZ. This is a connection-establishment error, before the LT query or response. It is consistent with reusing a previously discovered device that could not be rediscovered; it does not establish a decoder failure or invalid temperature data.

## Independent Windows check

Two scans without connections were performed:
- 20 seconds, ending **20:49:05 CEST**.
- 45 seconds, ending **20:51:14 CEST**.

Both found Pantry, Bedroom, and Bathroom. **Neither found Living Room or Kitchen.** Finding other devices confirms scanning worked, but the absence of advertisements alone does not distinguish stuck firmware, a connection to another client, or an RF obstacle.

The user also observed a steady circle on Living Room and Kitchen, while the other devices blinked and sent data. A steady circle is not a universal fault indicator: the user had also seen it during a working persistent connection to qaqa. Combined with invisibility and missing data, it supports a hypothesis of a stuck connection or radio state.

Context: short one-off Windows connections to read firmware versions occurred at 20:19–20:21 CEST; see the [firmware report](firmware-and-connection-investigation-2026-10-23.md). Living Room and Kitchen still measured successfully on Debian at 20:23. This sequence alone cannot exclude client switching as a contributor to the stuck state. BlueZ crashes had begun before those reads.

## Live check before reset

A later read-only SSH check confirmed Living Room and Kitchen still had their last readings from 20:23 CEST, while others measured at 20:52–20:55 CEST. BlueZ still had NRestarts=16 and had been running since 20:39:15. \`bluetoothctl info\` returned \`not available\` for both missing devices. This was not merely an old export or a momentary outage of the entire service.

## Next steps

1. Reset only Living Room, leaving Kitchen as a control. A subsequent scan and newly stored measurement should show whether the sensor returns without a server action. The result is recorded below.
2. Capture a real bluetoothd core dump and full backtrace with matching symbols. At the time core_pattern was only \`core\`, core_uses_pid=1, and coredumpctl was missing. Another retry-count change cannot replace crash diagnosis.
3. The journal repeatedly showed input-hog profile errors for every sensor. An [upstream fix canceling pending HoG requests on detach](https://github.com/bluez/bluez/commit/ff4fae3f2d172de788b18fecba8cf75f8e3e9ce8) is a candidate to examine with a backtrace, not a proven fix for this case.

No server file, package, service, or firmware was changed during this analysis. App code was not changed either; only this report and summary evidence in the Windows checkout were added.

## Living Room reset result

The user confirmed removing only the Living Room battery for 10 seconds. Kitchen was unchanged. A subsequent 20-second Windows scan (ending 20:57:09 CEST) found Living Room at RSSI -69 dBm but again missed Kitchen.

SensoGrid stored a new Living Room reading at **20:57:46 CEST — 26.8 °C, 58%**. That exact sample was verified by an Influx query, not merely a scan or an old UI cache. At 20:59:38 CEST, Living Room was available, while Kitchen still had its last 20:23:48 reading and was unavailable. Bathroom also reported unavailable at this check, with its last sample at 20:55:16; the entire system cannot be called stable.

**Important concurrent event:** bluetoothd crashed again at 20:56:27 CEST (kernel SIGSEGV, offset 0xf7c1f, gatt_db_attribute_read.part.0). Systemd restarted it at 20:56:28 and NRestarts increased from 16 to 17. Diagnostics did not trigger a restart. The test was therefore not strictly isolated from a BlueZ restart. The contrast between reset Living Room and unchanged Kitchen supports a benefit from the sensor reset but does not prove a specific stuck mechanism or memory leak.
