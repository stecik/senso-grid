---
name: bthome
description: Use when editing SensoGrid BLE decoding, discovery, preview, scanner lifecycle, battery reporting or live collection.
---

# Follow the BTHome path

- Start in `backend/sensogrid/ble/bthome.py` and `runtime.py`. Compare with [Xiaomi setup](../../../docs/xiaomi-bthome.md). Preserve one active Bleak scanner shared by discovery, preview and collection. Use service data UUID FCD2 and a canonical address. Do not filter by the advertised UUID list, auto-register candidates or introduce LT/GATT connections.
- Decode unencrypted v2 from service bytes without the UUID. Check widths, little-endian signs, scaling and percentages. Reject truncated or ambiguous fields. Stop at an unknown object because its length is unknown.
- Track duplicate climate signatures by field, packet ID and value. Pair fresh temperature and humidity within 30 seconds. Timestamp the pair with the earlier UTC receipt. Auxiliary frames cannot renew climate freshness. Battery object `0x01` has an independent timestamp and can read 0%.
- Trace `latest` through `_publish_reading`. Storage intervals throttle history only. After room, address or enabled-state changes wait for a new frame. Preview waits for new climate data. Preserve bounded discovery, watchdog retry and cancellation.
- Run `uv run pytest backend/tests/test_bthome.py backend/tests/test_bthome_collection.py backend/tests/test_battery.py` with synthetic packets and fake scanner failures. Document hardware coverage separately.
