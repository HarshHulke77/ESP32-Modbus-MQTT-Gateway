# ESP32-Modbus-MQTT-Gateway

P4: Modbus RTU master gateway on ESP32 + MAX485. Polls a Modbus RTU slave over RS-485 and publishes each reading to an MQTT broker at QoS 1. If the broker or WiFi is unreachable, readings are buffered in flash and sent in order on reconnect.

Status (2026-12-19): firmware and fault tests done (2026-10-28); bench rig rebuilt and re-tested 2026-12-09 (logged 10-minute run below). Custom PCB: RS-485 schematic, part placement and a provisional board outline done in KiCad (KiCad project and 1:1 print PDF in `hardware/`); DRC baseline run with 0 violations, 13 unconnected (nothing routed yet); routed in KiCad, DRC clean against JLCPCB’s published 2-layer rules, Gerbers exported; not fabricated. See `STATUS.md` for the session log and `docs/bench-log.md` for problems hit and fixes.

## Architecture

```
Field device (ESP32 #2)        Gateway (ESP32)                    Laptop
Modbus RTU slave, ID 1   <-->  MAX485 -> UART2 -> poll loop  -->  Mosquitto (port 1883)
9600 8N1, register 0 = mA      CRC check, seq counter             MQTT Explorer to watch
                               LittleFS buffer + saved seq
```

The gateway runs a single poll loop, about one reading per second (1 s delay plus the Modbus round trip). It is not split into FreeRTOS tasks.

- **Poll:** read holding register 0, request `01 03 00 00 00 01 84 0A`. The reply is a signed 16-bit current in mA. A reading is accepted only if the slave ID, function code, byte count and CRC are all valid. Timeout is 30 ms.
- **Sequence number:** `seq` increments only on a good reading, so a gap in seq means lost data, not a failed poll.
- **Publish:** topic `gateway/p4/current`, payload `seq=N current=X mA`, QoS 1.
- **Store-and-forward:** if offline, the line is appended to `/buffer.txt` on LittleFS (cap 200000 bytes). On MQTT reconnect the file is flushed in order, then deleted. Lines past the cap are counted in `dropped`.
- **Reconnect:** WiFi auto-reconnect is on and WiFi sleep is off. The sketch calls `WiFi.begin()` at most once per 30 s.
- **Seq persistence:** `seq` is saved to `/seq.txt` every 10 readings, and the boot line prints `BOOT seq starts after N`. After the 2026-10-27 power cut the gateway resumed at the saved value + 10 (saved 2760, resumed 2770), skipping numbers. After a button reset on 2026-12-09 it resumed at the saved value + 1 (saved 9300, restarted at 9301), so 9301 to 9308 appear twice with different readings. A reset can therefore skip or repeat up to 10 seq numbers. Why the two runs differ is not established.

## Wiring

| Gateway pin | Connects to |
|---|---|
| GPIO26 | MAX485 RO, through a divider: 9.80 kΩ top, 14.1 kΩ to GND (a 9.72 kΩ and a 4.41 kΩ resistor in series, because I had no 15 kΩ). Measured 2.90 V at GPIO26 with RO idle high and the 5 V pin at 5.1 V, multimeter on the 20 V DC range. Also measured 2.94 to 2.96 V at GPIO26 while the gateway was polling (2026-12-09, same meter range). Replaces an earlier 10 kΩ / 22 kΩ divider that put 3.44 V (calculated) on the pin. |
| GPIO27 | MAX485 DI |
| GPIO4 | MAX485 DE and RE tied together (HIGH = transmit) |

Field device is a second ESP32 running the Project 2 slave firmware. A and B go to the MAX485 A and B terminals. Lift the DE/RE wire off GPIO4 before flashing the gateway.

## Broker setup

Mosquitto 2.1.2 on a Windows laptop, started by hand, not as a service. `p4.conf`:

```
listener 1883 0.0.0.0
allow_anonymous true
```

Anonymous access is for a private hotspot only. The `0.0.0.0` bind matters: a bare `listener 1883` here bound to localhost only, and the gateway failed with `lastError=-3`.

## Build and configure

Arduino IDE, board ESP32 Dev Module, libraries `MQTT` (arduino-mqtt) and `LittleFS`. Set `WIFI_SSID`, `WIFI_PASS` and `BROKER_IP` at the top of the sketch. The committed sketch uses placeholders; real credentials stay in the local copy and are never committed. The laptop IP changes if the hotspot changes, so run `ipconfig` first if MQTT will not connect.

## Results

### Happy path (2026-10-27)

QoS 1 over WiFi: the Mosquitto log shows `q1` and a PUBACK for every publish, consecutive message IDs, about 1.1 s apart. Sequence numbers in MQTT Explorer matched the serial output.

### Store-and-forward (2026-10-27)

