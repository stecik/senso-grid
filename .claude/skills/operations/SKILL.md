---
name: operations
description: Use for SensoGrid Docker Compose, local demo setup, native Windows collection, Linux BlueZ or deployment verification.
---

# Choose the right runtime

## Local browser checks

From the repository root, use a fresh process with `SENSOGRID_MODE=demo`, a new temporary `SENSOGRID_DATA_DIR` and no live secrets. Build the client per [run-tests](../run-tests/SKILL.md), then run `uv run uvicorn sensogrid.main:app --host 127.0.0.1 --port 8000`. Use a disposable account on localhost. Native settings do not automatically read `.env`. Stop only the process started for this check.

## Deployment and live diagnostics

- Identify the host, project, mode, image and actual volumes. Check [README](../../../README.md) and [backup guidance](../storage/SKILL.md). Bootstrap creates credentials on fresh installations. Keep existing credentials private. Validate with `docker compose -f compose.yaml -f compose.ble.yaml config --quiet` on configured Linux BLE stacks. Rendering the full config exposes secrets.
- Linux uses `app` and `influxdb` with the BLE override for read-only D-Bus and diagnostics mounts. Verify BlueZ access for UID 10001. Preserve dropped capabilities, private Influx networking, localhost binding and narrowly trusted proxy IPs.
- On Windows, `scripts/start-local.ps1` loads `.env`, starts InfluxDB using `compose.windows.yaml`, points at `./data` and runs the app natively in BLE mode by default. Keep isolated demos separate.
- Only apply authorized changes. For an update record the prior image and rollback path first. Check service health, `/health` mode, sign-in, `/api/system/status`, fresh sensor timestamps and persisted history. HTTP liveness alone says nothing about sample delivery. Preserve volumes and investigate any backlog before declaring success.
