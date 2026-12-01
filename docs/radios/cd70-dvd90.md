# CD70 Navi / DVD90 Navi – install EHU32 inside the radio

[← Radio overview](README.md) · [← Docs index](../README.md)

**What you'll do:** make sure AUX works, then connect EHU32 to the radio's power, CAN and AUX input inside the radio. The DVD90 Navi works exactly the same way as the CD70 Navi ([#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3317514103)).

**Skill:** SMD soldering (0603 resistors) if your unit has no AUX yet. **You need:** multimeter, fine-tip iron, tweezers, flexible wire.

📷 **The photos for every step are in the upstream wiki:** [EHU32 installation in CD70 Navi](https://github.com/PNKP237/EHU32/wiki/Hardware-modification-%E2%80%90-EHU32-installation-in-CD70-Navi). Keep it open next to this page.

---

## Step 1 – AUX must exist

Check the radio's source menu. **AUX listed?** → go to step 2. **No AUX?** → do both parts:

**a) Add the missing parts on the board** (wiki, section "Soldering the minimal necessary components"):
1. Open the radio, remove the front panel and both CD drives, pull off the large shield on the main board.
2. Top-left under the shield: solder **2× 100 kΩ + 2× 47 kΩ** (0603) – or 33 kΩ + 39 kΩ.
3. Bottom side: solder **2× 220 nF** (or 470 nF) capacitors between the `AUX_x_CAP` and `AUX_x` pads.

**b) Switch AUX on in the software:** update the radio with the 2007/2008 Navi CD, then change the code index with OP-COM/Tech2.
> ⚠️ Burn the update CD at the **slowest speed** your burner offers – a CD burned faster than 10× can **brick the radio**. During the 10+ minute update don't start or stop the engine.

**Optional, better sound:** bypass the TDA8579 input amplifier by moving two capacitors (wiki, "Bypassing TDA8579"). Fully reversible. Recommended.

---

## Step 2 – Power

1. Build the [7805 supply](../power-supply.md#option-a--7805-inside-the-radio-recommended).
2. Feed it from the **~8 V CD-drive supply at the large ceramic capacitor on the top side** (wiki photo). It switches on with the radio.
3. Solder the 7805's metal tab to a mounting point of the radio's metal case – that's the heatsink.

## Step 3 – CAN

Next to the **TDA1040** chip are two test points (wiki photo):
- **longer track → CANH** of your CAN module
- **shorter track → CANL**

DVD90 alternative: CAN is also reachable on the underside of the harness connector ([#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3319428640)).

## Step 4 – Audio

1. Solder two film capacitors (220–470 nF) to the PCM5102A outputs.
2. Flexible wires from those capacitors to the **Aux_L** and **Aux_R** pads.
3. Audio ground to any ground point, e.g. the large square TDA8579 pad.

## Step 5 – Mount and close

1. Remove the pin headers from the modules, glue them flat on cardboard and place them between board and case – or next to the Navi drive.
2. Route the antenna out through the Navi CD slot / slit in the front panel – it must be **outside the metal case** ([#8](https://github.com/PNKP237/EHU32/issues/8)).
3. Check for shorts with the multimeter, close the radio.
4. First start: radio on, **wait 30–40 s**, pair `EHU32`, select AUX.

---

## If something's off

| Problem | Fix |
|---|---|
| "Aux" sometimes shows instead of the song, or EHU32 is unstable | update to firmware **0.9.5** or newer ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3082882751)) |
| Distortion at high volume | radio: **AUDIO → SETTINGS → Aux In volume** to 0 or lower; phone: 50–80 %, disable "absolute volume" ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3087246559)) |
| "GPS antenna error" after the install | re-seat the GPS antenna plug; one user had a faulty clone ESP32 ([#1](https://github.com/PNKP237/EHU32/issues/1)) |
