# CD40USB

[← Radio overview](README.md) · [← Docs index](../README.md)

**Before you start:** with firmware v0.9.5 music and steering-wheel buttons work, but the **song title often doesn't show** – the CD40USB draws its AUX screen differently ([#27](https://github.com/PNKP237/EHU32/issues/27)). For song titles, flash the **CD40USB test build** from [#27](https://github.com/PNKP237/EHU32/issues/27#issuecomment-5228237332) (it only works on CD40USB, not on other radios).

---

## Install

The CD40USB board is almost identical to the CD30 MP3 ([#19](https://github.com/PNKP237/EHU32/issues/19#issuecomment-5406214570)) – it even carries the same Delphi number **497 316 088**, and the label shows the same connector layout (AUX L/R/GND, AR, CAN H/L):

<img src="../images/community/cd40usb-label.jpg" width="600" alt="CD40USB label">

 Follow the [CD30 guide](cd30-cd30mp3.md) with these differences:

| Step | On the CD40USB |
|---|---|
| CAN | the chip is a **TJA1043** – same legs: **pin 13 → CANH, pin 12 → CANL**. Check orientation first: radio on, pin 3 ≈ 5 V, pin 10 ≈ 12 V ([datasheet](../datasheets.md#can-transceivers-inside-the-radios)). Its position on the board isn't photographed yet. |
| Power | 7805 inside the radio, fed from switched 12 V or the 8 V CD-drive supply ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276)). **Never use the radio's USB socket** – it crashed the radio ([#3](https://github.com/PNKP237/EHU32/issues/3)). |
| Audio | factory AUX input. If it sounds too loud or distorted: set the radio's **Aux in volume** to about −5. |

---

## If something's off

| Problem | Fix |
|---|---|
| No song titles | CD40USB test build from [#27](https://github.com/PNKP237/EHU32/issues/27#issuecomment-5228237332) |
| Humming | measure AC voltage between the AUX ground and the car's ground. Voltage present → put a ground-loop isolator between DAC and AUX (suspected, not confirmed, [#3](https://github.com/PNKP237/EHU32/issues/3)) |
| EHU32 stays on after the radio is off | power it through a relay on the radio's AR pin ([power, option D](../power-supply.md#option-d--relay-on-the-ar-pin)) |
