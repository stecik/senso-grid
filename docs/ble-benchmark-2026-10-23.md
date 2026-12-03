# SensoGrid: Debian versus Windows BLE benchmark, October 23, 2026

## Conclusions

- **Debian: profile B, at most two concurrent reads, performed best.** It delivered 43/50 scheduled samples (86%); 50% completed within one minute. Sequential A delivered 72%, parallel C 60%. This was the best result in this pilot, not a guarantee of long-term stability.
- **Windows: C delivered the most samples, 40/50 (80%).** It read all four visible sensors 10/10 times. Living Room had disappeared before the Windows part began. A/B had no connection failures after finding a device; C needed retries after ten timeouts. A difference of a few samples over ten minutes does not establish a clearly most stable PC profile.
- **BlueZ crashed again despite the temporary backport.** SIGSEGV was confirmed during D; the automatic restart count later rose further. More retries do not fix a Bluetooth service crash.
- **The Debian app was restored at 12:13:50 CEST.** InfluxDB and other apps were not stopped for the test. At the final check at 14:23:37 CEST, the app was running and healthy, with three sensors currently fresh; Living Room and Bathroom readings were stale. Restoring the process did not resolve availability.

## Conditions and environment

| | Debian server | Windows PC |
| --- | --- | --- |
| Adapter | Realtek USB 0bda:b85b | Intel Wireless Bluetooth USB 8087:0029 |
| OS | Debian 13, kernel 6.12.96+deb13-amd64 | Windows 11, build 26300 |
| Bluetooth stack | BlueZ 5.82-1.1+sensogrid1 | Intel driver 23.70.0.2 / WinRT |
| Python / Bleak | 3.13.17 / 3.0.2 | 3.13.15 / 3.0.2 |
| Start | 10:49:59 CEST | 11:31:06 CEST |

According to the user, the adapters were in opposite corners of the same room and were not moved during measurement. This compares complete setups at those positions; the difference cannot be attributed solely to the controller or OS.

Each host ran A → B → C → D for 600 seconds per profile with 20 seconds of idle time between profiles. The full Debian run preceded the full Windows run; the original collector remained stopped for both. Bluetooth was not reset between profiles. The order was not balanced, so progressive deterioration cannot be ruled out.

| Profile | Concurrent-read limit | Start offset |
| --- | ---: | ---: |
| A | 1 | 0 |
| B | 2 | 0 |
| C | 5 | 0 |
| D | 5 | 500 ms by position |

Common settings: scheduled 60-second slots, three total attempts, 1/2-second backoff, initial scan 15 seconds, retry scan 5 seconds, measurement timeout 12 seconds plus the driver's existing connection budget. Scanning and connecting were mutually exclusive. Sensor order was shuffled for each slot with the same seed on both hosts. Neither driver nor protocol changed.

Ten slots × five sensors = 50 opportunities per profile. Missed slots were not queued: a wholly elapsed slot was skipped. The runner waited for each batch. Production instead measured its interval from completion and also waited for a batch; its overnight sample count is not directly equivalent to this test.

## Overall results

Success means an actually decoded measurement. Delivered and on-time percentages use all 50 scheduled opportunities as the denominator. On time means completed within 60 seconds of the scheduled start, including scanning, queuing, and disconnection. “First attempt” counts only completed first driver calls; it also includes failure to find a device before connecting.

| Host | Profile | Delivered / 50 | Delivered | On time | First attempt | Completed attempts | Failed attempts | Failed cycles | Skipped | Time-limited |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| debian | A | 36 | 72% | 34% | 60% | 73 | 37 | 9 | 5 | 0 |
| debian | B | 43 | 86% | 50% | 73.33% | 59 | 16 | 1 | 5 | 1 |
| debian | C | 30 | 60% | 38% | 31.11% | 83 | 53 | 11 | 5 | 4 |
| debian | D | 22 | 44% | 18% | 27.5% | 85 | 63 | 15 | 10 | 3 |
| windows | A | 38 | 76% | 76% | 74% | 75 | 37 | 12 | 0 | 0 |
| windows | B | 37 | 74% | 74% | 74% | 76 | 39 | 13 | 0 | 0 |
| windows | C | 40 | 80% | 80% | 58% | 81 | 41 | 10 | 0 | 0 |
| windows | D | 34 | 68% | 52% | 44.44% | 81 | 47 | 11 | 5 | 0 |

