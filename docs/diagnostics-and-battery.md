# Diagnostics and battery — October 23, 2026

## Deployment

At the time of this change, code was modified only in a local Windows checkout.
The user was responsible for commit, push, pull, and deployment. This change
was not deployed remotely during that work.

On Debian after pulling:

\`\`\`sh
docker compose -f compose.yaml -f compose.ble.yaml up -d --build --no-deps app
sudo sh diagnostics/host-logs/install.sh
\`\`\`

The second step installs the read-only host helper once; repeat it after changing
the helper code. Neither the timer nor installer restarts anything. Docker creates
the directory for the host snapshot automatically if it is empty, so a missing
helper does not block app startup. The container receives only a read-only mount
of \`/var/lib/sensogrid-diagnostics\` at \`/app/host-diagnostics\`, not the Docker
socket or permission to manage system services.

## Downloading diagnostics

Settings has a **Download diagnostics** button. An authenticated administrator
downloads a ZIP from \`GET /api/diagnostics\`. The response is not cached; three
exports per minute are allowed. A download does not scan, establish a new BLE
connection, or restart anything.

The archive contains:

- \`snapshot.json\`: Python and library versions, hash of the actual source code,
  mode, protocol, connection count (0), scanner statistics, intervals, collection
  and storage status, outbox file count, sensors and their last values, battery,
  timestamps, and availability.
- \`application/app.jsonl*\`: rotated application logs, Bleak/D-Bus errors,
  startup/shutdown and scanner errors with full exceptions. They persist across
  restarts in the data volume; about 4 × 512 KiB.
- \`host.json\`, if the helper is installed: the last two hours of Bluetooth logs
  and selected kernel messages, BlueZ status and restart count, USB topology,
  adapter, active connections, package versions, rescue restart status, and
  information about the most recent available core dump. Line count, size, and
  duration of individual commands are bounded. Missing commands and timeouts are
  reported separately.
- \`manifest.json\`: availability and age of the host snapshot and whether logs
  were truncated. A snapshot older than three minutes is marked stale. An
  available file does not imply that every command or a core dump exists on that
  system.

The archive excludes the SQLite database, account, password hash, sessions,
\`.env\`, private VAPID keys, push subscriptions, floor plan, and full history.
Known secrets, Authorization/Cookie headers, and password/token values are
removed; credentials, query strings, and fragments are stripped from URLs.
The archive still includes sensor names, MAC addresses, and values. Review it
before sharing it publicly.

Logging starts only after this version is deployed; earlier unrecorded errors
cannot be reconstructed. The export contains neither core-dump memory nor a
continuous \`btmon\` radio trace. Deeper crash analysis may still require an
explicit core/backtrace with matching debug symbols.

To inspect or disable the read-only helper:

\`\`\`sh
systemctl status sensogrid-diagnostics.timer
sudo journalctl -u sensogrid-diagnostics.service
sudo systemctl disable --now sensogrid-diagnostics.timer
\`\`\`

## Battery — BTHome since November 6, 2026

Xiaomi sensors with ATC firmware send percentage in BTHome object \`0x01\` and
voltage in \`0x0C\`. The app uses the percentage directly (including 0%), a
separate battery timestamp, and no GATT connection. An auxiliary voltage-only
packet does not refresh the temperature/humidity age. The percentage is a
firmware estimate and cannot, by itself, establish daily consumption.

### Archive: original LT battery handling

An earlier GATT dump from a real sensor contains service \`180F\` and readable
characteristic \`2A19\` (diagnostics/ble/connection-attempt-2.jsonl, line 11).
This is the standard Battery Level: one byte from 0 to 100%, per the
[Bluetooth SIG Battery Service](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/BAS_v1.1/out/en/index-en.html).

The old driver reads it during the same connection as temperature/humidity, at
most once per hour. On failure it retries no sooner than five minutes later.
The read has a separate two-second timeout; a battery error or invalid value
does not discard a valid climate measurement. The total connection budget
increases by at most those two seconds.

The API exposes \`battery_percent\` and \`battery_timestamp\`; the last successful
reading survives a restart via stored last measurements. Settings shows the
percentage and its receipt time in a tooltip. Until a standard reading is
available it shows “—”. This is a sensor estimate, not a laboratory capacity
measurement.

\`battery_raw\` from the proprietary A2 response is not a percentage and is not
converted into one. The original Android app maps this byte only to High/Low
(\`SettingActivity.refreshTemperatureUnit\`, \`Resource.analyseHygrometer\`).
Battery alerts and push notifications were not added.
