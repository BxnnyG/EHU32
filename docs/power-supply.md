# Power supply

[← Docs index](README.md)

EHU32 needs **one clean 5 V rail** that feeds the ESP32 (`VIN`), the PCM5102A (`VIN`) and – for 5 V transceivers – the CAN module (`VCC`). Getting this rail right fixes a surprising number of "audio crackles", "ESP32 reboots" and "radio crashed" reports.

**Confidence legend:** ✅ confirmed by the upstream maintainer · 🟡 reported by community members · ⚠️ our own reasoning/estimate – verify before relying on it.

---

## TL;DR – which option?

| # | Option | Effort | Switched with radio? | Audio noise | Recommended for |
|---|---|---|---|---|---|
| **A** | 7805 (TO-220) inside the radio, fed from a switched rail | soldering inside the radio | ✅ yes | lowest | **internal installs (best)** |
| **B** | Buck module (MP1584, LM2596, …) from switched 12 V | easy | ✅ yes | can whine | internal or external |
| **C** | USB car charger + USB cable | none | depends on the socket | varies a lot | testing / external installs |
| **D** | Relay on the radio's `AR` (amp remote) output | moderate | ✅ yes | depends on regulator | when you can't open the radio |
| **E** | OBD-II pin 16 (permanent 12 V) | easy | ❌ **never** | – | **not recommended** |

The maintainer's own words: *"The best setting for the CD30 family (so CD40USB as well) would be to use the 7805 inside the radio."* ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276))

---

## Hard rules

1. **Never more than 5 V on the 5 V rail.** It also feeds the CAN transceiver. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2035298208))
2. **Never power from `VIN` and USB at the same time.** Some DevKits tie `VIN` directly to USB VBUS, others have a diode – you don't know which one you have. ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2119753470)) Unplug the 5 V supply before connecting USB to your PC.
3. **Never use the radio's own USB port** (CD40USB) as supply – it crashed the CAN bus/radio in [#3](https://github.com/PNKP237/EHU32/issues/3). 🟡
4. **Budget ≥ 250 mA.** The ESP32 alone draws ~150–180 mA while streaming. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3027741198)) A **78L05 (TO-92, 100 mA) is not enough.**
5. **Switched supply.** EHU32 should lose power (or at least the radio should stop talking on CAN) when the car is off. See [battery drain](#battery-drain--what-standby-really-costs).

---

## Option A – 7805 inside the radio (recommended)

![7805 supply schematic](images/power-7805.svg)

What the maintainer runs ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276), [#22](https://github.com/PNKP237/EHU32/issues/22#issuecomment-4077065147)):

| Position | Value | Rating (our recommendation ⚠️) |
|---|---|---|
| Regulator input | **470 µF** electrolytic + **100 nF** ceramic | ≥ 25 V (35 V gives more margin on the 12 V rail – automotive rails see spikes) |
| Regulator output | **1000 µF** electrolytic + **100 nF** ceramic | 10 V or 16 V |
| On the PCM5102A board | **220 µF** electrolytic directly across its VIN/GND | 10 V or 16 V |

- Use an **L7805CV / LM7805 in TO-220** and solder its tab (= GND) to the radio's chassis or a big ground plane as heatsink. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3027741198), wiki)
- Keep the electrolytic caps **away from the regulator heat** – they age fastest. ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3))
- A Technolog83 build drew 180 mA with the regulator at ~60 °C – the maintainer called that fine. 🟡

