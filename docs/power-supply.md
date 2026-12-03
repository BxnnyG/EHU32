# Power supply

[← Docs index](README.md)

**What you'll do:** give the ESP32, the DAC and the CAN module a clean **5 V** that switches **off** together with the radio.

A bad supply causes most "crackling audio", "ESP32 restarts" and "radio crashed" problems – take 15 minutes for this.

---

## Pick your option

| Option | Effort | Switches off with the car | Sound | Use it if… |
|---|---|---|---|---|
| **A – 7805 inside the radio** | solder inside the radio | yes | cleanest | you install EHU32 inside the radio (**recommended**) |
| **B – buck module** | easy | yes, if fed from a switched wire | may whine | you want it cool and simple |
| **C – USB car charger** | none | depends on the socket | varies | you're testing |
| **D – relay on the radio's AR pin** | medium | yes | depends on regulator | you can't open the radio but want it switched |

The OBD socket's +12 V (pin 16) is **always on** – using it drains the battery ([why](#why-not-the-obd-socket-pin-16)).

---

## Rules for every option

1. **Exactly 5 V** on the 5 V line – set buck modules to 5.0 V **before** connecting anything. More than 5 V kills the modules ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2035298208)).
2. **USB or VIN, never both.** Disconnect the 5 V supply before you plug the ESP32 into your PC ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2119753470)).
3. **Not from the radio's USB port** (CD40USB) – it crashed the radio ([#3](https://github.com/PNKP237/EHU32/issues/3)).
4. **At least 250 mA.** EHU32 draws about 180 mA while playing ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3027741198)). A small 78L05 (100 mA) is too weak.

---

## Option A – 7805 inside the radio (recommended)

**What you build:** a small piece of perfboard with the 7805 and four capacitors. In: 8–14 V from the radio. Out: 5 V for the three modules.

![Building the 7805 supply on perfboard](images/power-7805-build.jpg)