| Test | Result |
|---|---|
| Broker stopped | seq 88 to 94 buffered, `FLUSHED 7`, next SENT 95 |
| Broker stopped (earlier run) | seq 31 to 35 buffered, `FLUSHED 5`, next SENT 36 |
| Larger flushes | 15 and 30 lines flushed |
| Power cycle | `BOOT seq starts after 450`, first reading 451 |
| Accidental power cut after seq 2762 | last save 2760, resumed at 2770, buffered 2771 to 2775, `FLUSHED 5`, SENT 2776 |

Seq 2763 to 2770 never appears. That is the intended cost of saving every 10 readings. `dropped=0` throughout.

### Fault tests (2026-10-28)

| Test | Result | Evidence |
|---|---|---|
| WiFi off 10 min | Last SENT seq 3787. Buffered seq 3788 to 4314. `FLUSHED 527`, `dropped=0`. First seq after flush 4315 (3787 + 1 + 527). No gap, no duplicate. | Screenshots of PuTTY output |
| RS-485 A wire pulled 30 s | 28 TIMEOUT, 0 BAD FRAME. Gateway resumed sending after the wire was replugged. | Counted by eye on screen, not from a saved log. Seq continuity not recorded. |
| Power cut while buffering | About 25+ readings in flash (buffered through about seq 6260). Gateway rebooted, reconnected and resumed sending, `dropped=0`. | Partial. `BOOT` line and the main `FLUSHED N` were not read, so buffer survival is indicated, not confirmed. |

### Rebuilt rig, logged run (2026-12-09)

Gateway and field device (ESP32 #2) rebuilt on the bench, 9600 8N1, slave ID 1. PuTTY log `p4_10min.txt`, counts from `find /c`.

| Item | Result |
|---|---|
| Span | seq 9301 to 9882, 582 consecutive readings, about 10.7 min at about 1.1 s spacing |
| Outcome | 578 SENT + 4 BUFFERED = 582 = 9882 - 9301 + 1, `dropped=0` |
| Errors | 0 BAD FRAME, 0 CONNECT FAIL, 1 TIMEOUT (line 431, right after the boot block, before the first reading) |
| Button reset before the run | seq 9301 to 9308 appear twice in the file (lines 401 and 433, currents 18 mA and 0 mA). See Seq persistence. |

An earlier run on the same rig, pasted from the terminal (no log file), covered seq 7919 to 8291: 373 consecutive readings, `dropped=0`, 0 TIMEOUT, 0 BAD FRAME. MQTT dropped four times in that window (`lastError=-3`), 12 readings were buffered and flushed in groups of 3, 5, 3 and 1. The cause of the drops is not known (hotspot, laptop WiFi or broker). `FLUSHED N` prints a count, not seq numbers, so this log cannot show that the broker received those 12.

## Bugs found

| Symptom | Cause | Fix |
|---|---|---|
| `sta is connecting, cannot set config` | `tryReconnect()` called `WiFi.begin()` every 5 s, restarting an attempt that took longer than 5 s | Auto-reconnect on, one restart per 30 s |
| `MQTT CONNECT FAIL lastError=-3` with laptop IP correct | Mosquitto listening on 127.0.0.1 only | `listener 1883 0.0.0.0` |
| Long run of TIMEOUT after a re-flash | Wires in wrong breadboard holes | Wiring corrected, not a code fault |
| TIMEOUT on every poll after the 2026-12-08 rebuild | MAX485 DI and DE had been shorted instead of tying DE and RE together | DE and RE tied together on GPIO4, DI on GPIO27 |
| TIMEOUT on every poll after that fix | Loose RS-485 A or B wire. The slave's debug line (`Bytes arrived on Serial2!`) was missing until it was reseated. | Wire reseated; polling resumed. Prevention: continuity-check every wire before first power-up. |

## Known limits and open questions

- Not measured: seconds from WiFi return to `FLUSHED`, and the Mosquitto `disconnected:` count during the WiFi test.
- One `PUBLISH FAIL ... lastError=-9` appeared during an early large flush after the broker fix. Cause not established; it did not recur in the 527-line flush.
- Garbage characters sometimes appear on the USB serial output, before large `FLUSHED` lines and once with no flush. Cause unknown. It has not been shown to be a firmware reset problem or ruled out as one.
- If a flush is interrupted, the sketch keeps only the unsent lines and retries from there. This path was added in `gateway_sf2` but has not been exercised, because no `FLUSH interrupted` has occurred since.
- The 200000-byte buffer cap has not been tested.
- After a button reset the sequence can repeat numbers (9301 to 9308 on 2026-12-09, different readings under the same seq). A consumer that dedupes by seq would drop one of each pair. Not fixed; a fix would trade the duplicates for a gap.
- On the rebuilt rig, with no current terminals connected, the reading sat at about -150 to -215 mA and drifted by about 50 mA over a run. This is the zero drift noted above; no mA figure from this project is accurate.
- The current reading is uncalibrated here: the zero point shifted when the power source changed (about -15 to +16 mA on 2026-10-26, then about -57 to -143 mA). The numbers are for fault-handling tests, not accurate current measurement.

## Next

Custom PCB for the gateway (KiCad), schematic checkpoint 2027-01-31.