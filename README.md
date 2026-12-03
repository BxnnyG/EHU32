# EHU32

ESP32-based Bluetooth audio for Opel/Vauxhall cars (Astra H, Zafira B, Corsa D, Vectra C, Signum) – shows the current track on the **factory display** and uses the **factory buttons**.

> Fork of [PNKP237/EHU32](https://github.com/PNKP237/EHU32) (firmware v0.9.5). This fork adds a rebuilt documentation set with installation photos, power-supply guidance and an issue-tracker digest, plus a unique OTA hotspot name. All firmware credit goes to the upstream author.

⚠️ **Build setting you must not miss:** Arduino IDE → Tools → Partition Scheme → **Minimal SPIFFS**. Otherwise: "Sketch too big".

---

## Features

- **Bluetooth A2DP** audio → PCM5102A I²S DAC → radio's AUX input; auto-reconnects
- **Artist / title / album** on CID, GID (1- and 3-line), BID, TID while in AUX mode
- **Steering-wheel buttons**: play/pause, next/previous
- **Live data** (hold radio button **2**): speed, RPM, coolant, voltage · hold **3**: coolant only (1-line displays)
- **AC macro**: hold the climate selector ≥ 0.4 s to toggle AC (cars with ECC)
- **OTA updates** over Wi-Fi (hold **8**)

## Compatibility

| Radio | Status |
|---|---|
| CD30MP3, CD70 Navi, DVD90 Navi | ✅ works |
| CD30 | ✅ if it has AUX |
| CD40USB, DVD100 | ⚠️ audio + buttons, track info needs a test build |
| CDC40 Opera | ❌ not in v0.9.5 (in development upstream) |

Details: [docs/radios](docs/radios/README.md). Requirement: factory radio with AUX + factory display on MS-CAN.

## Quick start

1. **Read [Getting started](docs/getting-started.md)** – decide external (OBD + AUX socket) vs. internal (inside the radio) install.
2. **Buy**: classic ESP32 with genuine Espressif module + IPEX antenna, PCM5102A module, MCP2551/TJA1050 CAN module, 7805 or buck module → [wiring](docs/wiring.md)
3. **Wire** per [wiring overview](docs/images/wiring-overview.svg) / [EHU32_wiring.pdf](EHU32_wiring.pdf). PCM5102 jumper **H3L must be open**. Installing inside a CD30 MP3? → [EHU32_wiring_CD30MP3.pdf](EHU32_wiring_CD30MP3.pdf) (all solder points incl. power).
4. **Power** from a *switched* 5 V source → [power supply](docs/power-supply.md)
5. **CAN**: OBD socket **pin 3 → CAN-H, pin 11 → CAN-L** ([picture](docs/images/obd2-socket.svg)), or inside the radio ([radio guides](docs/radios/README.md)).
6. **Flash** → [firmware](docs/firmware.md)
7. Radio on, **wait 30–40 s** on first boot, pair `EHU32`, select AUX.

![Wiring with real modules](docs/images/wiring-modules-photo.jpg)

## Build in short

| | |
|---|---|
| ESP32 Arduino core | **2.0.17** (not 3.x) |
| Libraries | ESP32-A2DP **1.8.7**, arduino-audio-tools **1.1.1** |
| Board | ESP32 Dev Module · Events on Core 0 · Arduino on Core 1 · **Minimal SPIFFS** |

The upstream `sdkconfig` TWAI edit is harmless but [has no measurable effect](docs/firmware.md#about-the-sdkconfig-edit-in-the-readme) with core 2.0.17.

## Usage tips

- Phone volume **~50–80 %**, adjust with the radio knob. Clipping at 100 % → [troubleshooting](docs/troubleshooting.md#audio).
- CD30/CD40: press **SOUND twice** for bass/treble (EHU32 must block the first message before it knows its content).
- Hold **9** ≥ 0.5 s: stop display writes · ≥ 5 s: factory reset.
- **Never** connect headphones to the DAC – line level for the AUX input only.

## Documentation

**[docs/](docs/README.md)** – getting started, wiring, power, radio guides with photos, firmware, troubleshooting, CAN reference, issue digest.

## Demo

<details>
<summary>Videos and photos (upstream)</summary>

[![EHU32 demo](https://img.youtube.com/vi/CZvhz3yvV1g/0.jpg)](https://www.youtube.com/watch?v=CZvhz3yvV1g) [![EHU32 demo](https://img.youtube.com/vi/cj5L4aGAB5w/0.jpg)](https://www.youtube.com/watch?v=cj5L4aGAB5w)

Extended demo: <https://www.youtube.com/watch?v=8fi7kX9ci_o> · Live data: <https://www.youtube.com/watch?v=uxLYr1c_TJA>

![EHU32 in action](https://github.com/user-attachments/assets/ea93fcec-3e86-4963-869a-c7194ca0c965)

</details>

## Credits

- [PNKP237](https://github.com/PNKP237) – EHU32 firmware, research, CD70 wiki
- [pschatzmann](https://github.com/pschatzmann) – [ESP32-A2DP](https://github.com/pschatzmann/ESP32-A2DP), [arduino-audio-tools](https://github.com/pschatzmann/arduino-audio-tools)
- [JJToB](https://github.com/JJToB) – [Car-CAN-Message-DB](https://github.com/JJToB/Car-CAN-Message-DB)
- Community members in the upstream issues whose findings are summarised in [docs/knowledge-base.md](docs/knowledge-base.md)

## Disclaimer

No warranty of any kind. You work on your car's electronics at your own risk.
