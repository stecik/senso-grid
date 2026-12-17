---
name: diagnostics
description: Use when investigating SensoGrid scanner outages, stale readings, missing history or diagnostic ZIP and host collector changes.
---

# Locate the first missing signal

1. Establish the affected UTC window, mode, version, host and whether one or all sensors failed. Use existing evidence first. An authorized Settings download uses authenticated `GET /api/diagnostics`. Keep ZIPs private. They contain addresses, names, readings and logs.
2. Inspect `manifest.json` for truncation, absent or stale host sections. Compare `snapshot.json` source hashes, scanner state, packet/invalid/duplicate/climate counters, task state and per-sensor timestamps across snapshots. Account for process restarts. Look for corresponding entries in `application/` and optional `host.json`.
3. If all counters stall, inspect adapter, permissions, scanner retries and host events. If packets continue, examine [BTHome](../bthome/SKILL.md) validity, assignments and climate age. If current data advances but history stops, compare the sample interval and `/api/system/status` storage state with `outbox_pending` from `snapshot.json`. See [storage](../storage/SKILL.md).
4. Report observations, gaps and hypotheses separately. Do not infer a BlueZ crash from stale samples. Host rescue, service restarts and firmware updates require their own scope.
5. For code changes check `diagnostics.py`, `scripts/collect_host_diagnostics.py` and [deployment notes](../../../docs/diagnostics-and-battery.md). Test redaction, bounded reads, stale snapshots and auth in `test_diagnostics.py`, `test_host_diagnostics.py` and `test_api.py`.
