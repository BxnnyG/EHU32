# Getting started (beginner path)

[← Docs index](README.md)

You want Bluetooth music in your Astra H / Zafira B / Corsa D / Vectra C / Signum / Meriva with the track title on the original display. This page tells you **what to decide, buy and do – in order.**

---

## 1. Check your car (5 minutes)

- [ ] Radio is one of: **CD30MP3, CD30, CD70 Navi, DVD90 Navi** (best), CD40USB/DVD100 (partially), CDC40 (not yet) → [radio overview](radios/README.md)
- [ ] Radio has an **AUX** source (AUX button/menu entry, or AUX socket in the console). CD70: maybe not → [CD70 guide](radios/cd70-dvd90.md#step-1--aux-must-exist)
- [ ] You have a factory display (CID / GID / BID / TID) showing the radio station.
- [ ] Radio code available, just in case.

## 2. Pick a route

### Route 1: external, no soldering in the radio

- CAN: wires to **OBD pins 3 and 11** (not 6/14!)
- Audio: 3.5 mm cable from the PCM5102 jack into the car's AUX socket (if the car has one)
- Power: USB car charger *(test)* or buck module on a switched 12 V *(permanent)*
- ➕ reversible, no radio disassembly · ➖ cables in the footwell, power switching must be solved, noise more likely

### Route 2: internal (recommended long-term)

- Everything inside the radio: CAN on the radio's transceiver, audio on the AUX input, 7805 fed from the radio's switched rail
- ➕ invisible, switches with the radio, cleanest audio · ➖ SMD soldering near expensive parts
- Guides: [CD30/CD30MP3](radios/cd30-cd30mp3.md) · [CD70/DVD90](radios/cd70-dvd90.md) · [CD40USB](radios/cd40usb.md)

**Tip:** build Route 1 on the desk/in the car first. When everything works, move it inside.

## 3. Shopping list

| Qty | Part | ≈ Price* |
|---|---|---|
| 1 | ESP32 DevKit with **genuine Espressif** module + IPEX connector (e.g. WeAct ESP32 D0WD v3) | 5–10 € |
| 1 | IPEX antenna | 1–3 € |
| 1 | PCM5102A module (purple, with H1L–H4L pads) | 2–4 € |
| 1 | MCP2551 or TJA1050 CAN module | 1–3 € |
| 1 | L7805CV (TO-220) + 470 µF/25 V + 1000 µF/10 V + 220 µF/10 V + 2× 100 nF – *or* a 5 V buck module | 1–3 € |
| – | flexible thin wire, heat shrink, kapton tape | |
| opt. | OBD-II plug (route 1), 3.5 mm cable | |

*rough AliExpress-level prices, not verified.

Tools: soldering iron with fine tip, multimeter (**mandatory** – you will measure voltages and continuity), flux.

Details & reasons: [wiring.md](wiring.md) · [power-supply.md](power-supply.md)

## 4. Build & test on the desk

1. Bridge/open the PCM5102 jumpers ([H3L open!](wiring.md#pcm5102a-jumpers)).
2. Wire per [wiring overview](images/wiring-overview.svg).
3. Flash firmware ([firmware.md](firmware.md)). Without a car, EHU32 will go to deep sleep – that's normal; it needs CAN traffic.

## 5. In the car

1. Connect CAN + audio + power, radio on, **wait 30–40 s** (first-boot learning).
2. Pair `EHU32`, switch radio to AUX, play music.
3. Phone volume ~50–80 %, adjust with the radio knob.
4. Problems → [troubleshooting.md](troubleshooting.md)
