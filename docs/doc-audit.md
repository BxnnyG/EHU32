# Documentation audit (November 2026)

[← Docs index](README.md)

Why the docs were rebuilt, and what is still weak. Kept on purpose so reviewers can check the reasoning.

## What was wrong in the previous docs

The previous `docs/` (15 files, mostly AI-generated) looked complete but contained contradictions and invented facts:

| Problem | Example | Fixed in |
|---|---|---|
| **Contradictory CAN pins** | `can-bus-connection.md`: Quadlock A3/A8 · `radio-specific-notes.md`: Quadlock C2/C3 – neither sourced | removed; replaced by verifiable points + measuring procedure ([wiring](wiring.md)) |
| **Wrong jumper explanation** | "H3L = I²S format" – H3L is XSMT (mute), driven by GPIO23 | [wiring](wiring.md#step-1--set-the-pcm5102a-jumpers) |
| **Invented hardware** | "CD30 USB port", "7805/LM1117 on the CD30 PCB", AUX on "Quadlock C17/18/19" – unsourced | removed; CD30 guide built from real photos |
| **Wrong sleep behaviour** | "wakes every few seconds", "a few µA" | code only wakes on CAN activity (ext0 on GPIO4); real standby of a DevKit stack is mA ([power](power-supply.md#why-not-the-obd-socket-pin-16)) |
| **Stale OTA info** | SSID `EHU32-OTA` everywhere, but this fork's code uses `EHU32-XXXX` + OTA password | [firmware](firmware.md#ota-update) |
| **Status contradictions** | DVD90 "in progress" in one file, "confirmed identical" in another | [radios](radios/README.md) |
| **Typos copied from upstream** | "TDA104x/TDA1050" transceivers – those are **TJA**104x/TJA1050 | fixed |
| **Placebo instruction** | `sdkconfig` TWAI edit – verified to produce a byte-identical binary with core 2.0.17 | [firmware](firmware.md#about-the-sdkconfig-edit-in-the-readme) |
| **Duplicate content** | same OBD/CD40/board info in 4–5 files | consolidated into topic pages |
| **Missing knowledge** | issues #4, #5, #7, #8, #12–#29 not covered at all (CD40 AUX detection, SN65HVD230 fakes, CDC40 progress, clipping, reversed buttons, forks) | [knowledge base](knowledge-base.md), [troubleshooting](troubleshooting.md) |
| **Conflicting advice** | "phone volume to maximum" (old README) vs. maintainer later recommending ~50 % because of absolute-volume clipping | troubleshooting now explains both |

## Source code (this fork vs. upstream v0.9.5)

- After stripping comments and resolving `config.h` macros, the code is **semantically identical** to upstream except `OTA.ino` (unique SSID + OTA password). ✅ verified by normalised diff.
- Both versions compile with core 2.0.17 / A2DP 1.8.7 / audio-tools 1.1.1 (91 % of Minimal SPIFFS). ✅
- The AI-added **code comments** also contained errors and were corrected (comments only, binary size and normalised code unchanged):
  - `set_auto_reconnect(true, 2000)` was described as "every 2 seconds" – in ESP32-A2DP the second argument is a **retry count** (500 ms apart via `set_reconnect_delay`).
  - Measurement requests were labelled "KWP-2000 ReadDataByLocalIdentifier" – `0xAA` is the GMLAN *ReadDataByPacketIdentifier* service.
  - The AC macro frames were labelled "temperature knob towards cooler/warmer" – they navigate the ECC **selector/menu** knob.
  - "Volume managed via the CAN bus" – volume is the radio's analogue AUX path; garbled KF50BD/SN65HVD230 description of GPIO27.
- Pre-existing upstream quirk, **not changed**: the first-boot wait loop in `setup()` uses `(data[2]!=0x40 || data[2]!=0xC0)` – always true. Harmless in practice, but the intended filter doesn't work.

## Known weak spots of the current docs

- ⚠️ CD30MP3 **power tap point and AUX vias are not located yet** – photos of the bottom side and measurements are needed.
- ✅ Datasheet facts are now checked against the vendor PDFs ([datasheet facts](datasheets.md)). This also caught one of our own errors: the CD40USB page claimed the TJA1043 has a different pinout than the TJA1041A – it is identical. Open: KF50 inhibit polarity.
- ⚠️ Standby current figures are estimates, not measurements.
- Partial reading of the longest issue threads (see [knowledge base](knowledge-base.md)).
- `EHU32_wiring.pdf` itself is unchanged (no GPIO27, no power). The new SVG complements it.

## Self-review (December 2026)

What is still weak in these docs, honestly – and what was fixed in this round:

| Weakness | Status |
|---|---|
| **The most important step is unconfirmed:** where to take power on the CD30 MP3 (DA3664 tab) is a candidate, not a measurement | ⚠️ open – needs measurement M6 |
| AUX via position on the BxnnyG board is transferred from the reference photo, not checked by continuity | ⚠️ open – M10/M11 |
| Nothing in these docs has been built and tested by us in a car yet | ⚠️ open |
| 7805 was only a schematic symbol drawing – a beginner couldn't build it from that | ✅ fixed: perfboard build picture with real-looking parts, leg/polarity explanation, test step |
| Diode tip (1N4007) was wrong for the 8 V rail – too much voltage drop for the 7805 | ✅ fixed: Schottky SS14/1N5819 or no diode |
| Main wiring picture was a technical drawing | ✅ fixed: module wiring with real module photos as the main picture |
| Solder map markers covered the spots they pointed at | ✅ fixed: overview boxes + close-up page |
| Pages are long; the same power facts appear in power-supply, CD30 guide and the solder plan | partly – single source is power-supply.md, others link to it |
| Shopping list has no tested part links and only rough prices | open |
| Firmware pages describe v0.9.5 (Arduino); the ESP-IDF version announced upstream will make parts of firmware.md obsolete | open – update when released |
| Issue #1 still only partly read (GitHub collapses ~240 comments even in saved pages) | open |

