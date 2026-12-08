# Status Log
<!-- One line per session. Absolute dates. Append, never rewrite. -->

## Log
- 2026-10-20 - Gateway-side MAX485 wired (RO via 9.9k/21k divider to GPIO26, DI to GPIO27, DE+RE to GPIO4, VCC 5 V from VIN). First power-up passed: VCC 5.00 V, junction 2.42 V idle.
- 2026-10-21 - Logic analyzer working (PulseView, fx2lafw, Zadig WinUSB on USB ID 0925 3881; fix was a different USB port). Idle-bus capture, 1 MHz, 5 s, CH1 on the junction row: flat high, no flicker, so no external bias resistors.
- 2026-10-23 - Modbus CRC-16 verified on ESP32: request 01 03 00 00 00 01 gives 84 0A. Open: send the frame over UART2 with DE control (GPIO4, uart_wait_tx_done before DE low).
2026-10-26 - P4 step 5 closed: poll gap 4.277 ms, request 8.3 ms, reply 7.3 ms, DE falls before reply. Timeout 100 -> 30 ms.

2026-10-26 - P4 timeout 100 -> 30 ms. A-wire-pull retest passed (TIMEOUT, immediate recovery, no BAD FRAME). Garbage on serial not reproduced, cause unknown. 
2026-10-26 - P4 step 6 piece 1 closed: seq counter (RAM) verified. seq continues across TIMEOUT, resets to 1 on reboot. Flash-saved seq (every 10) comes with LittleFS.
2026-10-27 - P4 step 6 piece 2 closed: WiFi + MQTT QoS 1 happy path. PUBACK on every publish, m6-m20 consecutive, ~1.1 s interval. Broker: Mosquitto installed fresh, listener 1883, p4.conf.
2026-10-27 - P4 step 6 piece 3 closed: store-and-forward verified (seq 88-94 buffered, FLUSHED 7, dropped=0). Power cycle: BOOT after 450, first seq 451, no duplicates. Zero point shifted to about -70 mA after power source change.
2026-10-28 - P4 step 7 closed. WiFi off 10 min: S=3787, buffered 3788-4314, FLUSHED 527, dropped=0, first seq 4315. RS-485 30 s pull: 28 TIMEOUT, 0 BAD FRAME, by eye. Power cut while buffering: recovered, SENT resumed at 6316, count/BOOT line not read (buffer survival indicated but unconfirmed). Garbage chars before SENT 6322, cause unknown.
2026-10-28 - P4 README rewritten (full version) and pushed. Bug journal entries 003-007 written and committed. Hotspot password rotated after the old one was found in public commit 0db07a2.
2026-10-28 - Discussion: Li-ion 3S pack and buck converter (not needed for bench gateway, relevant for PCB); village trip from 2026-11-01; JLCPCB order plan under consideration; Nucleo arrived; startup code and linker script introduced in discussion, to be taught from scratch next time.
2026-10-28 - Open: PCB order decision (due 2026-10-29), commit gateway_sf2 with placeholders, P4 resume bullet, divider values, seconds-to-flush, disconnected: count, garbage characters, lastError=-9, zero-point shift.
2026-11-19 - LinkedIn: About, skills, 3 projects with repo links and screenshots done. P4 README GPIO26 row corrected and pushed. Open: divider swap and measurement, P2 numbers, connections (5/day from 2026-11-20).
2026-11-27 - Startup code restart, piece 1 taught, same-session pass only, not gated. Exam 2026-11-28. Open: cold retest 2026-11-29, then piece 2 (.data)
2026-11-28 - Startup code piece 1 cold-gated (concept only, after one correction). Piece 2 (.data copied from flash into RAM by Reset_Handler) taught, same-session pass only. Final exam 2026-12-01. Open: cold retest of pieces 1 and 2 on 2026-11-30, then .bss.
2026-11-29 – Startup code cold retest: pieces 1 and 2 both concept-gated (piece 1 after one SP/"copied into" correction, piece 2 passed first try). Open: .bss (why int log[1000]; takes no flash) after the 2026-12-01 exam, then Reset_Handler to main(), then linker script.
2026-12-06 - Startup code piece 2 +7d re-gate PASS (gap closed: 5 sits in flash because RAM is volatile). Piece 1 page not cold, retry 2026-12-07. Piece 3 cold question open.
2026-12-06 - P2 analog chain rebuilt (10k/22k measured 9.90k/21.7k). Zero node 1.726 V on the multimeter vs ~1774 mV on the ESP32 (48 mV gap). Noise sd about 10.5 mV (4×500). Sensitivity unvalidated at 0.13 A (drift 7 mV > signal), retry at 0.5 A or more on 2026-12-07.
2026-12-06 - P2 closed on the default: noise measured (sd about 10.5 mV, 4×500), sensitivity unvalidated (load limited to 0.3 A). Resume gets the noise figure only. Open: P4 divider swap, README line, P3 whiteboard re-gate, hosting decision.
2026-12-06 - Resume (one page, P2 added) accepted. Resume interrogation scheduled 2026-12-13 (lines 1 to 5), remaining lines 2026-12-20.
2026-12-07 - P3 re-gate not passed (page written after README read). Gap closed: 6 readings arrive in a 627.6 ms stall at 10 Hz, so a 4-slot queue overflows and 10 holds. Cold retry 2026-12-09.
2026-12-07 - KiCad P4: J1/J2 pin order verified against real ESP32, all parts placed (25.4 mm and 40.64 mm spacings), 1:1 PDF exported. Open: ruler check of both spacings, print by 2026-12-20, paper plug-in test, DRC.
2026-12-07 - Startup code piece 1 cold retry PASS. Hosting NO. P3 re-gate not passed (cold retry 2026-12-09), revision notes made. KiCad P4: parts placed, ruler check of 25.4 mm and 40.64 mm spacings OK (about 0.5 mm resolution), PDF exported. Open: print by 2026-12-20, paper plug-in test, DRC, power-stage decision by 2027-01-31.
2026-12-08 - P4 README fixed and pushed (72ee925, measured 2.90 V at GPIO26). ESP32 #2 field device and its RO divider built and measured (3.0 V). Bus wired. First polling run: all TIMEOUT, cause open. Piece 3 not gated, piece 4 taught only.