**Parts** (values of the reference install, [#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276), [#22](https://github.com/PNKP237/EHU32/issues/22#issuecomment-4077065147)):

| Qty | Part | Where it goes |
|---|---|---|
| 1 | **L7805CV**, TO-220 (black body, metal tab with hole) | the regulator |
| 1 | **470 µF, ≥ 25 V**, 105 °C electrolytic | input: IN rail ↔ GND rail |
| 1 | **1000 µF, 10–16 V**, 105 °C electrolytic | output: OUT rail ↔ GND rail |
| 2 | **100 nF** ceramic (marked "104") | one at the input, one at the output |
| 1 | **220 µF, 10 V** electrolytic | directly on the PCM5102A's VIN/GND pins |
| – | perfboard, M3 screw, thin wire | |

**Step by step:**

1. **Identify the legs.** Hold the 7805 with the text facing you and the legs pointing down: **left = IN, middle = GND, right = OUT.**
2. **Identify the polarity of the electrolytics.** The side with the light **stripe is minus (−)**, the **longer leg is plus (+)**. Wrong way round they can burst.
3. Solder the 7805 **flat** onto the perfboard, legs in three holes in a row.
4. Make three rails on the back with solder bridges or bare wire: **IN rail** from the left leg, **OUT rail** from the right leg, **GND rail** from the middle leg.
5. Input: **470 µF** with **+ on the IN rail, − (stripe) on the GND rail**, plus a **100 nF** next to it (no polarity).
6. Output: **1000 µF** with **+ on the OUT rail, − on the GND rail**, plus a **100 nF** next to it.
7. **Test before connecting anything:** 12 V (car battery, lab supply or a 9–12 V adapter) to IN/GND → OUT must read **4.9–5.1 V**.
8. Wires: IN ← switched 8–14 V from the radio, GND ← radio case; OUT → VIN of ESP32 and PCM5102 and VCC of the CAN module, GND → GND of all three.
9. **Mount:** screw the 7805's metal tab to the radio's metal case. The tab is GND, so no insulation is needed – the case is the heatsink. Keep the electrolytics away from the warm 7805.

**Even easier:** ready-made "LM7805 regulator module" boards exist with the 7805 and capacitors already fitted. Check that the input capacitor is at least 470 µF, or add one.

**Reverse-polarity diode (optional):** put a **Schottky diode (SS14 / 1N5819, ~0.4 V drop)** in the IN wire, stripe towards the 7805. Don't use a 1N4007 when you feed from the **8 V** rail – its 0.7–1 V drop leaves the 7805 with too little input voltage (it needs about 7 V).

**Feed it** from a point in the radio that has **8–14 V when the radio is on and 0 V when it's off:**

| Radio | Use this point |
|---|---|
| CD70 Navi / DVD90 | the ~8 V CD-drive supply at the large capacitor on the top side ([wiki](https://github.com/PNKP237/EHU32/wiki/Hardware-modification-%E2%80%90-EHU32-installation-in-CD70-Navi)) |
| CD30 / CD30 MP3 / CD40USB | switched 12 V or the 8 V CD-drive supply – find it with the [CD30 guide, step 2](radios/cd30-cd30mp3.md#step-2--power-build-a-5-v-supply-from-the-radio) |

**How warm will it get?** `heat = (input voltage − 5 V) × 0.18 A`

| Fed from | Heat | |
|---|---|---|
| 8 V | about 0.5 W | warm, fine |
| 12–14 V | about 1.3–1.7 W | **tab must be soldered to metal** (without heatsink ≈ +65 °C, [datasheet](datasheets.md#regulators)) |

Measured by a user: 7805 with a small heatsink, fed from 12 V → **~60–63 °C**; fed from the 8 V CD-changer supply and screwed to the radio case → **~40 °C** ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2660984560)).

<img src="images/community/7805-thermal-12v.jpg" width="260" alt="Thermal image of a 7805 at 63 °C fed from 12 V">

---

## Option B – buck module

1. Buy a small 5 V buck module (MP1584EN, LM2596, "mini-360").
2. **Set it to 5.0 V with the multimeter before connecting EHU32** – many ship at 12 V.
3. Feed it from a 12 V wire that switches off with the car or radio.

If you hear a whine in the speakers: add 100 nF + 220–1000 µF directly at the PCM5102A board ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-1982783038)), or switch to option A.

---

## Option C – USB car charger

Plug a 5 V USB car charger into the 12 V socket and power the ESP32 via USB. Perfect for testing.

- Hear noise? Try a power bank instead. If the noise is gone, your charger is the problem ([#3](https://github.com/PNKP237/EHU32/issues/3)).
- Check whether your socket switches off: key out → measure the socket. Still 12 V → it's permanent, don't leave EHU32 plugged in.

---

## Option D – relay on the AR pin

The radio's **AR** pin (amplifier remote) has 12 V only while the radio is on. Use it to switch a small 12 V relay, and power option A or B through that relay ([#15](https://github.com/PNKP237/EHU32/issues/15#issuecomment-3255235880)).

Find the AR pin on your harness: radio on → ~12 V, radio off → 0 V. On the CD30 MP3 the label on the radio's case shows where it is ([photo](images/cd30mp3/cd30mp3-label-pinout.jpg)).

---

## How to test a power point

Use this for any wire or point you plan to use:

1. Radio **off**, key out, wait 5 minutes → must read **0 V**.
2. Radio **on** → must read a steady **8–14 V**.
3. Start the engine while measuring → must stay **above 7 V**.
4. Radio off → must drop to 0 V within a few minutes.

---

## Why not the OBD socket (pin 16)?

Pin 16 has 12 V **all the time**. The ESP32 itself sleeps with almost no current, but the boards around it don't:

| Part | Standby current |
|---|---|
| ESP32 chip asleep | 0.01 mA ([datasheet](datasheets.md#esp32)) |
| Regulator on the ESP32 board (AMS1117) | 5–11 mA ([datasheet](datasheets.md#regulators)) |
| LEDs on the boards | 1–5 mA each |
| DAC and CAN module | a few mA each |

Rough total: **10–30 mA** (estimate) → **0.25–0.7 Ah per day.** After 1–3 weeks of parking that's a noticeably weaker battery.

A custom-built low-power board can get down to about 1 mA ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2774908052)) – standard modules can't.

---

[Wiring](wiring.md) · [CD30 guide](radios/cd30-cd30mp3.md) · [Troubleshooting](troubleshooting.md)