**Heat estimate**: `P = (Vin − 5 V) × 0.18 A`. L7805 in TO-220: RthJA **50 °C/W** without heatsink, max input 35 V, dropout ≈ 2 V ✅ ([datasheet](datasheets.md#regulators)).

| Fed from | Dissipation | Note |
|---|---|---|
| 8 V (CD drive rail) | ≈ 0.55 W | runs warm, easy |
| 12–14.4 V (switched battery rail) | ≈ 1.3–1.7 W | needs the tab soldered to metal |

**Where to take the input voltage:**

| Radio | Source | Status |
|---|---|---|
| CD70 Navi / DVD90 | ~8 V CD-drive rail on the large ceramic capacitor on the top side (switched on with the radio, off some time after) | ✅ [wiki](https://github.com/PNKP237/EHU32/wiki/Hardware-modification-%E2%80%90-EHU32-installation-in-CD70-Navi) |
| CD30MP3 / CD40USB | "switched 12 V on the tab of the large SOT-223 package on the right" **or** the 8 V rail powering the CD drive | ✅ [#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276) – exact spot not photographed yet, see [CD30 guide](radios/cd30-cd30mp3.md#3-power) |

> The maintainer later said he is unsure whether the 8 V rail collapsing abruptly could corrupt the ESP32 flash; his own unit uses switched 12 V. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2846845719)) In practice the 8 V rail is the most popular choice in the threads.

**Optional input diode** ⚠️: a 1N4007 or SS14 in series before the 470 µF cap gives reverse-polarity protection and stops the big cap from back-feeding the radio's rail. Costs ~0.7 V (1N4007) – irrelevant for 12 V, still OK for 8 V (7805 dropout ≈ 2 V).

---

## Option B – buck module

Mini buck modules (MP1584EN, LM2596, "mini-360") run cool and are cheap. Set the output to **5.0 V before connecting anything** (many ship at 12 V or random settings).

- Downside: switching noise. The maintainer heard *"some slight noise"* with a poor module. ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3))
- If you hear a whine: add **100 nF ceramic + 220–1000 µF electrolytic close to the PCM5102 board**. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-1982783038))
- A proper buck module already has its own caps; the maintainer says no extra ones are *required*. ✅ ([#22](https://github.com/PNKP237/EHU32/issues/22#issuecomment-4077065147))

---

## Option C – USB car charger

Simplest way to test. Quality varies wildly; cheap chargers are the #1 source of noise. A power bank is a good A/B test: if noise disappears on a power bank, your supply is the problem. 🟡 ([#3](https://github.com/PNKP237/EHU32/issues/3))

⚠️ Whether the 12 V socket is switched depends on car and socket – **measure it with the key removed**. Note: the radio can run without ignition (radio button), but a socket switched by ignition won't follow that.

---

## Option D – relay on the `AR` output

Opel head units have an "AR" (amplifier remote) pin that is high while the radio is on. Two community members drive a small relay with it to switch 12 V for EHU32. 🟡 ([#3](https://github.com/PNKP237/EHU32/issues/3), [#15](https://github.com/PNKP237/EHU32/issues/15#issuecomment-3255235880)) Pin location depends on your harness – verify with a multimeter (radio on: ~12 V, radio off: 0 V).

One user also built a 1-hour timer relay triggered when terminal 15 (ignition) drops. 🟡 ([#26](https://github.com/PNKP237/EHU32/issues/26))

---

## Option E – OBD-II pin 16 (why not)

Pin 16 is **permanent 12 V**. EHU32 goes to deep sleep when the bus is silent and wakes on CAN activity (code: `esp_sleep_enable_ext0_wakeup` on GPIO4), but the **modules around the ESP32 keep drawing current**:

### Battery drain – what standby really costs

| Item | Typical standby draw ⚠️ (estimate, not measured on EHU32) |
|---|---|
| ESP32 chip in deep sleep | 10 µA ✅ (Espressif) |
| DevKit LDO (AMS1117) quiescent | 5 mA typ., 11 mA max ✅ (datasheet) |
| Power LEDs (DevKit, PCM5102, CAN module) | 1–5 mA each |
| PCM5102A module (unless switched off via GPIO27) | several mA |
| CAN transceiver not in standby | several mA |

Realistic total with off-the-shelf modules: **10–30 mA** ⚠️ → 0.25–0.7 Ah per day. That empties a healthy battery noticeably within 1–3 weeks of standing. The maintainer measured **~990 µA** with his own low-power OBD board design ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2774908052)) – that's a custom board, not the DevKit stack.

If you must use OBD power: remove module LEDs, use a switched supply for the PCM5102 via GPIO27 (see [wiring](wiring.md#gpio27--pcm_enable-optional)) and measure the real standby current with a multimeter in series.

---

## Measuring a candidate tap point (any radio)

1. Radio **off**, key out, wait 5 min → measure the point vs. chassis. Must be **0 V**.
2. Radio **on** (no ignition) → must be stable: ~8 V or ~12–14 V.
3. Ignition on, engine cranking → note the dip (7805 needs ≥ 7 V input).
4. Radio off → voltage should drop within a few minutes.
5. Write the result down and [share it](../CONTRIBUTING.md) with a photo – this is exactly the data the docs are missing for CD30/CD40.

---

## Related

- [Wiring](wiring.md) · [CD30/CD30MP3 guide](radios/cd30-cd30mp3.md) · [Troubleshooting](troubleshooting.md)
