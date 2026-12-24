# Changelog

## 0.7.0 — 2026-12-24

VRN firmware 0.7.0 (Vitalnode C5, C6 board, VRN2 S3) — **unified Rust `vrdev` device drivers on ESP32-C5 and ESP32-C6** (linked as a `#![no_std]` + `alloc` RISC-V static library into pure ESP-IDF v5.5.5), sharing the exact same single-source driver codebase as Vital Recorder and Linux VRN.

Highlights:
- **ESP32-C5 (78 device types, 100 % Rust `vrdev`):** Full Vital Recorder medical device driver catalog (excluding Demo, USB-only, and BLE-only drivers) — Philips `Intellivue`/`VueLink`, GE `Solar8000`/`Dashx000`/`Dash2500`/`Bx50`/`B1x5M`/`Canvas`/`Coro`/`Datex-Ohmeda`, Dräger `Medibus`/`Primus`/`Fabius`/`MedibusX`/`Infinity`, Fresenius `Link+`/`Agilia`/`Orchestra`, Nihon Kohden `BSM`/`PVM`/`NealTime`/`EGA`/`ORF`/`ADT`, Mindray, BBraun `SpaceCom`/`HL7`, Hamilton, Maquet `Flow-i`/`Servo-i`/`Servo-u`, Edwards `Hemosphere`/`Vigilance`/`EV1000`/`ClearSight`/`Vigileo`, Masimo `Root`/`Radical7`, Medtronic `BIS`/`A2000`/`VISTA`/`Invos`, `PulsioFlex`, `CardioQ`, `LiDCO`, `TOFScan`, `Tofcuff`, `TwitchView`, `ANIMonitor`, `Conox`, `Sentec SDM`, `FMS`, `Daiwha`, `Pion`, `SNUADC`, and more. App image: 1,589 KB / 3,264 KB (48.7 %).
- **ESP32-C6 (50 device types, 100 % Rust `vrdev`):** Core RS-232 medical device suite (`Intellivue`/`VueLink`, `Coro`, `Link+`/`Agilia`/`Orchestra`, `Medibus`/`Primus`/`Fabius`/`MedibusX`, `Datex-Ohmeda`, `Bx50`/`B1x5M`/`Canvas`, `Solar8000`/`Dashx000`/`Dash2500`, `BSM`/`PVM`, `Hamilton`, `Flow-i`/`Servo-i`/`Servo-u`, `BIS`/`A2000`/`VISTA`, `Invos`, `Root`/`Radical7`, `Hemosphere`/`Vigilance`/`EV1000`/`ClearSight`/`Vigileo`, `PulsioFlex`, `CardioQ`, `LiDCO`, `TOFScan`/`Tofcuff`/`TwitchView`, `ANIMonitor`/`ANIMonitor2`, `Conox`, `FMS`, `Daiwha`, `SpaceCom`, `Pion`, `SDM`, `SNUADC`/`SNUADCM`). App image: 1,344 KB / 1,920 KB (70.0 %).
- **ESP32-S3 / VRN2 (C++ `Intellivue`-only):** Lean C++ IntelliVue firmware (908 KB / 3,264 KB, 27.8 %).
- **Lazy track creation (`StaticTrk`):** Static track catalogs live in Flash (`.rodata`) and materialize only on the first received record — cutting live internal RAM usage by an additional +37–47 KB on C5/C6 vs. 0.6.0.
- **Full Vital waveform format support:** All 8 Vital waveform storage formats (`FMT_FLOAT`..`FMT_DWORD`), dynamic `trk_update`, `monval`-based patient-connected detection, and uniform serial link telemetry.

VRN server: 0.6.0 (Rust, unchanged, attached).

Images: `-full.bin` for first install over USB (erases settings), `-app.bin` (+ `.sig`) for `vrn_tool.py flash --app` or signed OTA (`ota.version: "VRNIV 0.7.0"`).

## 0.7.0 — 2026-12-24

VRN firmware 0.7.0 (Vitalnode C5, C6 board, VRN2 S3) — **unified Rust  device drivers on ESP32-C5 and ESP32-C6** (linked as a  +  RISC-V static library into pure ESP-IDF v5.5.5), sharing the exact same single-source driver codebase as Vital Recorder and Linux VRN.

