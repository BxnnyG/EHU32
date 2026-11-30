# Datasheet facts

[← Docs index](README.md) · [Research to-do](research-todo.md)

Key values the docs rely on, taken from the manufacturers' datasheets. The PDFs are not stored in this repo (vendor copyright) – get them from the vendor site using the document name/revision below.

| Part | Document (revision) | Get it from |
|---|---|---|
| NXP TJA1041A | TJA1041A product data sheet, Rev. 04 (2008-07-29) | `nxp.com/docs/en/data-sheet/TJA1041A.pdf` |
| NXP TJA1043 | TJA1043 product data sheet, Rev. 7.0 | `nxp.com/docs/en/data-sheet/TJA1043.pdf` |
| NXP TJA1051 | TJA1051 product data sheet, Rev. 9 (2017-11-28) | `nxp.com/docs/en/data-sheet/TJA1051.pdf` |
| ST A5970D | A5970D datasheet (production data) | st.com, search "A5970D" |
| ST L78 | L78 datasheet | st.com, search "L7805" |
| ST KFxx | KFXX datasheet, DocID4337 Rev 14 | st.com, search "KF50" |
| AMS1117 | Advanced Monolithic Systems DS1117 | advanced-monolithic.com |
| TI PCM5102A | PCM510xA datasheet, Rev. C | `ti.com/lit/ds/symlink/pcm5102a.pdf` |
| TI SN65HVD230 | SN65HVD23x datasheet, Rev. O | `ti.com/lit/ds/symlink/sn65hvd230.pdf` |
| Microchip MCP2551 | DS20001667G | microchip.com, search "MCP2551" |
| Espressif ESP32 | ESP32 Series Datasheet v5.3 | espressif.com → documentation |
| Espressif ESP32-WROOM-32 | ESP32-WROOM-32 Datasheet v3.8 | espressif.com → documentation |

---

## CAN transceivers inside the radios

**TJA1041A (CD30MP3) and TJA1043 (CD40USB) have the same SO-14 pinout:**

| Pin | Name | Pin | Name |
|---|---|---|---|
| 1 | TXD | 14 | STB (active LOW) |
| 2 | GND | **13** | **CANH** |
| 3 | VCC (5 V) | **12** | **CANL** |
| 4 | RXD | 11 | SPLIT |
| 5 | VIO | 10 | VBAT |
| 6 | EN | 9 | WAKE |
| 7 | INH | 8 | ERR (active LOW) |

→ Tap **pin 13 (CANH)** and **pin 12 (CANL)**. Pin 3 (≈ 5 V) and pin 10 (≈ battery voltage) let you confirm the orientation with a multimeter.

## CAN transceiver modules for EHU32

| Part | Supply | RXD level | Notes |
|---|---|---|---|
| MCP2551 | VDD 4.5–5.5 V | CMOS output driven to VDD → **5 V** high | "Not recommended for new designs" (successor MCP2561) |
| SN65HVD230 | VCC **3.0–3.6 V** recommended, abs. max 6 V | 3.3 V | Rs (pin 8): **LOW = high-speed**, **≥ 0.75 × VCC = standby** (listen only) |
| TJA1051T/3 | VCC 5 V, **VIO 2.8–5.5 V** | follows VIO → 3.3 V with VIO = 3.3 V | the clean way to run a 5 V CAN transceiver with a 3.3 V MCU |

## ESP32

| Fact | Value |
|---|---|
| Supply pins absolute max | 3.6 V |
| GPIO input high (VIH) | 0.75 × VDD … **VDD + 0.3 V** → max ≈ 3.6 V → **not 5 V tolerant** |
| Deep-sleep current (chip) | 10 µA |

## PCM5102A

| Pin | Function | Low | High |
|---|---|---|---|
| FLT (11) | filter | normal latency | low latency |
| DEMP (10) | de-emphasis 44.1 kHz | off | on |
| XSMT (17) | soft mute | **mute** | un-mute |
| FMT (16) | format | **I²S** | left-justified |

- Integrated PLL → 3-wire I²S (BCK, LRCK, DIN) works **without SCK**.
- Output: **2.1 Vrms** full scale, ground-centred line out.
- Minimum load **1 kΩ** per pin → headphones (16–32 Ω) are far out of spec.
- Chip supplies (AVDD/CPVDD) are 3.3 V, abs. max 3.9 V – modules have their own regulator for the 5 V `VIN`.

## Regulators

| Part | Facts relevant here |
|---|---|
| **L7805** | max input **35 V**; dropout typ. **2 V** (at 1 A); TO-220: RthJA **50 °C/W**, RthJC 5 °C/W → 1.3 W without heatsink ≈ +65 °C above ambient |
| **A5970D** (on the CD30MP3 board) | step-down, up to 1 A, input 4–36 V; **Vout = 1.235 V × (1 + R_top / R_bottom)** via divider on **FB = pin 5**; pin 1 = switch output, pin 8 = VCC, pin 7 = GND, pin 3 = INH (open = off), pin 6 = 3.3 V VREF |
| **KF50** (KFxx) | low-drop 5 V LDO, 500 mA; inhibit input only on the **SO-8** version (pin 5, TTL: VIL ≤ 0.8 V, VIH ≥ 2 V); quiescent typ. 500 µA ON, 50 µA OFF. Which level switches it off is not stated in the datasheet text – measure before relying on it |
| **AMS1117** (DevKit LDO) | quiescent current typ. **5 mA**, max 11 mA |
