## 003 — Gateway could not reach Mosquitto: broker bound to localhost only

2026-10-28 · Project 4, Modbus-MQTT gateway · Broker configuration

**Symptom** After starting Mosquitto, the gateway kept printing `MQTT CONNECT FAIL lastError=-3 returnCode=0` and `BUFFERED seq=...` with `dropped=0`. Mosquitto showed no connection attempts from the gateway.

**Hypotheses**

1. The hotspot gave the laptop a new IP and the sketch's `BROKER_IP` was stale.
2. Windows Firewall was blocking port 1883.
3. Mosquitto was not listening on the WiFi interface.
4. The broker was rejecting the client (login or protocol problem).

**Falsification**
- (1) `ipconfig` showed the laptop still at 10.248.26.27, same as the sketch. Ruled out.
- (4) `returnCode=0` means the broker never answered at all, so it was not a rejection. Ruled out.
- (2) and (3) `netstat -an | findstr 1883` showed only `127.0.0.1:1883` and `[::1]:1883`, both loopback. A firewall rule would not matter for a socket nothing outside the laptop can reach. Pointed at (3).

**Localisation** Changed `p4.conf` to `listener 1883 0.0.0.0` and restarted. `netstat` then showed `0.0.0.0:1883 LISTENING` and the gateway connected immediately, with PUBLISH and PUBACK lines in the Mosquitto window.

**Root cause** Mosquitto was listening on loopback only, so no other device could connect. The exact reason it bound to localhost is not established. The likely candidates are that the running instance was not using `p4.conf`, or that this version's default for a bare `listener` line is local-only. I did not test which.

**Fix** Explicit bind address in `p4.conf`: `listener 1883 0.0.0.0`.

**Cost** 30min

**Prevention** After starting any broker, run `netstat -an | findstr 1883` and confirm `0.0.0.0:1883` before blaming the device or the network. Read the error code first: `lastError=-3` with `returnCode=0` means the TCP connection failed, which is a network-layer problem, not an MQTT one.

---

## 004 — `sta is connecting, cannot set config`: reconnect logic restarting its own attempts

2026-10-27 · Project 4, Modbus-MQTT gateway · WiFi reconnect

**Symptom** Serial output printed `sta is connecting, cannot set config` repeatedly and WiFi did not recover. Earlier Mosquitto lines showed `connection closed by client` and `exceeded timeout (keepalive k10)`.

**Hypotheses** I thought it was the mqtt problem but then I realised it was just I forget to add the password changes in the actual code.

**Falsification** Quick Realisation when pressured on what might be wrong.

**Localisation** The message pointed at `WiFi.begin()` being called while an attempt was in progress. My `tryReconnect()` called `WiFi.begin()` every 5 s, and a connection attempt can take longer than 5 s, so each call restarted the attempt before it finished.

**Root cause** The retry interval was shorter than the time one attempt needs, so the reconnect logic kept resetting itself.

**Fix** Turned on `WiFi.setAutoReconnect(true)` and `WiFi.setSleep(false)`, set MQTT keepalive options with `mqtt.setOptions(30, true, 5000)`, and limited manual `WiFi.begin()` to once per 30 s.

**Cost** 20min

**Prevention** A retry timer must be longer than the slowest successful attempt. When an API returns "busy" or "already connecting", suspect your own retry loop first. Note: after the fix I believe there were no disconnects, but I never counted the `disconnected:` lines, so that claim is not measured.

---

## 005 — Long run of TIMEOUT after a re-flash: wires in the wrong breadboard holes

2026-10-27 · Project 4, Modbus-MQTT gateway · RS-485 wiring

**Symptom** After a re-flash, the gateway printed `TIMEOUT` continuously instead of readings.

**Hypotheses** After the coded uploaded I connected one wire in adjacent hole on the breadboard instead of the actual hole.

**Falsification** The same sketch had worked before the re-flash, which made a code fault less likely. I thought the mqtt got disconnected.

**Localisation** Inspecting the breadboard showed wires connected to the wrong holes.

**Root cause** Wiring error, not a code fault.

**Fix** Moved the wires back to the correct holes.

**Cost** 30min

**Prevention** When a working sketch suddenly fails after a re-flash, check the physical wiring before the code. A breadboard photo of the working state, committed to the repo, would settle this in seconds.

---

## 006 — Real WiFi password committed to a public repo

2026-10-28 · Project 4, Modbus-MQTT gateway · Repository hygiene

**Symptom** None at runtime. Found by running `git log -S"harsh123" --oneline` at the start of the session.

**Hypotheses** Not applicable. This was a deliberate check, prompted by the sketch holding the real password.

**Falsification** The search returned commit `0db07a2`. `git log -S"harsh123" --oneline origin/main` after the push showed `0db07a2` (added) and `9487c1d` (removed).

