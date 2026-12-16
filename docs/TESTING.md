# Testing record - preview 0.1.3 (status of 2026-10-28, evening)

Tests were run by the author with the driver on real PCs and in VirtualBox. The standard stress test ("soak") is a
script that repeats: download a 20 MB file from a web server on the development PC over the WiFi link, then send three
pings; every iteration is logged with its time and the ping loss. A second script (the watchdog) pings the router
every 3 s and logs a stall after six misses in a row. A run is clean if the machine neither traps nor freezes and no
stall is logged.

## Machines

| Name | USB controller | Kernel | Used for |
|---|---|---|---|
| ArcaMiix | xHCI (USB 3) | ArcaOS 5.1.1, 14.204 SMP, several logical CPUs | both drivers |
| PC1 | EHCI (USB 2), also UHCI | 14.204 SMP; `/CPUMASK=1` (one CPU) for some runs | 8821AU |
| VirtualBox VM | EHCI or xHCI | uniprocessor | development |

The access point is a WPA2-PSK mesh router on 2.4 GHz channel 1.

## RTL8821AU driver (`RTL8821AU.OS2`)

| Run | Result |
|---|---|
| VM, EHCI: join, DHCP, ping, TCP both ways, 5 forced re-associations | pass (about 170 KB/s, limited by the VM's USB emulation) |
| ArcaMiix, SMP: 199 downloads of 20 MB (4 GB, 55 min) with ping, development build | pass: no trap, no freeze, 0% ping loss |
| ArcaMiix, SMP: 450 downloads of 20 MB (1 h 56 min) with ping and watchdog, release build | pass: no trap, no freeze, no stall; 449 of 450 iterations 0% ping loss (one lost 1 of 3); counters: no AP de-authentication, 1 key installation, no lock timeouts |
| PC1, one CPU: join, 35 downloads | clean (run ended by a reboot to test SMP) |
| PC1, SMP, **first run after a boot** | **failed**: from the PC, pings and downloads to one WiFi neighbour (the development PC) got no answer, while pings to the router and the internet worked and the neighbour could still reach the PC. Not understood. Counters showed no lock timeouts, and ReceiveChain returned a status other than "success / wait" for about 19% of the frames |
| PC1, SMP, after a reboot (build that also records the ReceiveChain status codes; same code otherwise) | **383 downloads of 20 MB over 4 h 27 min on two CPUs: 382 iterations with 0% ping loss, one with 33%, no stall, no trap, no freeze.** The machine stayed up until the script ended 1 h 30 min later (the web server on the test PC had stopped; those last iterations only pinged and are not counted) |

Throughput measured on ArcaMiix: 1.1-1.9 MB/s download. Receiver gain control (see CHANGELOG) fixed a loss of
sensitivity close to the access point (45% retries at -30 dBm before it).

Problems found and fixed during these runs (all described in CHANGELOG.md): a trap in `SOCKETS` (frames were handed
to TCP/IP from the USB completion), a complete freeze (a transmit lock that disabled interrupts across a call into
the USB stack), the access point's de-authentication frames being ignored (a 26-byte frame was rejected as too short),
and a lost-gain problem near the access point.

## RTL8188EU driver (`RTL88EU.OS2`)

| Run | Result |
|---|---|
| 0.1.2 release on PC1, SMP, soak (20 MB downloads + ping) | traps in `AFINETK`/`SOCKETS` within 5-20 minutes, always on CPU 01 (also with 0.1.1) |
| 0.1.2 release on PC1, **one CPU** (`/CPUMASK=1`), 92 downloads, 50 min | no trap |
| 0.1.2 release on ArcaMiix, SMP, soak plus `yum`/`rpm` updates on the same link, 2026-10-28 | 43 iterations (about 65 min) clean, then **trap 000E in `AFINETK`**, CPU 01, `CS:EIP 0168:f0b6a9b6`, `CR2 00000014` |
| **0.1.3 build (this package)** on ArcaMiix, SMP, soak plus `yum`/`rpm` updates over the same link | **189 downloads of 20 MB over 3 h 53 min (with `yum`/`rpm` running for part of it): no trap, no freeze; 152 iterations with 0% ping loss, 34 with 33%, 3 with 66%.** One stall of 18 s at 16:15 that recovered by itself (at that moment every transmit had completed and no lock timeouts were counted). ArcaMiix stayed up and reachable until the script ended nine and a half hours after the start (the test web server had stopped at about 20:00, so the later iterations only pinged). The 0.1.2 driver trapped about 65 minutes into the same load |

## What the counters said (both drivers, new builds)

`TXQTMO` (transmit lock gave up), `INDTMO` (indication wait gave up), `INDDROP`, failed transmits: all 0 in the long
runs on ArcaMiix. `TXQRE` (a CPU re-entered the transmit lock): 1-3 per run. Both CPUs and more (APIC ids 0-3) were seen
running the transmit and receive paths.

## 0.1.5a2 alpha (2026-12-16): what has been run

* Merged from Paul Smedley's fork: HT40 receive on 5 GHz (`R21_HT40`), TransmitChain without the transmit-slot wait (`R21_TX_WAIT 0`),
  control frames and most TX reports kept off the USB receive path (`R21_CTLMAP_LINKED`, `R21_RPT_MASK`), and the `AP HTCAP=` read-out.
  The results come from his tests (and David McKenna's): uploads 0.68 -> 1.00 MB/s with no slot wait; about a third fewer USB receive
  transfers per downloaded frame with the filter; with HT40 and no slot wait a 5 GHz download of 3.73 MB/s where Windows with the same
  dongle, router and server reached 4.8 MB/s.
* Here: both drivers build with `build.cmd` (RTL8821AU: only unused-symbol warnings). The RTL8821AU data segment is 0xFE54 of 64 KB:
  **428 bytes free** (498 in 0.1.5a1), so there is no room left for more features in this 16-bit driver.
* **Not run here:** nothing in this release has been loaded on a machine by the maintainers since the merge. The 0.1.5a1 results below
  do not cover HT40, the changed transmit path or the receive filter. Reports with the read-out (`copy \DEV\WRND32$ file`) are welcome.

## 0.1.5a1 alpha (2026-11-22): what has been run

* Merged from Paul Smedley's fork (pull request #5 and the ones before it): HT20 / WMM client, Block Ack receive with a reorder buffer,
  8 NDIS receive buffers, 7 USB transmit slots. He tested those on his hardware (5 GHz 3.3 MB/s, 2.4 GHz 2.9 MB/s in his last runs).
* Here: both drivers build with `build.cmd` (no errors). The RTL8821AU data segment is 0xFE0E of 64 KB (498 bytes free).
* RTL8821AU on ArcaMiix (real PC, SMP kernel, xHCI), installed over the 24only test build, rebooted: firmware loaded at the first try, joined
  the author's dual-band router on 5 GHz channel 149 (-44 dBm) with an HT association (`HT=1 GRANT=7`), DHCP lease, Block Ack agreement for
  TID 0 (`BAACC=1 BAON=33`). Three 20 MB HTTP downloads from a PC that is itself a Wi-Fi client of the same router (so every byte crosses
  the air twice): 1.12, 1.58 and 1.57 MB/s. After the runs: 44,263 frames received in A-MPDUs, 316 out of order, all 456 held frames released in
  order, `SKIP=0 STALE=0`, 1 frame dropped for want of a receive buffer (`DNDROP=1`, `WAIT=6`, `HKMAXQ=8`), no CRC errors, `NTXNOSLOT=0`.
* Not run: 2.4 GHz, a wired server, a comparison with 0.1.4a4 on the same path, a long soak, the RTL88EU driver on hardware.

## 0.1.4a4 alpha (2026-11-09): what has been run

* Only the boot messages changed since 0.1.4a3; both drivers were rebuilt. The 0.1.4a3 results below still stand for the unchanged code.

## 0.1.4a3 alpha (2026-11-08): what has been run

* Open (unencrypted) networks: joined and got a DHCP lease from a hotel's open network (SSID with a captive portal) on 2.4 GHz
  (channels 1 and 6) and 5 GHz (channels 36 and 48), through the driver's own DHCP helper; pings to the gateway and to the internet
  answered, and a web request through the dongle returned the hotel's login-page redirect. The login itself (room number) was not
  completed in the test VM, which is a browser matter. No long run on an open network yet.
* Paul Smedley's DHCP read-out fix, 5 GHz transmit power from the eFuse and firmware IQ calibration: merged from his pull requests;
  they were tested by him, and the join / DHCP / ping path was run again here after the merge (VM, USB passthrough, one 5 GHz
  access point and one 2.4 GHz). No soak was run on this build.
* Both drivers build with `build.cmd`. The RTL8188EU open-network port (same code as the RTL8821AU one) is build-tested only: it has not
  been run on an RTL8188EUS dongle.

## 0.1.4a2 alpha (2026-11-06): what has been run

* Both drivers build with `build.cmd` and with the new `wmake` makefiles (byte-identical apart from the compile date).
* The RTL8821AU address fix (radio keeps the stack's address when the stack bound first) is build-tested; the forced late-bind case
  (`DBG_LATE_MAC`) and a long run with it have not been run on hardware yet. It is the cause identified from a forum report: the
  adapter's real MAC in the driver read-out differed from the interface MAC shown by `netstat -n`.
* The 0.1.4a1 results below still stand for the unchanged code (a 449-iteration soak on 5 GHz channel 149).

## 0.1.4a1 alpha (2026-11-02): what has been run

* Both drivers compile and link; the release builds have the debug channel read-only.
* RTL8821AU (ArcaMiix, SMP kernel, xHCI): the new scan-table code lists the author's dual-band router on 5 GHz channel 149 (-22 dBm) and other 5 GHz
  access points (channels 36, 48, 149, 161) that were missing before; the transmit-watchdog counters stayed at 0 (it never fired).
* RTL8821AU 5 GHz join (ArcaMiix, 2026-11-03, debug build with the band preference switched on): the router's channel 149
  access point was chosen, authentication and association worked first time, the WPA2 handshake completed, ping to the router 0% loss,
  three 20 MB downloads at 1.66-1.72 MB/s.
* The final release binary of this alpha (debug channel read-only, band preference on, md5 `8c953805...`) chose and joined the channel 149
  access point by itself after a boot (2026-11-03): handshake complete, ping 0% loss, one 20 MB download at 1.71 MB/s.
* **Soak of the RTL8821AU alpha (ArcaMiix, SMP kernel, xHCI, joined on 5 GHz channel 149, 2026-11-03):** 449 downloads of 20 MB
  (9.4 GB) in 1 h 58 min, each followed by three pings. Every download completed in full (no curl error, no short transfer),
  **all 449 iterations had 0% ping loss**, speed 1.09-2.00 MB/s (median 1.75), no stall logged by the watchdog, no trap, no freeze.
  Counters at the end: no AP de-authentication, one pairwise and one group key installation, no indication timeouts or drops, no
  failed transmits, transmit watchdog never fired (`NTXSTUCK` 0, `TXUNSTICK` 0), `TXQTMO` 41 (frames refused by the bounded transmit
  lock and retried by the stack), both CPUs and more (APIC ids 0-3) ran the transmit and receive paths.
  **The RTL8188EU alpha has not had a soak.**
* RTL8188EU: compiled only; the changed transmit-recovery code (cancel stuck requests at task time) has not been run on hardware.
* The earlier stall seen on ArcaMiix after a debug full scan was the debug command leaving the radio on another channel, not a driver fault.

## Not tested

5 GHz association; WPA3/WEP/open networks (the 8188EU driver connects to WPA2-PSK; others were not exercised);
more than one dongle at a time; sleep/resume; USB hubs; machines other than those listed.

## Test-rig caveat

The test web server ran on the author's Windows PC, which went to sleep (modern standby) several times in the evening and
stopped serving at about 20:00. Iterations from then on are not counted above: their downloads timed out after 60 s and
their pings to that PC often failed because it was asleep. Some of the 33% / 66% ping-loss iterations in the earlier
hours may also coincide with that PC dozing.
