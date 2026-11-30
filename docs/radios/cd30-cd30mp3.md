# CD30 / CD30 MP3 – internal installation

[← Radio overview](README.md) · [← Docs index](../README.md)

**Confidence legend:** ✅ confirmed by the upstream maintainer · 🟡 community report · ⚠️ derived by us from photos/datasheets – **verify with a multimeter before soldering**.

| | |
|---|---|
| Maker | Delphi-Grundig (maintainer's reference unit: 497 316 088, built 2008) ✅ |
| Cars (seen in the issues) | Astra H, Corsa D, Vectra C |
| AUX | factory AUX input (menu "Aux in volume" exists) |
| CAN transceiver on board | **NXP TJA1041AT** ✅ (CD40USB uses TJA1043A 🟡) |
| Maintainer's install | 7805 inside the radio, CAN on TJA1041 legs, audio on internal AUX vias ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276)) |

The CD30MP3 is the maintainer's second test radio, so it is well supported in firmware. What was missing so far is a **photo-based guide** – this page starts one, using photos of a CD30 MP3 board (PCB marking `28133812 B`).

---

## 0. Before you start

- Get the radio code / make sure you have it – unplugging the battery or radio may ask for it on some cars.
- Remove the radio with DIN release keys. The empty bay looks like this:

  ![Astra H radio bay](../images/cd30mp3/astra-h-radio-bay.jpg)

- **Decide first** whether you need to open the radio at all: the [external install](../getting-started.md#route-1-external-no-soldering-in-the-radio) (OBD + AUX socket) works on CD30MP3 too.

---

## 1. Board overview

![CD30 MP3 top side, annotated](../images/cd30mp3/cd30mp3-top-annotated.jpg)

| # | Part | What it is | Relevance |
|---|---|---|---|
| 1 | **NXP TJA1041AT** (SO-14) | MS-CAN transceiver | **CAN tap point** ✅ |
| 2 | ST **A5970D** (SO-8) + Schottky diode + 47 µH inductor ("470") | on-board step-down converter (4–36 V in, ≤ 1 A) ✅ datasheet | candidate supply rail – output voltage set by resistors, **measure** ⚠️ |
| 3 | NXP SAF77xx (QFP) | radio DSP (a commenter names SAF7730HV on CD30 🟡) | – |
| 4 | NEC µPD70F33x5 (V850 family) | main microcontroller ⚠️ | – |
| 5 | NXP tuner IC + crystal | FM/AM tuner | – |
| 6 | antenna sockets | | – |
| 7 | rear connectors | harness / Quadlock | – |
| 8 | toroid choke + large electrolytic | supply input filter ⚠️ | – |
| 9 | CD mechanism connector | | – |
| 10 | front panel flat-flex | | – |

Unannotated overview: [cd30mp3-top-overview.jpg](../images/cd30mp3/cd30mp3-top-overview.jpg) · close-up of #2: [cd30mp3-a5970d-detail.jpg](../images/cd30mp3/cd30mp3-a5970d-detail.jpg)

---

## 2. CAN bus

The maintainer solders MS-CAN *"directly to the legs of TJA1041"*. ✅

![TJA1041AT pinout on the CD30 MP3 board](../images/cd30mp3/cd30mp3-tja1041-pinout.jpg)

| TJA1041A pin | Signal | → transceiver module |
|---|---|---|
| **13** | **CANH** | `CANH` |
| **12** | **CANL** | `CANL` |

✅ Pin numbers checked against the NXP TJA1041A datasheet (SO-14: 1 TXD, 2 GND, 3 VCC, 4 RXD, 5 VIO, 6 EN, 7 INH, 8 ERR, 9 WAKE, 10 VBAT, 11 SPLIT, 12 CANL, 13 CANH, 14 STB) – see [datasheet facts](../datasheets.md#can-transceivers-inside-the-radios). ⚠️ The **orientation** in the photo was read from the chip marking. **Verify before soldering:**

0. Radio on: **pin 3 ≈ 5 V** (VCC) and **pin 10 ≈ battery voltage** (VBAT). If that matches, the orientation is right.

1. Radio out of the car: follow the trace from the pad to the rear connector (continuity mode). In the car, the matching harness pin must have continuity to OBD pin 3 (CANH) / 11 (CANL).
2. Radio running: both pins ≈ 2.5 V to ground.

Use **thin flexible wire** and strain-relieve it (hot glue/kapton). Pulling on a wire soldered to an SO-14 leg will lift the pad.

Alternative without touching the board: OBD pin 3/11 ([wiring](../wiring.md#where-to-connect-can-h--can-l)).

---

## 3. Power

The maintainer names two options for the CD30 family ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276)):

- **switched 12 V** on *"the tab of this large SOT-223 package on the right"*, or
- **the 8 V rail powering the CD drive**,

feeding a 7805 with 470 µF + 100 nF in, 1000 µF + 100 nF out, and 220 µF on the PCM5102 board → [power-supply.md, option A](../power-supply.md#option-a--7805-inside-the-radio-recommended).

⚠️ **Not yet located on these photos.** The SOT-223 he refers to is not clearly identifiable on the top side, and the A5970D buck (#2) output voltage is unknown. Before tapping anything, measure with the procedure in [power-supply.md → measuring a tap point](../power-supply.md#measuring-a-candidate-tap-point-any-radio). Good candidates to probe:

| Candidate | Expectation ⚠️ |
|---|---|
| Output side of the 47 µH inductor (#2) / its output capacitor | a regulated rail – could be 5 V, 8 V or 3.3 V |
| Tabs of the SOT-223 regulators on the board | switched 12 V or a regulated rail |
| CD mechanism connector (#9) supply pins | CD drive rail (~8 V) |

**Computing the A5970D output without power** ✅ (datasheet): the output voltage is set by a divider on **FB = pin 5**: `Vout = 1.235 V × (1 + R_top / R_bottom)` (R_top from the output to FB, R_bottom from FB to GND). Read the two resistor codes next to the chip (photo P3 in the [research to-do](../research-todo.md)) and you know the rail before measuring.

**Do not** take the 5 V for EHU32 directly from a radio rail unless you know that rail's spare capacity – the ESP32 adds ~180 mA. Feeding your own 7805 from 8/12 V is the safe pattern.

> If you measure these points, please send the values + photo (see [CONTRIBUTING](../../CONTRIBUTING.md)). That turns this section from ⚠️ into ✅.

---

## 4. Audio (AUX)

Maintainer: *"audio is soldered to the internal AUX vias"* – white = left, black = audio ground, red = right. ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276)) His photo ("cdaux") is attached to that comment; the vias are **not visible on the photos above** (likely near the rear connector or on the bottom side) ⚠️.

Options:

1. **Internal vias** (as maintainer) – find the AUX L/R traces from the harness connector with continuity mode.
2. **Car's AUX socket / harness** – if your car has the AUX jack in the console, simply plug a 3.5 mm cable from the PCM5102 jack into it. No radio opening needed.

**Level / clipping:** PCM5102 at full scale outputs **2.1 Vrms** ✅ (datasheet). A community fork measured that this overdrives the CD30 AUX input stage and calibrated to −6 dB (~1.05 Vrms). 🟡 ([#23](https://github.com/PNKP237/EHU32/issues/23#issuecomment-5464918079)) Until that lands upstream: keep the phone at ~50–80 % volume and/or lower **Aux in volume** in the radio's audio menu. ✅ ([#21](https://github.com/PNKP237/EHU32/issues/21#issuecomment-4077186708))

---

## 5. CD30MP3 quirks

| Quirk | Fix |
|---|---|
| Bass/treble/balance menu doesn't open | Press **SOUND twice** – EHU32 has to block the first message before it knows its content ✅ |
| Audio menu locked, buttons unresponsive (seen with BID) | Hold **9** for ~1 s (screen writes off), then open the menu ✅ ([#15](https://github.com/PNKP237/EHU32/issues/15)) |
| Multimedia ◀ ▶ buttons on the radio reversed / not skipping | Some CD30MP3 variants wire them reversed; beta builds exist in [#15](https://github.com/PNKP237/EHU32/issues/15) ✅ |
| CD30MP3 sleeping (CAN 0x501 byte 3 = 0x18) | EHU32 shuts Bluetooth down and restarts → deep sleep ✅ (code) |
| FM dead / stuck searching after work in the radio | Check antenna plug and cracked solder joints – not EHU32 ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3)) |

---

## 6. Mounting inside

- Remove the header pins from the modules and glue them flat on cardboard/perfboard, or use a 3D-printed enclosure – nothing may touch the radio PCB. ✅ (wiki) 🟡 ([#16](https://github.com/PNKP237/EHU32/issues/16))
- Antenna **outside** the steel cage (e.g. through a slot in the front panel). ✅
- Re-check for shorts with a multimeter before plugging the radio back in.

---

## Missing data (help wanted)

- [ ] Bottom-side photos of the CD30 MP3 PCB
- [ ] Measured voltages at the candidate power points (radio on/off)
- [ ] Location of the internal AUX vias on this board revision
- [ ] Confirm TJA1041AT pins 12/13 by continuity to OBD 3/11