**Localisation** The password was added in `0db07a2`, and I pushed that commit to the public repo along with the one that removed it.

**Root cause** I committed a sketch with the real password in it. Removing it from the file in a later commit does not remove it from history, so anyone could read the old commit on GitHub.

**Fix** Changed the hotspot password so the leaked one is worthless. I chose this over rewriting history, because a force-push costs more than the exposure does on a private hotspot. The new password lives only in the local sketch. The repo uses placeholders.

**Cost** 20min

**Prevention** Before every commit, I changed the password in the code directly. Never use `git add .` while a credentialed sketch is inside the repo folder. History is permanent, so a leak is fixed by rotating the secret, not by editing the file.

---

## 007 — Re-flash did not take the new WiFi password (gateway stayed on the old one)

2026-10-28 · Project 4, Modbus-MQTT gateway · Deployment

**Symptom** After changing the hotspot password and powering the setup back on, the gateway kept printing `BUFFERED seq=...` and never printed `MQTT OK`, even though Mosquitto was running on the correct IP.

**Hypotheses**

1. Broker not reachable (as in entry 003).
2. Gateway could not join the hotspot.

**Falsification** `ipconfig` and the Mosquitto startup output were both correct, which pointed away from the broker. I then recalled that I had not uploaded the sketch after changing the password.

**Localisation** The board was still running firmware with the old password.

**Root cause** I changed the hotspot password but did not re-flash the gateway.

**Fix** Put the new password in the local sketch and flashed. `MQTT OK` appeared right after.

**Cost** 5min

**Prevention** When a credential changes, update and flash the device in the same step, then confirm `MQTT OK` before starting any test.

---

## OPEN — not bugs yet, no root cause

These do not get a root cause until they are measured.

- **`PUBLISH FAIL ... lastError=-9`** during an early large flush after the broker fix. Not reproduced in the later 527-line flush. Cause unknown.
- **Garbage characters on USB serial** before large `FLUSHED` lines, and once with no flush (before `SENT seq=6322`). Not shown to be a firmware reset, not ruled out.
- **Zero-point shift** from about -15 to +16 mA (2026-10-26) to about -57 to -143 mA after the power source changed. Cause not established. Take the 500-sample noise measurement with the power setup you keep.

---

## 008 — Sequence numbers repeated after reset (`9301–9308` duplicated)

2026-12-09 · Project 4, Modbus-MQTT gateway · Sequence persistence & boot logic

**Prior belief (overturned)** A reset never produces duplicates.

**Symptom** When I checked `p4_10min.txt` after pressing `EN` about 8 readings after the previous boot printed `BOOT seq starts after 9300`, I saw the run of 8 sequence numbers (`9301–9308`) appear twice—with `18 mA` on line 401 and `0 mA` on line 433. The boot line printed right around the restart was `BOOT seq starts after 9300`, and the earlier `BOOT seq starts after` line before the repeat also printed `9300`.

**Hypotheses** None formed about the cause before reading the file.

**Falsification**
- Not one line printed twice: the currents differ (`18 mA` on line 401 vs `0 mA` on line 433).
- Not a file appended twice: scanning `p4_10min.txt` through `9301–9308` and forward through `9309–9882` showed only `9301–9308` repeats, matching `SENT 581 + BUFFERED 9 = 590` lines vs `582` unique sequence numbers (`590 - 582 = 8`).

**Localisation** Inspected boot initialization (`loadSeq()`, `seq = (saved == 0) ? 0 : saved + SEQ_SAVE_EVERY; lastSavedSeq = seq;`) and the `saveSeq()` call site (`if (seq - lastSavedSeq >= SEQ_SAVE_EVERY) saveSeq(seq);`) in the gateway sketch, along with the boot lines before and after the repeat in `p4_10min.txt`.

**Root cause** After boot, `lastSavedSeq` is set to `saved + 10` (`9300`), not to the value actually on flash (`9290`). The save condition `seq - lastSavedSeq >= 10` therefore doesn’t fire until `seq` reaches `9310`. A reset before that finds flash still holding `9290`, computes `9300` again, and replays `9301–9308`. The first boot printed `9300`, the run reached `9308`, and the second boot printed `9300` again. (Note: the 2026-10-27 skip is consistent with, not verified by, the same logic for a reset after a save; delivery of the first copies of `9301–9308` to the broker is unverified.)

**Fix** Not fixed. The firmware is untouched. Decision on 2027-01-10.

**Cost** 50min

**Prevention** Checkpoint ahead, not behind: write the boot value to flash immediately after the `+10` jump, so flash and `lastSavedSeq` agree from the first reading. Beyond that, whenever a variable mirrors persistent state, set it from what was actually stored and not from a computed value.
## 009 — Continuous TIMEOUT on the rebuilt rig: loose A/B wires and DI shorted to DE

