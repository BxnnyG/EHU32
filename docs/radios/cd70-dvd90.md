# CD70 Navi / DVD90 Navi – install EHU32 inside the radio

[← Radio overview](README.md) · [← Docs index](../README.md)

**What you'll do:** make sure AUX works, then connect EHU32 to the radio's power, CAN and AUX input inside the radio. The DVD90 Navi works exactly the same way as the CD70 Navi ([#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3317514103)).

**Skill:** SMD soldering (0603 resistors) if your unit has no AUX yet. **You need:** multimeter, fine-tip iron, tweezers, flexible wire.

📷 Photos on this page: PNKP237 (EHU32 author), from the upstream wiki [EHU32 installation in CD70 Navi](https://github.com/PNKP237/EHU32/wiki/Hardware-modification-%E2%80%90-EHU32-installation-in-CD70-Navi).

---

## Step 1 – AUX must exist

Check the radio's source menu. **AUX listed?** → go to step 2. **No AUX?** → do both parts:

**a) Add the missing parts on the board** (wiki, section "Soldering the minimal necessary components"):
1. Open the radio, remove the front panel and both CD drives, pull off the large shield on the main board.
2. Top-left under the shield: solder **2× 100 kΩ + 2× 47 kΩ** (0603) – or 33 kΩ + 39 kΩ.

   <img src="https://github.com/user-attachments/assets/940e7b67-6976-429c-9733-e7bbeefcca83" width="600" alt="CD70 resistor pads under the shield">

3. Put the shield back. Bottom side: solder **2× 220 nF** (or 470 nF) capacitors between the `AUX_x_CAP` and `AUX_x` pads.

   <img src="https://github.com/user-attachments/assets/e122452b-d673-4c9d-9179-dbee8b017aca" width="600" alt="CD70 AUX capacitor pads on the bottom side">

**b) Switch AUX on in the software:** update the radio with the 2007/2008 Navi CD, then change the code index with OP-COM/Tech2.
> ⚠️ Burn the update CD at the **slowest speed** your burner offers – a CD burned faster than 10× can **brick the radio**. During the 10+ minute update don't start or stop the engine.

**Optional, better sound:** bypass the TDA8579 input amplifier. Heat the two marked capacitors with plenty of solder, slide them off with tweezers and park one side on a ground point. Fully reversible. Recommended.

<img src="https://github.com/user-attachments/assets/74aaab14-cbec-41c7-b5ec-a16601e91370" width="600" alt="TDA8579 bypass – capacitors to move">

---

## Step 2 – Power

1. Build the [7805 supply](../power-supply.md#option-a--7805-inside-the-radio-recommended).
2. Feed it from the **~8 V CD-drive supply at the large ceramic capacitor on the top side**. It switches on with the radio and off a while after.

   <img src="https://github.com/user-attachments/assets/fc363e09-9d12-46a6-a43d-c62a5db395d9" width="420" alt="CD70 8 V tap point">
3. Solder the 7805's metal tab to a mounting point of the radio's metal case – that's the heatsink.

## Step 3 – CAN

Next to the **TDA1040** chip are two test points:
- **longer track → CANH** of your CAN module
- **shorter track → CANL**

<img src="https://github.com/user-attachments/assets/ee2cff82-e799-4dcd-bb65-3904cc38919e" width="600" alt="CD70 CAN test points next to the TDA1040">

**Alternative – the CAN chip on the underside:** the **TJA1040T** (SO-8): **pin 7 = CANH, pin 6 = CANL** ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-3008145514)).

<img src="../images/cd70/cd70-can-tja1040t-underside.jpg" width="600" alt="CD70 TJA1040T on the underside with CANH/CANL marked">

DVD90 alternative: CAN is also reachable on the pins of the harness connector, seen from the underside of the board ([#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3319428640)):

<img src="../images/cd70/dvd90-harness-can-underside.jpg" width="480" alt="DVD90 harness connector underside with CANH and CANL marked">

> ⚠️ **Use thin flexible wire and fix it with glue.** Pulling on a stiff wire rips the vias out of the board – one user lost the CAN connection this way and later shorted CANH to CANL, after which the radio's media functions stopped working ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-3032972484)).
>
> <img src="../images/community/warning-ripped-vias.jpg" width="260" alt="Ripped-off vias next to the CAN chip">

## Step 4 – Audio

1. Solder two film capacitors (220–470 nF) to the PCM5102A outputs.
2. Flexible wires from those capacitors to the **Aux_L** and **Aux_R** pads.
3. Audio ground to any ground point, e.g. the large square TDA8579 pad.

## Step 5 – Mount and close

1. Remove the pin headers from the modules, glue them flat on cardboard and place them between board and case – or next to the Navi drive.

   <img src="https://github.com/user-attachments/assets/37ccb7d8-5ab1-4061-a2cf-0cbb79a2e941" width="420" alt="EHU32 modules flat on cardboard inside the CD70">
2. Route the antenna out through the Navi CD slot / slit in the front panel – it must be **outside the metal case** ([#8](https://github.com/PNKP237/EHU32/issues/8)).

   Tip: a community member designed a 3D-printed case that fits CD70 and DVD90 and keeps the modules off the board ([#16](https://github.com/PNKP237/EHU32/issues/16)):

   <img src="../images/community/cd70-dvd90-3d-enclosure.jpg" width="420" alt="3D-printed EHU32 enclosure in a CD70/DVD90">

   <img src="https://github.com/user-attachments/assets/3401baf1-f722-4b8d-9d07-be2c5e75b136" width="420" alt="Antenna routed through the CD70 front panel">
3. Check for shorts with the multimeter, close the radio.
4. First start: radio on, **wait 30–40 s**, pair `EHU32`, select AUX.

---

## If something's off

| Problem | Fix |
|---|---|
| "Aux" sometimes shows instead of the song, or EHU32 is unstable | update to firmware **0.9.5** or newer ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3082882751)) |
| Distortion at high volume | radio: **AUDIO → SETTINGS → Aux In volume** to 0 or lower; phone: 50–80 %, disable "absolute volume" ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-3087246559)) |
| "GPS antenna error" after the install | re-seat the GPS antenna plug; one user had a faulty clone ESP32 ([#1](https://github.com/PNKP237/EHU32/issues/1)) |
