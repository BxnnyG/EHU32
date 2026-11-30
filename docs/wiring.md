# Wiring – ESP32, DAC, CAN transceiver

[← Docs index](README.md)

**Confidence legend:** ✅ confirmed by the upstream maintainer / source code · 🟡 community report · ⚠️ our reasoning – verify.

![Wiring overview](images/wiring-overview.svg)

The original drawing is [`EHU32_wiring.pdf`](../EHU32_wiring.pdf). It is correct for the required connections but **does not show GPIO27** and does not cover power or the radio side – that's what this page adds.

---

## Bill of materials

| Part | What to buy | Notes |
|---|---|---|
| ESP32 | **Classic ESP32** DevKit (ESP32-WROOM-32/32D/32U/32UE, ESP32-D0WD). Maintainer recommends the **WeAct Studio ESP32 D0WD v3** ✅ | Not S2/S3/C3/C6 – no Bluetooth Classic/A2DP. ✅ ([#22](https://github.com/PNKP237/EHU32/issues/22)) |
| Antenna | IPEX/U.FL antenna (old laptop antenna works) | Route it **outside** the radio's steel cage ✅ |
| DAC | **PCM5102A** module with H1L–H4L jumpers (purple "GY-PCM5102") | See [jumpers](#pcm5102a-jumpers) |
| CAN transceiver | MCP2551 or TJA1050/TJA1051 module (5 V), or SN65HVD230 (3.3 V) | See [transceiver choice](#can-transceiver-choice) |
| Power | 7805 TO-220 + caps or buck module | See [power-supply.md](power-supply.md) |
| Wire | thin **flexible** stranded wire (e.g. 0.14 mm² / AWG26) | Stiff wire rips pads off the radio PCB ✅ |

### Avoid these ESP32 boards

- **"ESP32-WROOM-32E" clones with a BoyaMicro flash chip** under the RF shield → stuttering audio, especially iPhone. ✅ ([#6](https://github.com/PNKP237/EHU32/issues/6#issuecomment-2832689709))
- **"ESP-32S" modules** – called "garbage" by the maintainer. ✅ ([#6](https://github.com/PNKP237/EHU32/issues/6))
- Look for **"Espressif" etched** into the RF shield. Not a guarantee, but a good filter.
- One user fixed stutter by soldering a genuine module onto the carrier board. 🟡 ([#6](https://github.com/PNKP237/EHU32/issues/6))

---

## Pin assignment (from `src/config.h`)

| ESP32 | Signal | Connects to |
|---|---|---|
| GPIO26 | I²S BCK | PCM5102A `BCK` |
| GPIO25 | I²S LRCK / WS | PCM5102A `LCK` |
| GPIO22 | I²S DATA | PCM5102A `DIN` |
| GPIO23 | soft mute | PCM5102A `XSMT` (HIGH = audio on) |
| GPIO27 | `PCM_ENABLE` (LOW = on) | **optional**, see below |
| GPIO5 | CAN TX | transceiver `TXD`/`CTX` |
| GPIO4 | CAN RX (also deep-sleep wake-up) | transceiver `RXD`/`CRX` |
| VIN | 5 V in | 5 V rail |
| GND | ground | common ground of all modules |

Keep the three I²S wires **short and similar in length**. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2041044828))

> Boot-strap pins (GPIO0, 2, 12, 15, TX0, RX0, EN) must not be pulled to GND or tied to anything, otherwise the ESP32 may boot into download mode. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2800013523))

### GPIO27 – `PCM_ENABLE` (optional)

The firmware drives GPIO27 **HIGH at boot** and **LOW once CAN activity is confirmed** (`EHU32.ino`, `setup()`). The source comment says it *"enables PCM5102 and wakes SN65HVD230 up from standby (active low in case of KF50BD)"*. ✅ (code)

What that means in practice ⚠️:

- **Not wired = fine.** The official PDF doesn't use it. The DAC is simply always powered.
- Use 1: switch the PCM5102 supply with a low-side/high-side switch or an LDO with inhibit input (the maintainer apparently uses an ST **KF50BD** LDO – inhibit pin only on the SO-8 version, 500 µA vs. 50 µA quiescent ON/OFF; the switching polarity is not stated in the datasheet text, so measure it ✅/⚠️). Saves standby current.
- Use 2: drive the **Rs** pin (pin 8) of an SN65HVD230: LOW = high-speed (active), ≥ 0.75 × VCC = standby/listen-only ✅ ([datasheet](datasheets.md#can-transceiver-modules-for-ehu32)). Note that most CJMCU-230 modules tie Rs to GND – you'd have to cut that.

---

## PCM5102A jumpers

![PCM5102A jumpers](images/pcm5102-jumpers.svg)

| Pad | Function | Setting |
|---|---|---|
| H1L | FLT | bridged to L |
| H2L | DEMP | bridged to L |
| **H3L** | **XSMT** | **open** – XSMT is driven by GPIO23 ✅ ([#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3402894218)) |
| H4L | FMT | bridged to L |
| SCK (front side) | system clock | bridge the pad with solder **or** wire SCK to GND ✅ ([#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3405859319)) |

Pin functions per TI datasheet ✅: FLT low = normal latency, DEMP low = off, FMT low = I²S, XSMT low = mute. The PLL lets the chip run without SCK (3-wire I²S).

Most boards ship with H1L/H2L/H4L bridged and **H3L also bridged – remove that blob**. Check with a multimeter.

The output is **line level**, high impedance: connect only to the radio's AUX input or active speakers. The DAC needs **≥ 1 kΩ load per channel** ✅ (datasheet) – **never headphones** (16–32 Ω) – the maintainer warns this can damage the board. ✅ ([#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3395278375)) Never connect two sources (e.g. EHU32 *and* another BT module) to the same AUX input. ✅ ([#1](https://github.com/PNKP237/EHU32/issues/1))

Audio cable colours used in the maintainer's photos: **white = left, red = right, black = audio ground.** ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276))

---

## CAN transceiver choice

| Module | VCC | RX logic level into ESP32 | Status |
|---|---|---|---|
| **MCP2551** | 5 V | **5 V** ✅ (CMOS output to VDD) | ✅ maintainer's own build & PDF |
| TJA1050 | 5 V | 5 V ⚠️ | ✅ "should work"; 🟡 confirmed by users |
| **TJA1051T/3** (has VIO pin) | 5 V + VIO = 3.3 V | 3.3 V ✅ (VIO 2.8–5.5 V) | cleanest option electrically, few user reports 🟡 |
| SN65HVD230 (CJMCU-230) | 3.3 V | 3.3 V | 🟡 works for some, **failed for others – many fakes** ✅ ([#20](https://github.com/PNKP237/EHU32/issues/20#issuecomment-3764542392)) |

**Honest note on 5 V transceivers:** ESP32 GPIO input high is specified up to **VDD + 0.3 V ≈ 3.6 V** – not 5 V tolerant ✅ ([datasheet](datasheets.md#esp32)). An SN65HVD230 module must not be fed 5 V either (recommended 3.0–3.6 V). MCP2551/TJA1050 output 5 V on RXD. It has worked in the maintainer's car since February 2024 and for many users, but it is out of spec. If you want to be clean: use a TJA1051T/3 with VIO = 3.3 V, or a simple divider on RXD (e.g. 1 kΩ series + 2 kΩ to GND).

A user with a dead SN65HVD230 (boot loop, `spinlock` asserts) fixed everything by swapping to an MCP2551. 🟡 ([#20](https://github.com/PNKP237/EHU32/issues/20#issuecomment-3760832774))

---

## Where to connect CAN-H / CAN-L

EHU32 must be on **MS-CAN (95.2 kbit/s)**, not HS-CAN.

| Location | CAN-H | CAN-L | Status |
|---|---|---|---|
| OBD-II port | **pin 3** | **pin 11** | ✅ |
| CD30MP3 PCB | TJA1041AT pin 13 | TJA1041AT pin 12 | ✅ maintainer solders to the TJA1041 legs; pin numbers ✅ NXP datasheet, see [CD30 guide](radios/cd30-cd30mp3.md#2-can-bus) |
| CD70 Navi / DVD90 PCB | longer test-point track next to TDA1040 | shorter track | ✅ [wiki](https://github.com/PNKP237/EHU32/wiki/Hardware-modification-%E2%80%90-EHU32-installation-in-CD70-Navi) |
| DVD90 harness connector | underside of the connector | | ✅ [#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3319428640) (pins not named) |

> ❌ **OBD pins 6/14 are HS-CAN (500 kbit/s).** "Standard" OBD pinouts list those – wrong bus for EHU32. Classic beginner mistake ✅ ([#4](https://github.com/PNKP237/EHU32/issues/4#issuecomment-2275231914)).

No termination resistor needed – the bus is already terminated. Swapped CAN-H/L silences the whole MS-CAN (radio, display, climate) until fixed.

### Verifying CAN-H/CAN-L with a multimeter ⚠️

With the radio on: both lines idle at ~2.5 V vs. ground; under traffic CAN-H averages slightly **above**, CAN-L slightly **below** 2.5 V. Radio off and bus asleep: both near 0 V. Continuity check (radio unplugged, battery disconnected): PCB point ↔ OBD pin 3 / 11.

---

## Related

[Power supply](power-supply.md) · [Radio guides](radios/README.md) · [Firmware](firmware.md) · [Troubleshooting](troubleshooting.md)