Highlights:
- **ESP32-C5 (78 device types, 100 % Rust ):** Full Vital Recorder medical device driver catalog (excluding Demo, USB-only, and BLE-only drivers) — Philips /, GE ///////, Dräger ////, Fresenius //, Nihon Kohden /////, Mindray, BBraun /, Hamilton, Maquet //, Edwards ////, Masimo /, Medtronic ///, , , , , , , , , , , , , , and more. App image: 1,589 KB / 3,264 KB (48.7 %).
- **ESP32-C6 (50 device types, 100 % Rust ):** Core RS-232 medical device suite (/, , //, ///, , //, //, /, , //, //, , /, ////, , , , //, /, , , , , , , /). App image: 1,344 KB / 1,920 KB (70.0 %).
- **ESP32-S3 / VRN2 (C++ -only):** Lean C++ IntelliVue firmware (908 KB / 3,264 KB, 27.8 %).
- **Lazy track creation ():** Static track catalogs live in Flash () and materialize only on the first received record — cutting live internal RAM usage by an additional +37–47 KB on C5/C6 vs. 0.6.0.
- **Full Vital waveform format support:** All 8 Vital waveform storage formats (..), dynamic , -based patient-connected detection, and uniform serial link telemetry.

VRN server: 0.6.0 (Rust, unchanged, attached).

Images:  for first install over USB (erases settings),  (+ ) for  or signed OTA ().

## 0.6.0 — 2026-12-21

VRN firmware 0.6.0 (Vitalnode C5, C6 board, VRN2 S3) — **pure ESP-IDF v5.5.5** firmware (Arduino-ESP32 and `TFT_eSPI` removed) combined with the new **Link+** and **Coro** device drivers. Verified across 65+ live hospital beds before release. 100 % compatible with existing 0.5.x NVS settings, partition tables, and signed OTA updates/rollback.

New device types (set the bed's device **type** on VitalServer, port = VRN MAC):
- **`Link+`** — Fresenius Kabi Link+ rack (up to 8 Agilia syringe pumps) on the Link+ RS-232 port (115200 8N1). Tracks match Vital Recorder's Link+ (`PUMP1..8_*`, patient info). Only active tracks are created.
- **`Coro`** — GE Corometrics fetal monitor (9600 8N1): `FETAL_HR` (`HR1`, `HR2`), `UACT`, `FMOV`, `MARK`, maternal `SPO2`, `PR`, and `NIBP`.

Pure ESP-IDF v5.5.5 memory & image improvements (vs. 0.5.5 Arduino-ESP32):
- **C6 (no PSRAM):** app image 988 KB (-292 KB, 51 % of 1.9 MB OTA slot); ~+90–110 KB more free internal RAM.
- **S3 / VRN2 (no PSRAM):** app image 916 KB (-279 KB); native lightweight SPI GC9A01 display driver replaces `TFT_eSPI`; ~+70–125 KB more free internal RAM (eliminating sub-1 KB min-heap pressure on busy units).
- **C5 (8 MB PSRAM):** app image 1,047 KB (-297 KB); ~+30–100 KB more free internal RAM; task stacks sized safely for ROM `tdefl`.
- **TLS & networking:** mbedTLS client-only with dynamic/asymmetric buffers (16 KB in / 4 KB out), IPv4-only STA stack, Wi-Fi/lwIP/FreeRTOS hot paths placed in flash, and periodic 2.4 GHz Wi-Fi AP scan when idle.
- **WebSocket:** half-written frames now close and reconnect cleanly instead of leaving a broken stream.

VRN server: 0.6.0 (Rust, unchanged, attached).

Images: `-full.bin` for first install over USB (erases settings), `-app.bin` (+ `.sig`) for `vrn_tool.py flash --app` or signed OTA (`ota.version: "VRNIV 0.6.0"`).

## 0.5.6-dev9r-idf — 2026-12-21 (pre-release)

**Pre-release.** Pure ESP-IDF v5.5.5 port of VRN firmware 0.5.6-dev9r (Vitalnode C5, C6 board, VRN2 S3) — Arduino-ESP32 and `TFT_eSPI` removed, with direct `sdkconfig` tuning for lower RAM and flash usage. All drivers (`Intellivue`, `Coro`, `Link+`), NVS settings, partition tables, and signed OTA rollback are 100 % compatible with existing 0.5.x installations.

Memory and image size vs. 0.5.6-dev9r (Arduino-ESP32):
- **C6 (no PSRAM):** app image 988 KB (-277 KB, 51 % of 1.9 MB OTA slot); static RAM -42 KB; live field trial (BLE on): free internal heap 103 → **191 KB (+88 KB)**, min heap 74 → **183 KB (+109 KB)**.
- **S3 / VRN2 (no PSRAM):** app image 916 KB (-265 KB); lightweight native SPI GC9A01 driver replaces `TFT_eSPI`; static RAM -34 KB; live field trial (BLE on): free internal heap 87 → **155 KB (+68 KB)**, min heap 57 → **130 KB (+73 KB)**.
- **C5 (8 MB PSRAM):** app image 1,047 KB (-281 KB); static RAM -35 KB; live field trial: free internal heap 141 → **172 KB (+31 KB)**, min heap 58 → **155 KB (+97 KB)**.
- TLS (`wss://`): mbedTLS client-only with dynamic and asymmetric record buffers (16 KB in / 4 KB out); Wi-Fi/lwIP/FreeRTOS hot paths moved out of IRAM to flash; IPv4-only STA stack.

VRN server: unchanged (0.6.0, attached again).

Images: `-full.bin` for a first install over USB (erases settings), `-app.bin` (+ `.sig`) for `vrn_tool.py flash --app` or over-the-air updates (`ota.version: "VRNIV 0.5.6-dev9r-idf"`).

## 0.5.6-dev9r — 2026-12-21 (pre-release)

**Pre-release.** VRN firmware 0.5.6-dev9r (Vitalnode C5, C6 board, VRN2 S3). Not yet tested against a real Link+ or Corometrics in this exact build: use it on a test bed first.

New device types (set the bed's device **type** on VitalServer as below, port = the VRN's MAC as before):
- **`Link+`** — Fresenius Kabi Link+ rack with up to 8 Agilia syringe pumps, on the Link+ **RS-232 port** (3-pin circular connector, Fresenius RS-232 cable), 115200 8N1, no flow control, no options. Tracks as Vital Recorder's Link+: PUMP1..8_DRUG, _RATE, _RATE_UNIT, _VOL, _PRES, _CONC, _CONC_UNIT, _REMAIN, _MODE, _CP, _CE, _CT, _CT_UNIT and the patient (AGE, SEX, WEIGHT, HEIGHT); pump n = rack slot n. A track appears once it has data. The VRN opens the session, sends a NOP every 30 s and reopens after 60 s of silence. The parser is a port of Vital Recorder's and gives identical records on VR's replay tests (24 synthetic captures, 200 corrupted ones).
  - Wiring: the VRN's RS-232 cable is straight for a PC (DTE) port. If the VRN status shows `rx` 0 with the rack on, the Tx/Rx lines need crossing (null-modem adapter).
  - The Link+ USB port is not supported: these boards have no USB host.
  - Recording: with CUT_FILE on, a bed whose only device is a Link+ never starts a file (no HR or SpO2), as in Vital Recorder. Put the Link+ in the same bed as the monitor, or turn CUT_FILE off for that bed.
- **`Coro`** — GE Corometrics fetal monitor, 9600 8N1: FETAL_HR (HR1, HR2), UACT, FMOV, MARK and the mother's SpO2, PR and NIBP.

Other changes since 0.5.5:
- Only the configured driver is created; the others cost flash only.
- S3/C6: about 40 KB more free RAM (IntelliVue parameter names read from flash).
- Wi-Fi access-point scan for bed placement, at boot and every 30 min without a patient (2.4 GHz only), sent to the server. VRN server 0.6.0 ignores it.
- WebSocket: a message that fails half-way now closes the link instead of leaving a broken stream.

VRN server: unchanged (0.6.0, attached again). It passes the device type through, so `Link+` and `Coro` work with it.

Images: `-full.bin` for a first install over USB (erases settings), `-app.bin` (+ `.sig`) for `vrn_tool.py flash --app` or over-the-air updates (`ota.version: "VRNIV 0.5.6-dev9r"`).

## 0.5.5 — 2026-11-26

VRN firmware 0.5.5 (Vitalnode C5, C6 board, VRN2 S3)
- SERVO ventilator with NAVA and airway volume (via the IntelliVue): new wave tracks **EDI_WAV**
  (uV) and **VOL_WAV** (mL), 125 Hz. The monitor reports a different scale per bed and setting, so
  the VRN converts with the scale it reports and records the values as float, like Vital Recorder.
  `wavs=` accepts `EDI`.
- New numerics CPAP_CMH2O and HFV_TV.

VRN server: unchanged (0.6.0, attached again).

## 0.5.4 — 2026-11-26

VRN firmware 0.5.4 (Vitalnode C5, C6 board, VRN2 S3)
- **IntelliVue awRR** (respiration rate from CO2) is recorded as its own track **AWAY_RR**. Up to
  0.5.3 it went into **RR** together with the impedance respiration rate, so a monitor measuring
  both had two values alternating in one RR track. RR is now the impedance rate only.
- SERVO ventilator with NAVA (via the IntelliVue): Edi min/max as EDI_MIN / EDI_MAX (uV).

VRN server: unchanged (0.6.0, attached again).

## 0.5.3 — 2026-11-25

VRN firmware 0.5.3 (Vitalnode C5, **new: C6 board**, VRN2 S3)
- **C6 board** (Seeed XIAO ESP32-C6): `vrn-c6-*` images, see README. 2.4 GHz only, 96 KB backlog
  (no PSRAM), external antenna. Tested on the bench (Wi-Fi, server session, settings);
  first monitor tests follow.
- `vrn_tool.py flash` reads the chip and picks the matching newest image from a folder; an image
  for another chip is refused.
- **VRN2 (S3): frames are compressed** (small built-in zlib): about twice the backlog in the same
  RAM (~1-2 min instead of under a minute) and half the bytes on the network.
- Wi-Fi: on a weak link the VRN keeps the unacknowledged data in flight bounded and pauses while
  memory is low, instead of running out of memory; the Wi-Fi watch escalates (full Wi-Fi restart
  every third retry, reboot if never joined within ~4 minutes). 2.4 GHz-only chips (S3, C6) no
  longer log "5G is not supported".
- Status LED off by default after the power-up sequence (`--led 1` or the bed's VR settings turn it
  on), dimmable; reset reason and monitor-link counters in the periodic status.
- Groundwork for the next VRN server (ignored by 0.6.0): signed remote network settings with a
  trial and automatic revert, link diagnostics, the monitor's patient id when the server asks.

VRN server: unchanged (0.6.0, attached again).

## 0.5.2 — 2026-11-17

VRN firmware 0.5.2 (Vitalnode C5 and VRN2 S3)
- **No more 2 s wave gap every hour.** PACU IntelliVues' clocks run about 0.04 % slow against the
  server time; firmware up to 0.5.1 corrected that with a 2 s jump roughly every 75 minutes. 0.5.2
  follows the drift in 1 ms steps instead.
- **Frames every 250 ms** instead of every second: data reach the server and the web monitor
  sooner and more evenly (the web monitor's wave panes no longer blink when a second arrived empty).
- **Debug capture** (`debug=1` on the bed's device, see README) - frames to the VRN server.
- OTA `force` (see README); the console never blocks the monitor link when a USB host stops reading
  (0.5.1).

VRN server 0.6.0 - **rewritten in Rust**
- Drop-in replacement for 0.5.x: same command line, `vrnserver.yaml`, data folder, state files,
  .vital files and protocol (a 0.5.x data folder is taken over as is). Measured with 100 simulated
  beds: about a quarter of the memory of 0.5.x at the same CPU.
- Web monitor: waves are held back ~0.6-1.5 s (by each bed's arrival rhythm) so every 1 s update has
  wave; files are not affected.
- `ota.force`; debug capture storage (`data/debug/`); `-check` validates the yaml and the group
  confs without starting.


## 0.5.0 — 2026-11-16

VRN firmware 0.5.0 — **first version with over-the-air updates** (Vitalnode C5 and VRN2 S3)
- The VRN server can install new firmware remotely (README: "Over-the-air firmware updates").
  Only images with the release signature are accepted; no update while a patient is connected;
  a new image that does not reach the server within 5 minutes is rolled back automatically.
  Field-tested on a C5 and a VRN2 unit at a PACU (download + check ~6 s).
- The first monitor association after a restart waits until the time from the server arrives, so
  the first data are never recorded with a wrong clock.
- Console `rawdump 1|0` (diagnosis): copies the monitor's MIB frames to the USB console for a debug
  host. Patient demographics are not copied. Off by default; nothing extra goes over the network.

VRN server 0.5.0
- `vrcodes` and the new `ota` section in `vrnserver.yaml` apply when the file is saved — adding a
  group no longer restarts (and reconnects) every VRN. Other settings still need a restart.
- OTA: offers the configured signed images (`/fw/` serves only those files) and logs the VRN's
  report.
- `/status`: per-bed wave interruption statistics; board, OTA state.
- The web monitor no longer shows a number that stopped arriving: the last value is re-sent for
  10 s only.
- A state file save that fails (Windows file lock) is retried instead of closing the VRN's session.

vrn_tool.py
- `flash --app` also resets the OTA boot selection, so a USB update takes effect on a unit that was
  updated over the air before.

## 0.4.6 — 2026-11-16

VRN firmware 0.4.6
- **VRN2 hardware** (LilyGo T-QT Pro ESP32-S3) is supported: `vrn-s3-0.4.6-*.bin`. It has no PSRAM,
  so it sends uncompressed frames and keeps a small backlog (see README). Status is shown on its
  screen. Tested on a PACU IntelliVue against the intranet VitalServer.
- `status` shows the Wi-Fi power-save state (`ps=`); new console setting `ax` (0 = no Wi-Fi 6),
  for diagnosis only.

vrn_tool.py
- `flash` detects the chip, so it works for both the Vitalnode (C5) and VRN2 (S3) images.

VRN server: unchanged (0.4.5).

Field note: a VRN given a hospital MAC/IP slot whose original device is still on the network
connects and then drops every few seconds (two stations with one MAC). Check that a slot is free
(e.g. arping from a node on the same Wi-Fi with the VRN switched off) before using it.

## 0.4.5 — 2026-11-15

VRN firmware 0.4.5
- `tls_verify` setting (`vrn_tool.py setup --tls_verify 0`): connect to a `wss://` server without
  checking its certificate. Default 1 (checked). `--ca` remains the safer way for a private CA.

VRN server
- `tls_verify: false` in the short config: accept a private certificate of VitalServer or the
  upload server (default: checked).

vrn_tool.py
- `--tls_verify`; `setup` waits for each reply (a busy VRN could answer late, shown as "no reply").

## 0.4.4 — 2026-11-15

VRN server
- Fix: bed edits from the web monitor's device form were ignored (VitalServer sends them as a
  JSON string). Verified on vitaldb.net: form edit and Advanced Settings edit both apply live.
- Device types saved by Vital Recorder as `Philips : Intellivue` are sent to the VRN as
  `Intellivue`.
- No log line for VitalServer's per-reply `dt` command.

VRN firmware: unchanged (0.4.2).

## 0.4.3 — 2026-11-15

VRN server
- A bed device's port may be the VRN's MAC alone (`10bda3c85168`, `10:bd:a3:c8:51:68`,
  `10-BD-A3-C8-51-68`) as well as `4300@<MAC>`.

VRN firmware: unchanged (0.4.2).

## 0.4.2 — 2026-11-15

Setup is now three steps: register the VRN's MAC on the VitalServer web monitor
(device port `4300@<MAC>`), give the server `vitalserver` + `vrcodes`, and give the VRN
Wi-Fi + server URL.

VRN firmware
- Identity is the MAC; no device token.
- Device type and options come only from the VRN server (set on the web); USB keeps network
  settings only (`dev`, `wavs`, `token`, `ntp`, `dgmt` removed).
- Time comes from the VRN server (no NTP on the device); records are re-stamped after the first
  sync, and the monitor-time anchor is guarded against stale replies.
- Waits for its config before acquiring; one image for all device types.

VRN server
- Short configuration: `vitalserver:` and `vrcodes:`; each vrcode's beds are read from
  VitalServer and web edits apply live (local copy used when VitalServer is unreachable).
- Listens on 4300 by default (`listen:` accepts a bare port). Device ports `4300@<MAC>` in any MAC
  notation; a different port number is warned about in `/status`.
- Serves time and device config to the VRNs; MAC conflicts close both sessions for 60 s.
- One `.vital` file per patient (Vital Recorder cutting rules); upload like Vital Recorder
  (not yet verified against vitaldb.net — `upload: off` keeps files).
- Fixes: deadlock with the web relay, crash repair on Windows, resend after a server restart.


## 0.3.1 — 2026-11-14

First public release.

VRN firmware (Vitalnode / XIAO ESP32-C5)
- Philips IntelliVue MIB/RS-232 client on the node (association, numerics, waves, alarms).
- Streams full-resolution `.vital` packets to the VRN server; sequence numbers with server
  acknowledgement and a 4 MB resend buffer (no data lost on Wi-Fi drops while powered).
- No listening network ports; settings only over USB; per-device token.
- NTP (`auto` discovery), static IP, MAC override, hidden SSID, 2.4/5 GHz with 20 MHz channels,
  private CA certificates.

VRN server
- Token authentication, strict frame validation, fsync-then-acknowledge.
- Per-bed `.vital` recording with patient-connection file cutting (Vital Recorder rules),
  crash repair.
- Live relay to the VitalDB web monitor (Vital Recorder compatible JSON).
- Optional upload of finished files; `/status` endpoint.
