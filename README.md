# SensoGrid

Stable version **1.0.2**. Docker image: \`ghcr.io/stecik/sensogrid:1.0.2\` (Linux amd64). [Release notes](docs/releases/1.0.2.md).

Local temperature and humidity monitoring. Vue 3 PWA + FastAPI, SQLite for settings, and InfluxDB 3 Core for history. Two runtime containers. Xiaomi LYWSD03MMC sensors with pvvx ATC firmware (verified with v5.9): temperature, humidity, and battery from unencrypted BTHome v2 advertisements, without BLE connections.

## Features

- Czech/English mobile dashboard with light, dark, and system appearance.
- SVG floor plan with a smooth temperature/humidity map and historical time selection. Colors interpolate between two configurable bounds through the green center of the comfort range; values beyond the bounds retain the endpoint color. Temperature bounds remain in °C even when the display uses °F. Legacy three-value settings load while preserving their endpoint values.
- Editor for room polygons, vertices, and sensor placement; grid, snap, zoom/pan, and undo/redo.
- Validated JSON import with preview and atomic save; schema-versioned export.
- Historical ECharts charts, room comparison, ranges, and aggregation.
- Continuous reception of BTHome advertisements, sensor discovery, measurement preview, and diagnostics.
- Temperature, humidity, and inactivity alert rules with duration, hysteresis, and history.
- Local sign-in, settings shared across devices, and optional Web Push.
- Explicit demo mode. Simulated data never replaces a failed live data store.

## Quick start: local demo

Python 3.13, [uv](https://docs.astral.sh/uv/), and Node.js 22+.

\`\`\`sh
uv sync --frozen --group dev
uv run uvicorn sensogrid.main:app --host 127.0.0.1 --port 8000
\`\`\`

In a second terminal:

\`\`\`sh
cd frontend
npm ci
npm run dev
\`\`\`

Open the Vite URL (usually http://localhost:5173). On first launch, create a local administrator with a password of at least eight characters containing uppercase and lowercase letters and a symbol. There is no default account or password. In demo mode, the API creates sample rooms and sensors at startup.

For a single address without Vite:

\`\`\`sh
cd frontend
npm ci
npm run build
cd ..
uv run uvicorn sensogrid.main:app --host 127.0.0.1 --port 8000
\`\`\`

Then open http://127.0.0.1:8000. Local data lives in ./data. Demo history is generated deterministically on demand and is not written to the measurement database. The API does not load .env itself; for a native run, set environment variables or use uvicorn --env-file .env.

## Docker Compose: two containers

\`\`\`sh
python scripts/bootstrap.py
docker compose build
docker compose up -d
\`\`\`

Bootstrap creates a private .env and an InfluxDB offline admin token under .secrets/. It does not overwrite existing credentials. Do not commit these files. Tokens are not printed at startup.

- App: http://127.0.0.1:8097.
- InfluxDB has no published port; the app accesses it on the Docker network.
- SENSOGRID_MODE in .env selects ble, demo, or off.
- The standard Compose setup includes Linux BLE support for real sensors. Set SENSOGRID_MODE=demo for a demo.
- The default bind address is localhost. Create an account first; for LAN access, set SENSOGRID_BIND or connect an existing HTTPS reverse proxy.
- The /health endpoint is unauthenticated. Data and configuration require a session.
- PWA/offline installation and Web Push require HTTPS or the localhost development exception.

### Debian 13 / N100: live BLE

The host needs a working Bluetooth LE adapter and a running BlueZ service:

\`\`\`sh
sudo apt-get install bluez
sudo systemctl enable --now bluetooth
bluetoothctl show
# dbus-daemon disconnects a UID unknown to the host; the container runs as 10001.
sudo groupadd --system --gid 10001 sensogrid
sudo useradd --system --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin sensogrid
sudo usermod -aG bluetooth sensogrid
sudo systemctl reload dbus
docker compose -f compose.yaml -f compose.ble.yaml up -d --build
\`\`\`

The BLE override mounts the host system D-Bus socket, without privileged mode or passing through all of /dev. The app runs as UID/GID 10001. The host D-Bus policy must allow this identity to access org.bluez. First verify a Bleak scan on the host and inspect app logs; do not address access problems by enabling global privileged mode. Some distributions require a targeted D-Bus policy for the container user's group. Mounting /run/dbus exposes the system bus, so use a trusted dedicated host.

Windows Docker Desktop does not replace host BlueZ. Native Bleak on Windows is supported; a Linux container on Windows does not automatically access the PC's Bluetooth adapter.

In Settings, start discovery, add a specific ATC sensor, and assign it to a room. Devices are identified by MAC address, not name; unrelated discovered devices are not registered automatically. New sensors inherit the history storage interval (default 60 seconds); a per-sensor override can be cleared with null via the API. Details: [Xiaomi / BTHome](docs/xiaomi-bthome.md).

### Historical crashes while reading LT sensors over GATT

The original analysis and temporary BlueZ patch set are [archived here](docs/legacy-lt-bluetooth.md). The new collector performs neither GATT discovery nor connections; the archived results do not establish the stability of the new advertisement receiver.

### Portainer

Build and tag the image from the repository, or push it to your own registry. Portainer usually does not build a Dockerfile when given only YAML; use an existing image (SENSOGRID_IMAGE). A Git stack requires .secrets/influxdb-admin.json on the host accessible to the stack manager. Add variables from your local .env to the stack environment. For BLE, use a merged compose.yaml + compose.ble.yaml configuration and bind /run/dbus.

\`\`\`sh
docker compose -f compose.yaml -f compose.ble.yaml config > /secure/path/sensogrid-stack.yaml
\`\`\`

The rendered configuration includes environment values, including the token. Store it privately and do not attach it to issues. Adjust the absolute secret path for the Portainer host. The two runtime services are app and influxdb.

### HTTPS reverse proxy

The proxy must preserve Host and set X-Forwarded-Proto. Set SENSOGRID_PROXY_IPS to the actual addresses of trusted proxies; otherwise Uvicorn correctly ignores the forwarded scheme and the Origin check rejects writes from HTTPS. Behind HTTPS, set SENSOGRID_SECURE_COOKIES=true. The API does not allow wildcard CORS.

## Native collection on a PC

Use a separate data_dir for a live deployment; do not automatically carry over demo rooms or sensors.

PowerShell:

\`\`\`powershell
$env:SENSOGRID_MODE = "ble"
$env:SENSOGRID_DATA_DIR = "./data-live"
$env:SENSOGRID_INFLUX_URL = "http://localhost:8181"
# Set SENSOGRID_INFLUX_TOKEN for your InfluxDB; do not put the token in shell history.
uv run uvicorn sensogrid.main:app --host 127.0.0.1 --port 8000
\`\`\`

For diagnostics, set SENSOGRID_DIAGNOSTICS=true to log decoded BTHome objects from supported advertisements. The diagnostic ZIP includes counts of received, invalid, and duplicate packets, scanner state, and a hash of the new decoder. Detailed logging is off by default. Passwords, sessions, and push keys are not logged.

## Time-series data and outages

SQLite contains users, sessions, settings, sensors, rooms, the floor plan, alerts, and push subscriptions. It does not contain historical measurements. Migrations run at startup; room and sensor IDs remain stable.

The Influx measurements table stores the UTC receipt time of a sensor measurement, sensor_id, room_id at measurement time, temperature, RH, source, optional RSSI, and a separate ingested_at. A BTHome climate frame carries no timestamp; the timestamp is when temperature and humidity were received in UTC, not the device's measurement time. Auxiliary voltage packets and repeated packet IDs do not advance it. Moving a sensor does not rewrite history or move old live values to the new room.

InfluxDB 3 Core limits query time ranges to roughly 72 hours. The app uses SQL windows of at most 48 hours, server-side aggregation, and weighted merging across window boundaries. Days, weeks, and months use UTC calendar boundaries; the UI displays local time. Raw ranges are limited by point count; wider ranges require aggregation. Missing values are not filled with zero.

If the database is unavailable, the collector stores pending writes in the persistent data_dir/outbox, retries them, and reports the problem in the UI. The queue holds up to 10,000 measurements and reports an error when full. Writes are idempotent by sensor/room/source/time. Include pending files in backups. No automatic retention is configured; long-range query performance in Core may degrade as data grows.

## Optional Web Push

Monitoring requires no cloud service. Web Push delivery does use the browser vendor's push server (for example Mozilla, Google, or Apple); this is an explicitly optional network dependency.

\`\`\`sh
uv run scripts/vapid_keys.py
\`\`\`

This command creates an identity under .secrets/ and adds keys to .env. Set a valid SENSOGRID_VAPID_SUBJECT (a mailto contact or HTTPS URL) and restart the app. Preserve keys across upgrades or existing subscriptions will stop working. In Settings, enable notifications and send a test separately in each browser. The backend delivers even while the PWA is closed and removes invalid subscriptions. Without keys, Push is unavailable while local alerts continue to work.

## Backup and upgrade

Preserve the app_data (SQLite and outbox) and influx_data (WAL/Parquet/catalog) volumes, .env, and .secrets. For a consistent file backup, stop both the app and InfluxDB, back up both volumes, then start them again. Copying an open SQLite file alone may produce an inconsistent backup. Before upgrading InfluxDB, back up the catalog and check the version's documentation; rollback may require restoration. The InfluxDB Docker image is pinned to 3.12.0-core.

## Development checks

\`\`\`sh
uv run pytest
uv run ruff check .
uv run ruff format --check .
uv run ty check --error-on-warning
cd frontend
npm run lint
npm run test -- --run
npm run build
\`\`\`

Ruff checks missing parameter and return annotations throughout the Python code, including tests and diagnostic scripts (\`ANN\`). \`ANN401\` is disabled: explicit \`Any\` is allowed at dynamic JSON and external interfaces. The static [ty](https://docs.astral.sh/ty/) checker checks type compatibility in the backend, tests, and scripts; CI also fails on warnings. Tool versions are locked in \`uv.lock\`. The frontend runs its existing \`vue-tsc\` check during build.

Tests explicitly include both the repository root and \`backend\`, so \`uv run pytest\` and direct \`pytest\` invocation load helper modules under \`scripts\` in the same way.

For the opt-in live InfluxDB test, set SENSOGRID_TEST_INFLUX_URL and SENSOGRID_TEST_INFLUX_TOKEN; pytest creates a separate sensogrid_integration database. Standard unit tests need neither network access nor real sensors.

The API schema is available after sign-in at /api/openapi.json. Design and interfaces: [contract](docs/contract.md); original requirements: [requirements](docs/requirements.md); BLE evidence: [protocol](docs/ble-protocol.cs.md) and [hardware test](docs/ble-hardware-test.cs.md).

## Technical references

- [InfluxDB 3 Core SQL/time range](https://docs.influxdata.com/influxdb3/core/get-started/query/)
- [Offline admin token and configuration](https://docs.influxdata.com/influxdb3/core/reference/config-options/)
- [Bleak Windows backend](https://bleak.readthedocs.io/en/latest/backends/windows.html)

### Windows with physical sensors

Bluetooth collection runs natively on Windows, with InfluxDB in Docker. After installing dependencies, building the frontend, and running bootstrap, start in PowerShell:

~~~powershell
./scripts/start-local.ps1
~~~

The app runs in BLE mode at http://127.0.0.1:8000. In Settings, discover ATC/BTHome sensors, add a selected device, and assign a room on the floor plan. One scanner runs continuously and is shared by discovery, preview, and collection. “Wait for a new advertisement” waits for the next climate packet; it sends no command to the thermometer.

The dashboard displays newly received values continuously. The interval in Settings controls only history storage (default 60 seconds for new installations); existing intervals are not overwritten. There are no BLE connections, connection concurrency, or connection retries. Staleness depends on the age of climate data. Windows and BlueZ use active advertisement scanning; a scan request is not a GATT connection. Thermometer settings: **BTHome v2**, **Encrypted beacon = 0**, **AdFlags = 1**. Stock Xiaomi MiBeacon and encrypted BTHome are not accepted in this version.

## Bluetooth rescue restart — October 23, 2026

The BLE collector uses a single scanner without connections. History draws lines across gaps between real samples; no replacement samples are saved and statistics remain unchanged.

An optional [host-side systemd timer](diagnostics/ble-rescue/README.md) restarts only bluetooth.service if all enabled BTHome sensors stop providing data for at least 10 minutes (or three times the longest measurement interval). The same grace period applies after app startup. Another attempt is delayed by at least 30 minutes; one unavailable sensor does not trigger a restart. Installation requires sudo; the app remains unprivileged. The restart briefly interrupts other Bluetooth connections on the host. This is an optional temporary host recovery measure. After updating the script, rerun its installer; an older installed copy still counts LT sensors. The web app does not restart Bluetooth.

Settings shows the last real values and their timestamps even for unavailable sensors. The API does not clear them during an outage, so they cannot be replaced by an older browser preview. Availability is controlled by the available flag; current averages and rooms still use only available sensors.

## Diagnostics and battery

In Settings, users can download a ZIP containing recent application logs and sensor state. An optional read-only helper provides BlueZ system logs; the app remains unprivileged. See [diagnostic deployment and contents](docs/diagnostics-and-battery.md).

Battery percentage comes directly from BTHome object \`0x01\`, including a valid 0%. It has its own receipt timestamp and is not calculated from voltage or RSSI. It is a firmware estimate, not a measured remaining capacity. Battery alerts have not been added yet.

For further investigation of crashes, missing core dumps, and adapter selection, see the [status and verification procedure](docs/ble-stability-investigation-2026-10-23.md).
