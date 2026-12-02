# Community knowledge base (issue digest)

[← Docs index](README.md)

Condensed from the upstream issue tracker [PNKP237/EHU32](https://github.com/PNKP237/EHU32/issues) and wiki, **state: end of November 2026**. Topic pages ([wiring](wiring.md), [power](power-supply.md), [radios](radios/README.md), [troubleshooting](troubleshooting.md)) already contain the actionable parts – this page is the index back to the sources.

**Coverage, honestly:** long threads are paginated on GitHub. Not every comment could be read:
#1 (~270 comments): ~180 read, gap 8 Apr 2024 – 24 Mar 2025 not reachable (also on a second pass) · #3: read completely from a saved copy of the page (107 comments incl. Feb–Oct 2025) · #15 and #16: read completely (second pass, Dec 2026). All other issues read completely.

---

## Issue index

| # | Topic | Key takeaway |
|---|---|---|
| [1](https://github.com/PNKP237/EHU32/issues/1) | Hungarian translation (became the general thread) | OBD 3/11; supply caps (100 nF + 220–1000 µF); 7805 TO-220 (78L05 too weak, ESP32 ~180 mA); no more than 5 V; char support limits; button 9 behaviour; core 2.0.17 |
| [3](https://github.com/PNKP237/EHU32/issues/3) | No-ECC cars, CD40USB | **Maintainer's CD30MP3 install**: 7805 (470 µF+100 nF in / 1000 µF+100 nF out / 220 µF at PCM), CAN on TJA1041 legs, AUX vias; don't use CD40 USB port; CD40 uses TJA1043A |
| [4](https://github.com/PNKP237/EHU32/issues/4) | Core dump msg | Wrong bus: OBD 6/14 is HS-CAN |
| [5](https://github.com/PNKP237/EHU32/issues/5) | Voltage from display | `246#03 AA 01 13` → `0x546` byte 6 / 10 |
| [6](https://github.com/PNKP237/EHU32/issues/6) | Stuttering audio | BoyaMicro WROOM-32E clones; WeAct D0WD v3 recommended; absolute volume |
| [7](https://github.com/PNKP237/EHU32/issues/7) | Vectra C climate menu | AC macro needs ≥ 0.4 s hold (0.9.5) |
| [8](https://github.com/PNKP237/EHU32/issues/8) | BT range | module quality + antenna outside the cage |
| [12](https://github.com/PNKP237/EHU32/issues/12) | Long titles | no scrolling planned |
| [13](https://github.com/PNKP237/EHU32/issues/13) | Aftermarket radio | not possible |
| [15](https://github.com/PNKP237/EHU32/issues/15) | BID (CD30MP3) | BID builds, audio-menu workaround (hold 9), speed-mode restarts, ◀ ▶ track control (hold ≥ 0.4 s), 4-way button invisible on CAN, one OTA failure at ~70 % |
| [16](https://github.com/PNKP237/EHU32/issues/16) | DVD90 Navi | = CD70 (users installed it the same way); H3L open; SCK pad; headphones can damage DAC; 3D-printed enclosure |
| [17](https://github.com/PNKP237/EHU32/issues/17) | Microphone | no HFP in this firmware |
| [18](https://github.com/PNKP237/EHU32/issues/18) | Auto-reconnect | forget device, hold 9, re-pair; else erase flash |
| [19](https://github.com/PNKP237/EHU32/issues/19) | CDC40 Opera | DAB emulation frames; works on Blaupunkt in unreleased code; Delphi too quiet |
| [20](https://github.com/PNKP237/EHU32/issues/20) | CD30MP3 2009 boot loop | fake SN65HVD230 → MCP2551 fixed it |
| [21](https://github.com/PNKP237/EHU32/issues/21) | Track buttons / clipping | reversed buttons build; disable absolute volume; phone ~50 % |
| [22](https://github.com/PNKP237/EHU32/issues/22) | Parts & radio power | no ESP32-S3; 8 V radio rail easiest; ≥ 470 µF around a 7805; Adafruit PCM5102 has no jumpers |
| [23](https://github.com/PNKP237/EHU32/issues/23) | Cyrillic | transliteration + −6 dB clipping fix in WinD52 fork; maintainer's ESP-IDF rewrite (AAC, web config) announced |
| [24](https://github.com/PNKP237/EHU32/issues/24) | Corsa D not working | unresolved (clone ESP32 suspected by reporter) |
| [25](https://github.com/PNKP237/EHU32/issues/25) | Astra J | not supported |
| [26](https://github.com/PNKP237/EHU32/issues/26) | DVD100 | AUX detection fix build; OBD pin 16 permanent; ground-loop tricks |
| [27](https://github.com/PNKP237/EHU32/issues/27) | CD40USB + CID | CD40 AUX-detection test build |
| [28](https://github.com/PNKP237/EHU32/issues/28) | BT name, web UI | web settings in next upstream release |
| [29](https://github.com/PNKP237/EHU32/issues/29) | TID icons | open research |

## Where the project is heading (announced, not in this repo)

- Maintainer is rewriting EHU32 in **pure ESP-IDF** with SBC + **AAC**, a **web UI** for settings/OTA, configurable AUX detection per radio, CDC40 DAB emulation, auto-pause in reverse, custom BT name. ✅ ([#23](https://github.com/PNKP237/EHU32/issues/23#issuecomment-5474648704), [#28](https://github.com/PNKP237/EHU32/issues/28))
- HFP (calls) planned on a **second ESP32** talking UART. ✅ ([#23](https://github.com/PNKP237/EHU32/issues/23))

## Notable forks

| Fork | What it adds |
|---|---|
| [WinD52/EHU32](https://github.com/WinD52/EHU32) | PlatformIO + Arduino core 3.x, −6 dB output calibration (anti-clipping), Cyrillic transliteration, CAN fixes (multi-packet terminator, false bus-off) 🟡 |
| [alexbilevskiy/EHU32 `esphome_integration`](https://github.com/alexbilevskiy/EHU32/tree/esphome_integration) | separate BT module with aptX (based on v0.9.3) 🟡 |
