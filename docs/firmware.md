# Firmware – build, flash, update, reset

[← Docs index](README.md)

**Confidence legend:** ✅ maintainer / verified by us · 🟡 community · ⚠️ our note.

---

## Option 1: flash a release binary (no IDE)

Upstream publishes ready binaries with a `ProgramESP32.bat` (esptool) on the [Releases page](https://github.com/PNKP237/EHU32/releases). ✅

- If esptool reports a chip-ID error, re-extract the zip and retry. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1))
- Newer scripts are two-stage (erase + flash): hold **BOOT** when asked, twice. ✅ ([#18](https://github.com/PNKP237/EHU32/issues/18#issuecomment-3666486019))
- Linux/macOS: the same with `esptool.py` (`erase_flash`, then `write_flash` with the offsets from the `.bat`).

⚠️ The **release binaries are upstream builds** – they use the SSID `EHU32-OTA`, not the per-device SSID of this fork (see [OTA](#ota-update)).

---

## Option 2: build from source

### Versions

| Component | Version |
|---|---|
| ESP32 Arduino core | **2.0.17** – newer cores make CAN unstable ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3106023655)). **Not 3.x.** |
| ESP32-A2DP | 1.8.7 |
| arduino-audio-tools | 1.1.1 |
| Board | **ESP32 Dev Module** (classic ESP32 only) |

### Tools menu

| Setting | Value |
|---|---|
| Partition Scheme | **Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)** |
| Events Run On | Core 0 |
| Arduino Runs On | Core 1 |
| Core Debug Level | None |

Measured by us with arduino-cli and the exact versions above: the sketch is **1 800 297 bytes = 91 %** of the Minimal-SPIFFS app partition (default 1.2 MB partition → "Sketch too big"). ✅

### About the `sdkconfig` edit in the README

The upstream README asks you to edit `…/esp32/<version>/tools/sdk/esp32/sdkconfig` (`CONFIG_TWAI_ISR_IN_IRAM=y`, `CONFIG_TWAI_ERRATA_FIX_TX_INTR_LOST=n`).

**We tested this and it has no effect on the build with Arduino core 2.0.17:** ✅ (verified)

- `platform.txt` never references that file; the compiler uses the pre-generated `sdkconfig.h` instead.
- The TWAI driver is **precompiled** in `libdriver.a`; its ISR sits in flash (`.text`), not IRAM.
- Building the same sketch with and without the edit produces a **byte-identical `.bin`** (md5 equal).

So: doing the edit doesn't hurt, skipping it changes nothing. Real effect would require rebuilding the ESP-IDF libraries (e.g. with `esp32-arduino-lib-builder` or a pure ESP-IDF/PlatformIO build). Whether the maintainer's release binaries were built that way is unknown. ⚠️

### Debug output

Uncomment `#define DEBUG` in `src/EHU32.ino` → serial log at **921600 baud** (`DEBUG_SERIAL(921600)` in `setup()`).

---

## First boot

1. Radio on (ignition not required), display running.
2. EHU32 needs ~**30–40 s** to probe display/modules and save the result. Don't press buttons. ✅
3. "Bluetooth on / Waiting for connection..." → pair `EHU32`.

Bluetooth only starts once EHU32 sees the radio talking to the display on CAN. No CAN → no Bluetooth device. ✅

---

## Radio buttons (from `src/CAN.ino`)

| Hold | Action |
|---|---|
| **1** ≥ 0.5 s | audio metadata mode (default) |
| **2** ≥ 0.5 s | vehicle data: speed/RPM, coolant, voltage |
| **3** ≥ 0.5 s | single-line coolant (for 1-line displays) |
| **8** ≥ 1 s | start OTA Wi-Fi hotspot |
| **8** ≥ 5 s (in OTA) | leave OTA → restart |
| **9** ≥ 0.5 s | stop writing to the display |
| **9** ≥ 5 s | **factory reset** (clears settings, restart, re-learn on next boot) |
| AC knob ≥ ~0.4 s | AC compressor toggle macro (cars with ECC) |

---

## OTA update

1. Hold **8** for ≥ 1 s.
2. Join the hotspot:
   - **this fork:** SSID `EHU32-XXXX` (last two bytes of the MAC), password `ehu32updater` – the display shows both.
   - **upstream release binaries:** SSID `EHU32-OTA`, password `ehu32updater`.
3. Arduino IDE → Tools → Port → network port → Upload. This fork also sets the **OTA password** (same as Wi-Fi), the IDE will ask for it.
4. No upload within 10 min → automatic restart.

⚠️ The password is public and hard-coded. The unique SSID is the useful part; the "second password layer" only keeps out people who haven't read the source.

---

## Reset / re-pairing problems

| Symptom | Fix |
|---|---|
| Phone doesn't auto-reconnect | Remove EHU32 on the phone, hold **9** for ~10 s, pair again. Still broken → reflash with **full erase**. ✅ ([#18](https://github.com/PNKP237/EHU32/issues/18)) |
| Strange behaviour after moving EHU32 to another car | v0.9.4+ saves the learned display IDs – factory reset (hold 9) or erase flash. ✅ ([#20](https://github.com/PNKP237/EHU32/issues/20)) |
| "Core dump data check failed" in the log | normal if the board never crashed. ✅ ([#4](https://github.com/PNKP237/EHU32/issues/4)) |
