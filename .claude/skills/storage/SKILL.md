---
name: storage
description: Use when changing SQLite persistence, InfluxDB history, the measurement outbox, backups, restore or data recovery in SensoGrid.
---

# Preserve history and recovery options

## Data model

- Keep startup migrations in `backend/sensogrid/db.py` repeatable. Test a new SQLite database and an older fixture. Preserve settings, IDs, cached readings and alert state. Historical samples belong in InfluxDB.
- In `timeseries.py` preserve sensor, room at receipt, source and UTC timestamp on retries. Keep `ingested_at` separate. Use half-open windows up to 48 hours, point limits and count-weighted merges across UTC buckets. Test unequal counts, unassigned sensors and moves between rooms.
- In `runtime.py` preserve durable temporary-file writes, atomic rename, ordered replay and removal only after successful writes. Test interruption and retry under `tmp_path`. Cover `test_runtime.py`, `test_timeseries.py` and `test_bthome_collection.py`.

## Outages and backups

1. Establish the actual data directory, volumes, version, available space, storage status and oldest/newest pending UTC timestamps. The outbox holds 10,000 JSON files. A full queue can also block latest readings because enqueue precedes publishing. Preserve pending files. The InfluxDB retry warning can also indicate a failure to read or decode the oldest JSON file, or to remove a file after a successful write. Check the logged exception type and storage permissions before restarting services.
2. Before an authorized disruptive repair or upgrade, arrange downtime. Stop app then InfluxDB for a consistent file backup. Preserve `app_data` (SQLite and outbox), `influx_data` (catalog, WAL and Parquet), `.env` and `.secrets/` securely or their native equivalents. Record versions and verify restoration on isolated copies with original services and credentials kept separate.
3. Restore storage availability before letting a single writer resume. Check Influx health, app status and replay progress. Compare raw per-sensor history before, across and after the outage with the pending range. Verify fresh writes after draining. Never purge the queue to clear an error, invent missing points or treat an empty queue as proof of continuity. Report unresolved gaps.
