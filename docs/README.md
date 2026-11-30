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

## How to read the markers

| Marker | Meaning |
|---|---|
| ✅ | confirmed by the upstream maintainer, by the source code, or verified by a test |
| 🟡 | reported by community members, not confirmed by the maintainer |
| ⚠️ | derived by us (photos, datasheets, reasoning) – **measure before you solder** |

Each claim links to the issue comment it comes from. If you find something wrong, send a pull request with a photo or measurement (issues are disabled on this fork; hardware findings are also welcome in the [upstream issue tracker](https://github.com/PNKP237/EHU32/issues)) – see [CONTRIBUTING](../CONTRIBUTING.md#how-to-contribute-documentation).

## Images

| File | Content |
|---|---|
| [wiring-overview.svg](images/wiring-overview.svg) | ESP32 ↔ PCM5102 ↔ CAN transceiver ↔ car |
| [power-7805.svg](images/power-7805.svg) | recommended 7805 supply with capacitor values |
| [pcm5102-jumpers.svg](images/pcm5102-jumpers.svg) | H1L–H4L jumper settings |
| [cd30mp3/](images/cd30mp3/) | annotated CD30 MP3 board photos |
| [../EHU32_wiring.pdf](../EHU32_wiring.pdf) | original upstream wiring drawing |