A failed cycle exhausted all attempts. A skipped opportunity never started. A time-limited opportunity started but had no final result by profile end. A failed attempt can later recover and is not the same as a failed cycle.

## Per-sensor success

Each cell shows successful readings / 10; for example, 9/10 = 90%.

| Sensor | Debian A | B | C | D | Windows A | B | C | D |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Bathroom | 6/10 | 9/10 | 6/10 | 3/10 | 9/10 | 9/10 | 10/10 | 8/10 |
| Bedroom | 9/10 | 8/10 | 8/10 | 8/10 | 10/10 | 9/10 | 10/10 | 8/10 |
| Living Room | 8/10 | 9/10 | 3/10 | 0/10 | 0/10 | 0/10 | 0/10 | 0/10 |
| Kitchen | 9/10 | 9/10 | 7/10 | 6/10 | 10/10 | 10/10 | 10/10 | 9/10 |
| Pantry | 4/10 | 8/10 | 6/10 | 5/10 | 9/10 | 9/10 | 10/10 | 9/10 |

Living Room (02:00:00:5E:00:05) stopped appearing during Linux C and was absent from D and all Windows profiles. Later independent unfiltered 20-second scans on both hosts missed it but found all other sensors. Debian had no active connection at the time of inspection. This does not identify why it disappeared.

According to the user, its LCD kept updating; a circle next to °C stayed lit while the others blinked. The symbol's meaning was unverified. After battery removal, Living Room returned: production saved a measurement at the same MAC at 12:34:38 CEST. It was stale again at the final check. Neither lasting recovery nor a particular firmware fault was established.

Secondary comparison of the other four sensors only (40 opportunities):

| Host | A | B | C | D |
| --- | ---: | ---: | ---: | ---: |
| debian | 28/40 (70%) | 34/40 (85%) | 27/40 (67.5%) | 22/40 (55%) |
| windows | 38/40 (95%) | 37/40 (92.5%) | 40/40 (100%) | 34/40 (85%) |

This exclusion is retrospective; the complete five-sensor table remains above. Windows actually read at most four available devices. This did not verify five concurrent connections or any general ten-connection hardware limit.

## Latency and error types

Cycle duration here is from scheduled start to successful completion, not just data transfer. P95 is a descriptive estimate from a small sample.

| Host | Profile | Median cycle s | P95 cycle s | LookupError | BleakError | BleakDBusError | TimeoutError |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| debian | A | 60.757 | 103.723 | 13 | 22 | 0 | 2 |
| debian | B | 57.691 | 87.705 | 0 | 4 | 2 | 10 |
| debian | C | 48.694 | 109.692 | 0 | 23 | 1 | 29 |
| debian | D | 66.689 | 128.686 | 23 | 16 | 3 | 21 |
| windows | A | 25.598 | 39.428 | 37 | 0 | 0 | 0 |
| windows | B | 23.058 | 32.898 | 39 | 0 | 0 | 0 |
| windows | C | 25.556 | 44.297 | 31 | 0 | 0 | 10 |
| windows | D | 37.238 | 109.754 | 27 | 0 | 0 | 20 |

- LookupError: the device was absent from the current discovery cache. This does not prove a failed physical connection. All recorded Windows A/B errors were of this type, many caused by the persistently missing Living Room sensor.
- Linux BleakError often said “device … not found”: a stale or removed BlueZ object. A retry must refresh the BLEDevice/discovery state, not just reconnect with an old object.
- Windows C had ten TimeoutError events but eventually read all four visible sensors 10/10 times. D had 20 timeouts, longer cycles, and five skipped opportunities. The 500 ms offset did not help in this run.
- Linux B reduced waiting and loss compared with A. This does not identify “overloaded chip” as the cause: concurrency, shared scanning, GATT state, and sensor state all changed. RSSI came from the last advertisement, not a continuous connection-signal measurement.

## BlueZ and experiment limits

At 11:25:26 CEST during Linux D, while the production app was stopped, systemd recorded status 11/SEGV and an automatic bluetoothd restart. The kernel confirmed a segfault. Symbols matching the deployed custom build mapped offset 0xf6fbe to gatt_db_attribute_write. An earlier crash pointed to discovery_op_complete. Different addresses alone do not prove different root causes; no complete backtrace/core was available.

