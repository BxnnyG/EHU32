# CD30 / CD30 MP3 – install EHU32 inside the radio

[← Radio overview](README.md) · [← Docs index](../README.md)

**What you'll do:** connect EHU32 to the radio's own CAN chip, its power supply and its AUX input, so everything sits invisibly inside the radio and switches on and off with it.

**Time:** 2–3 hours · **Skill:** fine soldering on SMD chip legs · **You need:** multimeter, fine-tip soldering iron, flux, thin flexible wire (0.14 mm² / AWG26), kapton tape or hot glue, DIN radio release keys.

> **Not comfortable soldering on chip legs?** Use the [external install](../getting-started.md#route-1-external-no-soldering-in-the-radio) instead – OBD socket + AUX socket, no radio disassembly. It works with the CD30 MP3 just as well.

Sources for everything on this page: upstream issues [#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276) (reference install by the EHU32 author), [#15](https://github.com/PNKP237/EHU32/issues/15), [#21](https://github.com/PNKP237/EHU32/issues/21), [#23](https://github.com/PNKP237/EHU32/issues/23), the [datasheets](../datasheets.md) and photos of a CD30 MP3 board (marking `28133812 B`).

---

## Step 0 – Prepare

1. Have your **radio code** ready – some cars ask for it after the radio was unplugged.
2. Build and test EHU32 on the desk first ([getting started](../getting-started.md#4-build--test-on-the-desk)). Only move it into the radio once it works.
3. Pull the radio with the DIN release keys and unplug it. The empty bay:

   ![Astra H radio bay](../images/cd30mp3/astra-h-radio-bay.jpg)

4. Remove the radio's top cover. You now see this board:

![CD30 MP3 top side, annotated](../images/cd30mp3/cd30mp3-top-annotated.jpg)

| # | Part | You need it for |
|---|---|---|
| **1** | **TJA1041AT** CAN chip | **Step 1 – CAN** |
| **2** | A5970D regulator + blue "470" coil | Step 2 – power (candidate) |
| 3 | NXP DSP chip | – |
| 4 | NEC microcontroller | – |
| 5, 6 | tuner, antenna sockets | – |
| 7 | rear connectors (harness) | Step 3 – audio |
| **8** | orange ring coil + big capacitor | Step 2 – power (candidate) |
| 9 | CD drive connector | Step 2 – power (candidate) |
| 10 | front panel ribbon cable | – |

Close-ups: [overview without labels](../images/cd30mp3/cd30mp3-top-overview.jpg) · [A5970D area](../images/cd30mp3/cd30mp3-a5970d-detail.jpg)

---

## Step 1 – CAN: two wires to the TJA1041AT

![TJA1041AT pinout on the CD30 MP3 board](../images/cd30mp3/cd30mp3-tja1041-pinout.jpg)

**Solder:**

| Wire from your CAN module | to TJA1041AT leg |
|---|---|
| **CANH** | **pin 13** (2nd leg from the top on the right side in the photo) |
| **CANL** | **pin 12** (3rd leg from the top on the right side) |

**Before you solder – check the chip orientation (2 minutes):**

1. Plug the radio back in, switch it on.
2. Black probe on the metal case. Red probe on **pin 3** → must show **about 5 V**.
3. Red probe on **pin 10** → must show **about 12 V** (battery voltage).
4. Both match? The photo orientation is correct – solder to 13 and 12. They don't match? Stop and post a photo of your board.

**Solder tips:** tin the wire end, add flux to the leg, touch briefly. Fix the wires with kapton tape or a dot of hot glue right next to the chip – a pulled wire rips the leg's pad off the board.

**Test:** radio on, both pins 12 and 13 show **about 2.5 V** against the case.

---

## Step 2 – Power: build a 5 V supply from the radio

EHU32 needs 5 V. **Don't take it from a radio rail directly** – build your own 5 V from a voltage that switches with the radio:

1. Build the [7805 supply](../power-supply.md#option-a--7805-inside-the-radio-recommended): 7805 (TO-220) with 470 µF + 100 nF at the input, 1000 µF + 100 nF at the output, 220 µF on the PCM5102 board.
2. Feed it from a point that has **8–14 V while the radio is on and 0 V when it's off.**

**Finding that point** (not yet confirmed on this board – please help, see [to-do](../research-todo.md)):

| Try this point | Measure: radio ON | radio OFF (key out, wait 2 min) |
|---|---|---|
| CD drive connector (#9), each pin | look for ~8 V | must be 0 V |
| Tab of each SOT-223 regulator on the board | look for ~12 V | must be 0 V |
| Output side of the blue "470" coil (#2) | note the value | note the value |
| Big capacitor next to the ring coil (#8) | ~12 V | if still 12 V → **permanent**, don't use |

**Use the first point that reads 8–14 V with the radio on and 0 V with it off.** Then do a crank test: radio on, start the engine – the voltage must stay above 7 V.

> Tip for #2: you can calculate the A5970D's output without measuring. Read the two small resistors next to it and use `Vout = 1.235 V × (1 + R_top / R_bottom)` ([datasheet](../datasheets.md#regulators)).

Solder the 7805 tab to the radio's metal case – it gets warm.

---

## Step 3 – Audio: connect the DAC output

Wire colours as in the reference install: **white = left, red = right, black = audio ground.**

**Option A – your car has an AUX socket in the console (easiest):** plug a 3.5 mm cable from the PCM5102 jack into it. Done, no soldering.

**Option B – inside the radio:** the reference install solders to the radio's internal AUX vias. Their position on this board is not documented yet. To find them:

1. Radio out of the car, multimeter on continuity (beep).
2. Find the AUX pins on the rear connector (#7) – if your car has an AUX socket: beep from its tip/ring/sleeve to the harness, then to the radio's connector pins.
3. Follow those pins into the board and pick the nearest via or pad.

**Avoid distortion:** the PCM5102 outputs up to 2.1 V, which can overdrive the CD30's AUX input. Set your phone to **50–80 % volume** and turn the radio's **Aux in volume** down a step if it still distorts.

---

## Step 4 – Mount and close

1. Remove the pin headers from the modules and glue them flat on cardboard or perfboard – or use a 3D-printed case. **Nothing may touch the radio board.**
2. Route the antenna **out of the metal case** (e.g. through a slot in the front panel) – inside the case Bluetooth range collapses.
3. Check with the multimeter that nothing is shorted, then close the radio.
4. First start: radio on, **wait 30–40 s**, then pair `EHU32` and select AUX.

---

## Using EHU32 with a CD30 MP3

| You want to… | Do this |
|---|---|
| change bass/treble/balance | press **SOUND twice** (the first press is swallowed by EHU32) |
| open the audio menu when it seems locked | hold **9** for 1 s (EHU32 stops writing to the screen), then open the menu |
| fix ◀ ▶ buttons on the radio skipping the wrong way | some CD30 MP3 units are wired reversed – use the "reverse" test build from [#15](https://github.com/PNKP237/EHU32/issues/15) |
| fix FM not working after the install | check the antenna plug and look for cracked solder joints – EHU32 doesn't touch the tuner |

---

## Help wanted

Missing to make this guide complete – see the [research to-do](../research-todo.md):

- [ ] Photo of the board's bottom side
- [ ] Voltages at the power candidates (radio on/off)
- [ ] Position of the AUX vias
- [ ] Orientation check of the TJA1041AT (pin 3 / pin 10) on a second board
