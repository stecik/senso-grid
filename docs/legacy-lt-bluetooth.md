# Archive: original LT thermometers

The original sensors were returned. Since November 6, 2026, the runtime has used only BTHome v2.
The LT driver, framing, and radio scheduler remain in \`backend/sensogrid/ble/\` only for
historical benchmarks and their tests. The app does not import them.

### Temporary BlueZ fix on HomeServer (October 23, 2026)

**Later BLE benchmark finding: at 11:25:26 CEST on October 23, BlueZ restarted automatically even with this package while the production app was stopped. The backport therefore cannot be considered a verified complete fix. System logs confirm SIGSEGV; matching debug symbols point to gatt_db_attribute_write. The exact mechanism remains unknown.**

On HomeServer, repeated LT sensor reads crash \`bluetoothd\` during GATT discovery. Baseline: Debian 13 amd64, kernel \`6.12.96+deb13-amd64\`, BlueZ \`5.82-1.1\`, Realtek adapter \`0bda:b85b\`; the app uses Bleak \`3.0.2\` and dbus-fast \`5.2.0\`.

The temporary local package **\`bluez 5.82-1.1+sensogrid1\`** retains the Debian build and adds two upstream fixes from October 19, 2026:

- [\`6cdb936ebb6a3906062605883470d6b3a4e8c89e\`](https://github.com/bluez/bluez/commit/6cdb936ebb6a3906062605883470d6b3a4e8c89e): notify removal of inactive GATT services too, so discovery does not retain a freed pointer.
- [\`a338533f913bf42b267aeba30f1344d85459c13c\`](https://github.com/bluez/bluez/commit/a338533f913bf42b267aeba30f1344d85459c13c): prevent adding a service to the discovery queue twice.

**Deployed October 23, 2026 at 10:23:49 CEST.** Build, 201 upstream tests, and a regression test passed. At 10:25:40 CEST, all five fresh BLE measurements were verified after deployment, no sensor was unavailable, and NRestarts=0. This was only a short check; overnight stability had not been verified. Procedure, tests, and evidence are in [diagnostics/bluez-5.82-fixes/README.md](../diagnostics/bluez-5.82-fixes/README.md), with outage analysis in [docs/incident-2026-10-23-bluez.md](incident-2026-10-23-bluez.md). Restarting BlueZ restored measurements only temporarily; this fix targets GATT service lifetime. Sustained stability with all five sensors must be verified over a longer run.

Packages and a rollback version are on the host at \`/home/marek/sensogrid-bluez-5.82-fix-20261023/artifacts/\`. The installer backs up Bluetooth configuration and pairing state in a private \`backup-<UTC time>\` directory. It briefly stops only SensoGrid and Bluetooth, preserving InfluxDB and app data. It adds neither automatic BlueZ restarts nor host-management permissions to the web container.

**Later removal:** once the distribution's BlueZ demonstrably contains both fixes, return to a specific verified distribution version using the detailed instructions. A higher version number alone is not proof; release 5.87 preceded these commits. No \`apt hold\` or pin is set, but the \`+sensogrid1\` suffix may sort above later updates to the same Debian base, so check the return manually. Remove the patches, helper scripts, and this section only after a verified rollback and stable operation; until then keep the original \`5.82-1.1\` package for rollback.