2026-12-08 to 2026-12-09 · Project 4, Modbus-MQTT gateway · RS-485 wiring

**Symptom** PuTTY printed `TIMEOUT` continuously and no readings came through.

**Hypotheses** I first suspected a problem with the broker or the connections.

**Falsification**
- Checked the broker: it was fine.
- Restarted everything from the command line: same fault.
- Tightened the loose A/B wires: `TIMEOUT` still appeared, so A/B was not the only cause.

**Localisation** On 2026-12-09, I went back through the connections and found `DE` and `DI` shorted together, with `DE` and `RE` not tied.

**Root cause** Two stacked faults: loose A/B wires, and `DI` wired to `DE` instead of `DE` tied to `RE`.

**Fix** Tightened A/B. Tied `DE` and `RE` together on GPIO4 and moved `DI` to GPIO27.

**Prevention** Continuity-check every wire before first power-up. TIMEOUT is a Modbus/RS-485 symptom (no reply came back over the bus), so check A/B, DE/RE and DI before touching the broker, which sits further down the chain. After fixing one fault, expect a second one: a symptom that doesn’t change after a fix means another cause is still there.

**Cost** About 1 h on 2026-12-09 (wall-clock). 2026-12-08: about 2 h, a guess, not measured.

## 010 — MQTT connect fails: broker IP in firmware did not match the laptop's IP
2026-12-14 · Project 4, ESP32 Modbus RTU to MQTT gateway · MQTT broker address (firmware config)

**Symptom** MQTT failed to connect with lastError=-3. Serial monitor showed BUFFERED from about seq 10581 to at least seq 11137, dropped=0. Exact duration and what the dashboard showed: not recorded.

**Hypotheses**       (1 and 2 reconstructed, not recorded at the time)
                 1. Hotspot 1-device limit. I stated this as a theory before checking.
                    Setting was 4, so ruled out.
                 2. Hotspot band. It was set to 5 GHz; switching to 2.4 GHz fixed the WiFi
                    connection, but MQTT still failed.
                 3. I assumed the laptop's IP would not change and kept the old broker IP
                    in the code.

**Falsification**    Ran ipconfig on the laptop and compared its IPv4 with BROKER_IP in the sketch.

**Localisation**     The sketch said 10.248.26.27; the laptop's IPv4 on the hotspot was 10.175.115.27.

**Root cause**       BROKER_IP hardcoded in firmware (10.248.26.27) did not match the laptop's
                 actual address (10.175.115.27). The hotspot assigns the address, so it changes.

**Fix**              Set BROKER_IP = "10.175.115.27" and re-flashed. MQTT connected, SENT 11310-11320
                 with PUBACKs seen on the broker.

**Not observed**     The re-flash is a reset. What happened to the buffered readings afterwards
                 was not seen (FLUSHED prints a count, not seq numbers).

**Cost**             About 2 h (rough estimate, not logged).

**Prevention**       Before every test, run ipconfig and compare the laptop's IPv4 with BROKER_IP.

## 011 — Expressions "Multiple errors reported / No symbol a": target running, and globals discarded by the linker
2026-12-16 · STM32 LED work (nucleo_blink_vendor, Nucleo-F411RE) · STM32CubeIDE debugger, linker (--gc-sections)

**Symptom**          Adding a and b in Expressions gave "Multiple errors reported" ("No symbol a").
                 Breakpoints on Reset_Handler and main did not clear it. Memory view showed 00000000.
                 Reconstructed from the screenshot: the target was running, not halted at main()
                 as I believed.

**Hypotheses**       1. Code not uploaded, cleaned, built or debugged properly.
                 2. Execution/breakpoint problem (set breakpoints on Reset_Handler and main).
                 3. Values not reaching memory (memory view showed 00000000).
                 4. Linker discard.

**Falsification**    1. Clean rebuild and debug again: no build errors, same Expressions error,
                    so not a bad build or upload.
                 2. Breakpoints did not clear the error (why beyond the running target: not recorded).
                 3. 00000000 did not prove values were missing from memory (exact check: not recorded).
                 4. Map file confirmed a and b were in the discarded sections.

**Localisation**     Map file: both a and b discarded. The earlier 0x20000000 reading was void
                 because a lives there and was not in the binary (from session record).

**Root cause**       Nothing in main() referenced a and b, so the linker's garbage collection
                 (--gc-sections) discarded them. Separately, the target was running, not halted.

**Fix**              Added volatile int ra = a; volatile int rb = b; inside main(). Clean, rebuild,
                 debug: the map then listed both, and Expressions showed a = 5, b = 0.

**Cost**             About 2 h wall-clock, includes LED steps 5-6 (11:20-12:05, 19:45-20:56).

**Prevention**       When a symbol is missing from Expressions, check the map file first, then
                 whether the target is halted. Keep test globals referenced from code (volatile
                 read) so --gc-sections cannot drop them.