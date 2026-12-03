# EHU32 documentation

[← Main README](../README.md)

## Start here

| If you… | Read |
|---|---|
| are new and want to build one | **[Getting started](getting-started.md)** |
| need to wire the modules | [Wiring](wiring.md) – pins, PCM5102 jumpers, CAN transceiver choice |
| need to power it | [Power supply](power-supply.md) – 7805 vs. buck vs. USB, capacitors, battery drain |
| want to install inside your radio | [Radio guides](radios/README.md): [CD30/CD30MP3](radios/cd30-cd30mp3.md) · [CD70/DVD90](radios/cd70-dvd90.md) · [CD40USB](radios/cd40usb.md) · [CDC40/DVD100/others](radios/other-radios.md) |
| want to flash/update | [Firmware](firmware.md) – build, flash, OTA, buttons, reset |
| have a problem | [Troubleshooting](troubleshooting.md) |
| develop / research CAN | [CAN & displays](can-and-displays.md) |
| want the source of a claim | [Knowledge base](knowledge-base.md) (issue digest) · [Datasheet facts](datasheets.md) |
| review these docs | [Documentation audit](doc-audit.md) |
| want to help with measurements/datasheets | [Research to-do](research-todo.md) |

## How these pages are written

- **Guides** (getting started, wiring, power, radio guides, troubleshooting) tell you what to do, step by step. The links in brackets show where a fact comes from.
- **⚠️ "measure first"** marks a step that isn't confirmed on every unit yet – check it with the multimeter before you solder.
- **Reference pages** ([knowledge base](knowledge-base.md), [datasheet facts](datasheets.md), [CAN reference](can-and-displays.md)) collect the background and sources.

Found something wrong? Send a pull request with a photo or measurement (issues are disabled on this fork; hardware findings are also welcome in the [upstream issue tracker](https://github.com/PNKP237/EHU32/issues)) – see [CONTRIBUTING](../CONTRIBUTING.md#how-to-contribute-documentation).

## Images

| File | Content |
|---|---|
| [wiring-overview.svg](images/wiring-overview.svg) | ESP32 ↔ PCM5102 ↔ CAN transceiver ↔ car |
| [power-7805-build.jpg](images/power-7805-build.jpg) | building the 7805 supply on perfboard, with real-looking parts |
| [wiring-modules-photo.jpg](images/wiring-modules-photo.jpg) | module wiring with real module photos (from EHU32_wiring.pdf) |
| [pcm5102-jumpers.jpg](images/pcm5102-jumpers.jpg) | H1L–H4L jumpers and SCK pad on real module photos |
| [obd2-socket.svg](images/obd2-socket.svg) | OBD socket – which two pins to use |
| [cd30mp3/](images/cd30mp3/) | annotated CD30 MP3 board photos, [solder map](images/cd30mp3/cd30mp3-solder-map.jpg) |
| [../EHU32_wiring_CD30MP3.pdf](../EHU32_wiring_CD30MP3.pdf) | printable CD30 MP3 install plan incl. power |
| [community/](images/community/) | photos from the upstream issues (with credits) |
| [../EHU32_wiring.pdf](../EHU32_wiring.pdf) | original upstream wiring drawing |
