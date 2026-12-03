# BlueZ, sensors, and USB adapter — investigation on October 23, 2026

## Findings and limits

The cause of further BlueZ crashes was not established. An earlier kernel record
confirms SIGSEGV even with BlueZ 5.82-1.1+sensogrid1; matching symbols map the
fault to \`gatt_db_attribute_write\`. A different earlier record pointed to
\`discovery_op_complete\`. The top stack frame alone does not locate where
memory corruption began. It establishes neither a faulty adapter nor a
specific use-after-free fix.

No code was transferred to Debian in this round; nothing was installed,
stopped, or restarted. SSH commands only read state.

At 19:39 CEST, bluetooth.service was active, \`NRestarts=10\`, last started
at 19:31:41. Without the system journal, the reason for that last restart
was unconfirmed. A restart count is not automatically a count of proven
SIGSEGV events.

## Why no usable crash dump was available

Live checks found:

- Debian had BlueZ 5.82-1.1+sensogrid1, libbluetooth3 5.82-1.1, and
  firmware-realtek 20250410-2.
- \`systemd-coredump\` was not installed; \`coredumpctl\` and \`gdb\` were unavailable.
- \`/proc/sys/kernel/core_pattern\` contained only \`core\`.
- bluetooth.service had \`LimitCORE=infinity\` but also \`ProtectSystem=strict\`
  and no WorkingDirectory. No \`/core\` was found.
- The SSH user could not read system logs; “No entries” did not mean the
  journal was empty.

A relative core filename is written to the process working directory. In
combination with the service's read-only environment, this probably explains
why no usable file remained. The process working directory was not checked
with privileges, so this is not a proven cause for every missing dump.
See [Linux core(5)](https://man7.org/linux/man-pages/man5/core.5.html) and
[systemd-coredump](https://www.freedesktop.org/software/systemd/man/latest/systemd-coredump.html).

The next step must capture a real subsequent crash. A user can deliberately
enable system dump collection and a debugger on Debian:

\`\`\`sh
sudo apt install systemd-coredump gdb
cat /proc/sys/kernel/core_pattern
\`\`\`

After installation, check that core_pattern actually points to systemd-coredump
and was not left as \`core\` by another sysctl override. An exact symbol package
for the deployed custom version was already on the server; use it only while
the BlueZ package remains at the same version:

\`\`\`sh
sudo dpkg -i /home/marek/sensogrid-bluez-5.82-fix-20261023/artifacts/bluez-dbgsym_5.82-1.1+sensogrid1_amd64.deb
\`\`\`

After the next natural crash (do not deliberately crash production):

\`\`\`sh
sudo coredumpctl --no-pager -1 info bluetoothd
sudo coredumpctl debug bluetoothd --debugger-arguments="-batch -ex 'thread apply all bt full' -ex 'info registers'"
\`\`\`

This syntax follows [coredumpctl](https://www.freedesktop.org/software/systemd/man/latest/coredumpctl.html).
Raw dump memory remains on the server; the app's new export does not download
it. The host helper can include available \`coredumpctl info\` and system logs
in one ZIP. Without an installed core handler, no helper can reconstruct
memory from an earlier crash.

## Upstream and another hypothesis

The deployed 6cdb936ebb6a and a338533f913b backports address GATT service
lifetime but did not cover all observed crashes. Another potentially relevant
upstream commit was found: [input/hog: Cancel pending report requests on detach](https://github.com/bluez/bluez/commit/ff4fae3f2d172de788b18fecba8cf75f8e3e9ce8),
dated September 22, 2026. It addresses HID report callbacks that may run
after an object is freed. It was not included in the two backports.

This is a candidate to investigate, not a diagnosed fix for this incident:
sensors advertise UUID 1812 (HID), although the earlier full GATT dump did
not contain a HID service, and an earlier log had \`input-hog ... accept failed\`.
That alone does not establish an active faulty callback. Adding another patch
without a stack trace would again leave the cause unverified. If a backtrace
confirms the HoG path, compare the affected version and reproduce its
regression before another backport.

Upstream [issue 2486](https://github.com/bluez/bluez/issues/2486) also shows
that ordering or duplication of ATT/MTU responses can cause some discovery
failures despite a strong signal. It concerns a different device and is not
evidence of the same CX0726B problem. A specific \`btmon\` trace around an
outage is needed to distinguish these cases; no continuous radio capture was
enabled in this round.

## Stuck thermometers

Observed: a sensor disappeared from scans by both adapters while its display
continued measuring, and removing its battery brought it back. At the checks,
Debian had no active connection and Windows reported no known LT device
connected. This supports a hypothesis involving the sensor's Bluetooth state,
but does not prove that earlier unfinished communication, weak power, or RF
conditions played no role.

The exact meaning of a steady versus blinking circle could not be verified
in a trustworthy manual for this variant. The vendor's public [qaqa](https://d.ihunuo.com/app/dqwu)
page offers the app, not an explanation of the indicator. Its meaning is not
presented as a confirmed fact.

An initial technical [CX0726B analysis by pvvx](https://pvvx.github.io/CX0726B/)
reports an OM6621DB SoC, values transmitted only after connection, and about
80 µA while advertising versus 0.8 mA while connected to the original app
for the device examined there. Its short-battery-life conclusion cannot
automatically be applied to these particular devices: their exact hardware
variants and power draw were not measured at the time. This supports checking
battery voltage during transmission and disconnection behavior, not claiming
a reset fixed firmware or that every battery is defective.

At the next stuck state, first save a ZIP and record the time and icon state;
check HCI connections and advertising before resetting. Then reset one
sensor and compare its return. Leave healthy sensors alone. Do not run the
original mobile app concurrently with server collection.

## Adapter with an antenna

A better RF path may help, but cannot by itself fix a bluetoothd process
crash or bad sensor firmware. Advertised ranges of 30–100 m usually assume
open space, do not guarantee penetration through walls, and remain limited
by the sensor transmitter.

Choose by actual chip, USB ID, and revision, not just “Bluetooth 5.x” on
the packaging. [Home Assistant's experience with the same Linux BLE stack](https://www.home-assistant.io/integrations/bluetooth/)
lists EDUP EP-B3536 and Feasycom FSC-BP119 among usable antenna models. It
also notes UB500 issues with active connections, incompatible ATS2851 models,
and counterfeit CSR adapters. This is not a verdict on every revision, but
a reason not to buy an unverified generic dongle.

| Candidate | Assessment at the time |
| --- | --- |
| EDUP EP-B3536, genuine RTL8761BU | External antenna and documented Linux experience. A reliable Czech offer below CZK 250 could not be verified. |
| Feasycom FSC-BP119 | Vendor states Linux support and an antenna; [datasheet](https://www.feasycom.com/datasheet/fsc-bp119.pdf) lists up to 100 m in open space. A current offer within budget was not verified. |
| TP-Link UB500 Plus | Close to budget; [Heureka](https://prenasece-signalu.heureka.cz/tp-link-ub500-plus/) showed prices from CZK 271 without guaranteed shipping. The [vendor](https://www.tp-link.com/uk/home-networking/adapter/ub500-plus/) officially listed Windows; Debian suitability for a specific revision was not established. |

Prices and availability were checked on October 23, 2026 and may change.
No purchase in the CZK 200–250 range was confirmed as a sure choice for
Debian. Place an external USB adapter on a short USB 2.0 extension away
from metal housing and USB 3 devices; [Intel describes USB 3 interference
in the 2.4 GHz band](https://www.intel.com/content/www/us/en/content-details/841692/usb-3-0-radio-frequency-interference-impact-on-2-4-ghz-wireless-devices-white-paper.html).
Compare a new adapter with the current one at identical sensor positions,
concurrency 2, and the same retries. Selecting a specific hci adapter in
the app was outside this change; verify selection before testing with two
controllers.
