# CD40USB

[← Radio overview](README.md) · [← Docs index](../README.md)

**Confidence legend:** ✅ maintainer · 🟡 community · ⚠️ our note.

| | |
|---|---|
| Maker | Delphi |
| Board | "practically identical" to CD30MP3 per maintainer ✅ ([#19](https://github.com/PNKP237/EHU32/issues/19#issuecomment-5406214570)) |
| CAN transceiver on board | TJA1043A 🟡 ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-3879508118)) |
| AUX | factory |

## Status with v0.9.5 ⚠️

- Bluetooth audio and steering-wheel buttons work.
- **Track info frequently does not show**: the CD40USB draws the AUX screen differently, so EHU32 doesn't detect "Aux". ✅ ([#26](https://github.com/PNKP237/EHU32/issues/26#issuecomment-5237600738), [#27](https://github.com/PNKP237/EHU32/issues/27))
- A **test binary** with a CD40USB-specific AUX detection is in [#27](https://github.com/PNKP237/EHU32/issues/27#issuecomment-5228237332) – it breaks detection for other radios. The next upstream release is announced to make this a Wi-Fi setting. ✅

## Installation

Same pattern as the [CD30MP3](cd30-cd30mp3.md): 7805 inside the radio (switched 12 V or CD-drive 8 V), CAN on the transceiver legs or OBD 3/11, audio on AUX. ✅ ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276))

✅ The TJA1043 has the **same SO-14 pinout as the TJA1041A**: **pin 13 = CANH, pin 12 = CANL** (pin 3 = VCC, pin 10 = VBAT for an orientation check) – see [datasheet facts](../datasheets.md#can-transceivers-inside-the-radios). Location on the CD40USB board is not documented yet.

## CD40USB-specific warnings

| Problem | Details |
|---|---|
| **Don't power EHU32 from the radio's USB port** | crashed the radio/CAN for the reporter ✅/🟡 ([#3](https://github.com/PNKP237/EHU32/issues/3)) |
| Possible ground loop / floating AUX ground | maintainer *suspected* the AUX ground may be floating or cap-coupled; test: measure voltage between AUX ground and chassis; fix: ground-loop isolator. **Not verified in the thread.** ✅(speculation) |
| Low/odd volume | set **Aux in volume** to about −5 ✅ |
| Power-off | one user needed a relay on `AR` so EHU32 turns off with the radio 🟡 ([#3](https://github.com/PNKP237/EHU32/issues/3)) |