Deployed BlueZ was **5.82-1.1+sensogrid1**, based on Debian **5.82-1.1**; libbluetooth3 stayed at **5.82-1.1**. Temporary backports: 6cdb936ebb6a3906062605883470d6b3a4e8c89e and a338533f913bf42b267aeba30f1344d85459c13c. Their earlier passing tests did not prove the production crash fixed. See the [incident](incident-2026-10-23-bluez.md).

After the app was restored, NRestarts rose from 1 to 2 at 12:14:53; at the final check it was **5**, with last start at 13:02:26 CEST. The SSH user lacked system-log access for these later restarts, so their reasons were unconfirmed. They were not automatically classified as further SIGSEGVs.

The original measurement script reported a write error after closing its journal on Linux: slow cleanup of a canceled task was not finished before profile closure. C and D each had one started opportunity incorrectly marked skipped. Totals were recalculated from unchanged raw journals as “time-limited” (C: skipped 6→5, time-limited 3→4; D: 11→10, 2→3). Success and error counts and delivered/on-time percentages were unchanged. Full isolation of cleanup at these profile boundaries cannot be confirmed retrospectively; C/D are therefore pilot data, not clean causal proof.

The future runner explicitly cancels and awaits every sibling task before closing the journal. Eight regression tests passed; the benchmark was not repeated after this fix. Linux D was additionally affected by the confirmed BlueZ crash. Ten-minute windows, fixed order, and the Living Room outage limit all cross-platform conclusions.

## Recommended next steps

1. For further Debian production verification, choose concurrency **2**, not 5/10. The 86% result was the best of this run but still insufficient to claim stable collection.
2. Before another BlueZ change, capture a core/full backtrace for the current crash. systemd already restarts the service; more frequent app-triggered restarts would not address the cause.
3. Refresh the discovery object after “device not found” and stagger sensor deadlines so one unavailable sensor does not delay all others. Then separately measure the requested **five attempts** with a bounded total duration; more attempts without a budget can harm timeliness.
4. Once all five devices recover, repeat a longer A/B/C in alternating order, ideally with adapter positions swapped. For PC, C is a candidate for most deliveries and A/B for fewer connection errors; these data do not select a clear long-term winner.

**This experiment did not change production retry count or concurrency; the original three attempts remained.** Runner changes were diagnostic only. No further BlueZ version or permanent watchdog was installed.

## Service restoration and retained evidence

The supervisor stopped only sensogrid-app-1 at 10:49:59 CEST and restored it at 12:13:50. Before/after snapshots confirmed every other originally running container, including InfluxDB, retained the same ID and running state. The benchmark and Windows process ended; temporary Windows sleep prevention was released and its process was no longer running.

After restoration, new real samples from all four then-visible sensors were verified in SQLite and directly in InfluxDB; Living Room later returned after a reset. Final check at 14:23:37 CEST:

| Sensor | Last real measurement CEST |
| --- | --- |
| Pantry | 14:22:18 |
| Kitchen | 14:23:18 |
| Bedroom | 14:22:53 |
| Bathroom | 13:27:16 — stale |
| Living Room | 12:34:38 — stale |

Reproduction and safety: [diagnostic instructions](../diagnostics/ble-benchmark/README.md). Machine-readable per-sensor results, errors, and intervals: [CSV](../diagnostics/ble-benchmark/results-2026-10-23.csv).

Raw evidence in ignored .logs/ble-benchmark-20261023/: debian/ and windows/ contain A–D.jsonl, original summary.json, summary-corrected.json, metadata.json, and complete.json; debian-host/ contains logs for the first system crash, container snapshots, and supervisor.jsonl. The measured script is benchmark-used.py. The corresponding server measurement is at /home/marek/sensogrid-ble-benchmark-20261023/artifacts/debian/. No experimental measurements were written to production history.

Identical measured script on both hosts, SHA-256: f9ba231805e4ce42426c19638e7f5ab62ee4cdbebf20028aa44538225dec3d13. Identical production LT driver SHA-256: afe0848cc04ec3f6d7d2de9e7452946f570a1880259a9d8bf0c748d55e93310d. The current runner includes the later accounting and task-cancellation fixes described above.

Code checks: backend 72 passed, 1 skipped; targeted benchmark tests 8 passed; Ruff check and format check passed for three added Python files. No commit or production image change.
