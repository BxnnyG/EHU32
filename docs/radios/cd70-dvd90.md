# CD70 Navi / DVD90 Navi – internal installation

[← Radio overview](README.md) · [← Docs index](../README.md)

**Confidence legend:** ✅ maintainer · 🟡 community · ⚠️ our note.

The CD70 Navi (Siemens VDO / Continental) is the maintainer's daily driver and the best-documented install. **The authoritative step-by-step with photos is the upstream wiki:**

➡️ [Hardware modification – EHU32 installation in CD70 Navi](https://github.com/PNKP237/EHU32/wiki/Hardware-modification-%E2%80%90-EHU32-installation-in-CD70-Navi)

This page summarises it and adds what the issues found later.

---

## DVD90 Navi = same procedure

The maintainer is "relatively sure" DVD90 Navi is hardware-identical to CD70 Navi for this purpose ✅ ([#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3317514103)), and community members built EHU32 into both 🟡 ([#16](https://github.com/PNKP237/EHU32/issues/16)). CAN is also reachable on the underside of the DVD90 harness connector ✅ ([#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3319428640)).

---

## Step 1 – AUX must exist

Not every CD70 has AUX enabled. Two parts are needed:

1. **Hardware**: populate 2× 100k + 2× 47k 0603 resistors (or 33k + 39k) on the top-left of the main board under the shield, and 2× 220 nF (or 470 nF) capacitors on the bottom side (pads `AUX_x_CAP` → `AUX_x`). ✅ (wiki, with photos)
2. **Software/coding**: update with the 2007/2008 Navi CD and set a different code index (OP-COM/Tech2 or the maintainer's ESP32 sketch). ✅ (wiki)
   > ⚠️ Burn the CD-R at the **lowest speed** (> 10× → unreadable → **bricked unit**). Don't start/stop the engine during the ≥ 10-minute update.

**Better audio:** bypass the TDA8579 input amplifier by moving two caps (fully reversible). Maintainer strongly recommends it for dynamic range ✅; one user reported it removed distortion 🟡 ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3094569006)).

## Step 2 – power

- Source: the **~8 V CD-drive rail** at the large ceramic capacitor on the top side – switched on with the radio, off some time after. ✅
- Regulator: 7805 with capacitors, tab soldered to a chassis mounting point as heatsink ✅ → [power-supply.md](../power-supply.md#option-a--7805-inside-the-radio-recommended)

## Step 3 – CAN

Two test points/vias next to the **TDA1040**: the **longer track is CAN-H, the shorter CAN-L**. ✅ (wiki photo)

## Step 4 – audio

Film caps on the PCM5102 board, then flexible wires to the `Aux_L` / `Aux_R` pads; audio ground to any ground point, e.g. the large square TDA8579 pad. ✅ (wiki)

## Step 5 – mounting & antenna

Modules flat on cardboard between PCB and chassis, or vertical beside the Navi drive, or replace the Navi drive if you don't need navigation. Antenna through the Navi CD slot / slit in the front panel – it must leave the steel cage. ✅ (wiki, [#8](https://github.com/PNKP237/EHU32/issues/8))

---

## Known CD70/DVD90 notes

| Note | Source |
|---|---|
| Use firmware **≥ 0.9.5** – earlier versions sometimes showed "Aux" or were unstable with CD70 | ✅ [#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3082882751), [#7](https://github.com/PNKP237/EHU32/issues/7) |
| "GPS antenna error" after install → check the antenna plug; one user traced it to a faulty clone ESP32 | ✅/🟡 [#1](https://github.com/PNKP237/EHU32/issues/1) |
| Distortion at high volume: set **AUDIO → SETTINGS → Aux In volume** to 0 or lower; disable "absolute volume" on the phone | ✅ [#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3087246559) |
| CD70/DVD90/CD40/DVD100 draw the AUX screen differently than CD30 → upcoming releases add menu-based AUX detection | ✅ [#23](https://github.com/PNKP237/EHU32/issues/23) |
| 3D-printed enclosure that fits CD70/DVD90 exists (design not published yet) | 🟡 [#16](https://github.com/PNKP237/EHU32/issues/16) |
