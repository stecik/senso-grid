# SensoGrid: live BLE test

Date: October 22, 2026. Windows PC, Python 3.13, Bleak 3.0.2. The package was installed with uv into diagnostics/.venv.

- Sensor: LT_7506, 02:00:00:5E:00:03.
- RSSI on the second scan: −61 dBm. The scan captured two groups of advertisements about 6 seconds apart; the actual interval is unknown.
- GATT connection succeeded, MTU 128.
- Confirmed FFE5 service, FFE8 notify, and FFE9 write-without-response.
- Two A2 queries (AA AA A2 00 01 01 F8 55), three valid responses.
- Measurements: 23.2 °C; RH 53.0%, 53.0%, 52.0%. Last sample: 2026-10-22 17:48:25 Europe/Prague.
- Raw battery value 1; the scale is unverified and this is not a confirmed percentage.
- No pairing was required. No time-setting, unit-change, history, or reset commands were sent.
- Notifications were disabled and the connection was closed cleanly afterward.

## Raw response

AAAAA2000600E802080100EF55

Temperature 00E8 = 232 / 10; RH 0208 = 520 / 10. Payload 6 B, checksum EF, terminator 55.

## Verification

Length, header, terminator, and checksum were rechecked for all three frames. The log contains connected, 2× query_sent, 3× measurement, notify_disabled, and disconnected; no error or invalid_frame.

Still unverified: agreement with the LCD, negative temperatures on a real device, accuracy, history, multiple sensors, long-term stability, unsolicited notification interval, battery drain, and advertisement contents.

Log: connection-attempt-2.jsonl. The first scan is scan.jsonl. A later short 8-second scan missed the sensor; a second 20-second scan found it.
