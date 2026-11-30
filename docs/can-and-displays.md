# CAN bus & display reference

[← Docs index](README.md)

For developers and the curious. Deep dive by the maintainer: [Programming for Opel/Vauxhall displays (wiki)](https://github.com/PNKP237/EHU32/wiki/Programming-for-Opel-Vauxhall-displays-and-general-GM-CAN%E2%80%90bus-quirks). Message database: [JJToB/Car-CAN-Message-DB](https://github.com/JJToB/Car-CAN-Message-DB).

---

## Buses in these cars

| Bus | Speed | OBD pins | Used by EHU32 |
|---|---|---|---|
| **MS-CAN** (comfort/infotainment) | **95.2 kbit/s** | **3 / 11** | ✅ yes |
| HS-CAN (powertrain) | 500 kbit/s | 6 / 14 | no – ESP32 has one CAN controller |
| LS/SW-CAN (single wire) | 33.3 kbit/s | 1 | no – needs a single-wire transceiver |

DPF load, injection, fuel level etc. are **not** on MS-CAN. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1), [#3](https://github.com/PNKP237/EHU32/issues/3))

## IDs used by the firmware (`src/config.h`)

| ID | Direction | Meaning |
|---|---|---|
| `0x201` | RX/TX | radio panel buttons / scroll simulation |
| `0x206` | RX/TX | steering-wheel controls (play/pause = `0x81`) |
| `0x208` | RX/TX | climate panel knob (AC macro) |
| `0x246` → `0x546` | TX → RX | display measurement blocks (coolant `0x0B`, speed `0x0E`, voltage `0x13`) |
| `0x248` → `0x548` | TX → RX | ECC measurement blocks (voltage, coolant, RPM, speed) |
| `0x6C1` | RX/TX | radio → display text (ISO 15765-2) |
| `0x2C1` | RX/TX | flow control from display (used to block radio text) |
| `0x501` | RX | radio power state (`data[3]==0x18` → shutting down) |
| `0x6C7` | RX | UHP (factory hands-free) present |
| `0x6C8` | RX | ECC present |

Battery voltage from the display without ECC: request `246 # 03 AA 01 13`, answer on `0x546`, **byte 6 / 10 = volts** (display reads ~0.5 V low). 🟡 ([#5](https://github.com/PNKP237/EHU32/issues/5))

## Display facts

| Display | Lines | Notes |
|---|---|---|
| CID (colour) | 3 | widest |
| GID 3-line | 3 | tabbed variant exists when UHP is configured |
| GID 1-line | 1 | only the middle field (`0x10`) is shown |
| BID | 1 | short line; BID builds in [#15](https://github.com/PNKP237/EHU32/issues/15) |
| TID | 1 | short line |

- Text is **UTF-16BE**. An unsupported character stops the rest of **that field** from showing; other fields are unaffected. ✅ (wiki)
- Supported characters vary between display firmware versions (e.g. 2006 Vectra GID: no ő/ű). ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1))
- Cyrillic needs transliteration – implemented in the [WinD52 fork](https://github.com/WinD52/EHU32), maintainer intends to backport. 🟡/✅ ([#23](https://github.com/PNKP237/EHU32/issues/23))
- Built-in display strings (BC menu etc.) cannot be translated without a display firmware update. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1))
- The radio re-sends its text about every 5 s; displays don't like faster updates (see speed-mode restarts). ✅ ([#15](https://github.com/PNKP237/EHU32/issues/15))

### Translating EHU32's own strings

Status strings live in `src/A2DP.ino` and `src/CAN.ino` (search for the literal text, e.g. `"Bluetooth connected"`). Keep them short for BID/TID and stick to characters your display renders.
