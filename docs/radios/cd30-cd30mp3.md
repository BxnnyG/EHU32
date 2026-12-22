# CD30 / CD30 MP3 – install EHU32 inside the radio

[← Radio overview](README.md) · [← Docs index](../README.md)

**What you'll do:** connect EHU32 to the radio's own CAN chip, its power supply and its AUX input, so everything sits invisibly inside the radio and switches on and off with it.

**Time:** 2–3 hours · **Skill:** fine soldering on SMD chip legs · **You need:** multimeter, fine-tip soldering iron, flux, thin flexible wire (0.14 mm² / AWG26), kapton tape or hot glue, DIN radio release keys.

> **Not comfortable soldering on chip legs?** Use the [external install](../getting-started.md#route-1-external-no-soldering-in-the-radio) instead – OBD socket + AUX socket, no radio disassembly. It works with the CD30 MP3 just as well.

**The whole install on two pages** – [printable PDF](../../EHU32_wiring_CD30MP3.pdf):

1. **Overview** – boxes A–D show *where* on the board, wires show what goes to which module:

   ![Where to solder on the CD30 MP3 – overview](../images/cd30mp3/cd30mp3-solder-map.jpg)

2. **Close-ups** – the exact leg / via / tab for A–D:

   ![Exact solder points on the CD30 MP3](../images/cd30mp3/cd30mp3-solder-closeups.jpg)

Sources for everything on this page: upstream issues [#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276) (reference install by the EHU32 author), [#15](https://github.com/PNKP237/EHU32/issues/15), [#21](https://github.com/PNKP237/EHU32/issues/21), [#23](https://github.com/PNKP237/EHU32/issues/23), the [datasheets](../datasheets.md) and photos of a CD30 MP3 board (marking `28133812 B`).

---

## Step 0 – Prepare

**Check that you have this radio.** Front panel and the label on the radio's case:

| Front | Label (part of it) |
|---|---|
| ![CD30 MP3 front](../images/cd30mp3/cd30mp3-front.jpg) | ![CD30 MP3 label](../images/cd30mp3/cd30mp3-label-id.jpg) |

This guide was made with a **Delphi-Grundig CD30 MP3, 497 316 088 / GM 13289932, built 2008** – the same model EHU32 was developed on ([#20](https://github.com/PNKP237/EHU32/issues/20#issuecomment-3711117011)).

> **Two board generations exist.** Later units say only "DELPHI" on the label and carry a different GM number (e.g. 13466749, built 2012) and a **SAF7741** DSP instead of the **SAF7730**. Part positions on those boards can differ, and one user reported problems with SAF7741 units ([#3](https://github.com/PNKP237/EHU32/issues/3)). Have a later unit? Compare carefully and please share photos.
>
> | Later label (serials blurred) | DSP chip: 2008 vs. later board |
> |---|---|
> | ![CD30 MP3 2012 label](../images/cd30mp3/cd30mp3-label-2012-variant.jpg) | ![SAF7730 vs SAF7741](../images/cd30mp3/cd30mp3-dsp-variants.jpg) |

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
| 7 | power amplifier ICs on the heatsink | – |
| **8** | orange ring coil + big capacitor | Step 2 – power (candidate) |
| 9 | CD drive connector | Step 2 – power (candidate) |
| 10 | front panel ribbon cable | – |
| **11** | **AUX vias** (position transferred from the reference install, approx.) | **Step 3 – audio** |
| 12 | rear connector (car harness plug) | Step 3 – AUX pin check |

Close-ups: [overview without labels](../images/cd30mp3/cd30mp3-top-overview.jpg) · [A5970D area](../images/cd30mp3/cd30mp3-a5970d-detail.jpg)

---

## Step 1 – CAN: two wires to the TJA1041AT

Find the chip: left of the blue "470" coil.

![TJA1041AT, A5970D and SOT-223 on the CD30 MP3](../images/cd30mp3/cd30mp3-macro-annotated.jpg)

![TJA1041AT pinout on the CD30 MP3 board](../images/cd30mp3/cd30mp3-tja1041-pinout.jpg)

**Solder:**

| Wire from your CAN module | to TJA1041AT leg |
|---|---|
| **CANH** | **pin 13** (in the photo: lower row, 2nd leg from the right) |
| **CANL** | **pin 12** (in the photo: lower row, 3rd leg from the right) |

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
| **Tab of the SOT-223 "DA3664"** above the TJA1041AT (photo above) – most likely the "SOT-223" from the reference install ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276)) | look for ~12 V | must be 0 V |
| CD drive connector (#9), each pin | look for ~8 V | must be 0 V |
| Tab of each SOT-223 regulator on the board | look for ~12 V | must be 0 V |
| Output side of the blue "470" coil (#2) | note the value | note the value |
| Big capacitor next to the ring coil (#8) | ~12 V | if still 12 V → **permanent**, don't use |

**Use the first point that reads 8–14 V with the radio on and 0 V with it off.** Then do a crank test: radio on, start the engine – the voltage must stay above 7 V.

> The A5970D's output could also be calculated from the two resistors on its FB pin (`Vout = 1.235 V × (1 + R_top / R_bottom)`, [datasheet](../datasheets.md#regulators)) – but their codes aren't readable on the photos. Measure instead.

Solder the 7805 tab to the radio's metal case – it gets warm.

---

## Step 3 – Audio: connect the DAC output

Wire colours as in the reference install: **white = left, red = right, black = audio ground.**

**Option A – your car has an AUX socket in the console (easiest):** plug a 3.5 mm cable from the PCM5102 jack into it. Done, no soldering.

**Option B – inside the radio (as in the reference install):** solder to the three **AUX vias** right of the DSP chip (#11 in the board photo):

![AUX vias on the CD30 MP3](../images/cd30mp3/cd30mp3-aux-vias.jpg)

| Via | Wire | from the PCM5102A |
|---|---|---|
| white marker | **AUX L** | L out |
| black marker | **audio GND** | GND |
| red marker | **AUX R** | R out |

1. Find the spot: right of the large DSP chip, between rows of small resistors labelled `221` and `332` (compare the close-up).
2. ⚠️ **Measure first:** the two signal vias must beep (continuity) to AUX L / AUX R on the rear connector (see below), the ground via to the radio's case.
3. Solder thin flexible wires, fix them with a dot of hot glue.

**Where AUX sits on the rear connector** – handy for the continuity check, or to connect without opening the radio. The label on the radio's case shows the layout:

| Label on the case | Rear connector (same orientation – fuse on the right) |
|---|---|
| ![Connector pinout on the label](../images/cd30mp3/cd30mp3-label-pinout.jpg) | ![CD30 MP3 rear connector](../images/cd30mp3/cd30mp3-rear-connector.jpg) |

- **AUX L, AUX R, AUX GND** are in the **small lower connector row**, right group.
- Those pins are also reachable from the car side: an AUX cable can be connected into the harness there.

Same label, also useful: **AR** (amplifier remote – 12 V only while the radio is on → [power option D](../power-supply.md#option-d--relay-on-the-ar-pin)), **CAN H / CAN L**, **+12V**, **GND** – all in the big upper block.

**Avoid distortion:** the PCM5102 outputs up to 2.1 V, which can overdrive the CD30's AUX input. Set your phone to **50–80 % volume** and turn the radio's **Aux in volume** down a step if it still distorts.

---

## Step 4 – Mount and close

1. Remove the pin headers from the modules and glue them flat on cardboard or perfboard – or use a 3D-printed case. **Nothing may touch the radio board.**
2. Route the antenna **out of the metal case** – inside the case Bluetooth range collapses (a board without antenna connector reached only ~30 cm, [#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2660984560)). The reference install puts it between the front-panel board and the front panel:

   <img src="../images/community/antenna-front-panel.jpg" width="420" alt="Antenna between front-panel board and front panel">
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

## Field notes from a real install (December 2026)

Learned on a 2008 Delphi-Grundig CD30 MP3 in an Astra H with the three-line display, over about a week of daily driving with a serial log running. Useful if something "almost works".

**Before you blame the hardware**

| What you see | What it really is | What to do |
|---|---|---|
| Only key 8 seems to work | The number keys need a **long press** (about 0.5 s, key 8 even 5 s, key 9 10 s). A short tap does nothing. | Hold the key and count. |
| Display shows the song, but steering wheel ▲▼ and the radio's ◀ ▶ do nothing | This radio reports AUX as `05 08` on CAN ID `541`; the newer ESP-IDF test firmware only accepted `05 07`, so EHU32 never thought AUX was active. | Fixed in a pending upstream pull request. The Arduino v0.9.5 release does not poll the source and is not affected. |
| Music stutters, phone keeps disconnecting (Android, newer firmware) | AAC needs about 50 KB of extra RAM; an ESP32 without PSRAM then runs out of memory. | Use SBC only: turn off "HD audio" for EHU32 in the phone's Bluetooth settings, or build without AAC. SBC at bitpool 53 sounds the same through the factory speakers. |
| Display freezes on "Aux" for minutes, or EHU32 restarts by itself while driving | Two firmware bugs in the CAN code (a lost "sent" confirmation and a watchdog woken early). | Fixed in pending upstream pull requests. |
| Soft crackle at high volume | The DAC output is hot for the CD30's AUX input. | Phone at 50–80 %, or lower the output by about 6 dB in firmware. |

**What the display can show**

- Only the **middle line** belongs to EHU32 – the song title, **15 characters** visible. Album and artist are sent but not shown. The top line (clock, outside temperature) and the bottom line (board computer) belong to the car.
- `°` works. Unicode arrows (↑ ↓ ⇧ …) do not: the display then leaves the whole line empty. Stick to plain ASCII.
- The radio repeats its own "Aux" text every 5 s. When it shows its **sound menu**, the text arrives with field ID `B0` – that is how firmware can tell the menu apart from the AUX screen. The SOUND key itself is not on the CAN bus.

**Bluetooth inside the metal case**

The ESP32 DevKit (PCB antenna) sat inside the closed radio here. The signal was good enough in the cabin once AAC was off, but an antenna led out of the case (see Step 4) is still the safer choice.

**What is on the MS-CAN (read-only)**

Speed, RPM, coolant temperature, range, outside temperature, date/time and the radio's active source are all readable on the MS-CAN; cruise control, fuel level and the odometer are not (they are on the engine bus). The details went to the [Car-CAN-Message-DB](https://github.com/JJToB/Car-CAN-Message-DB/pull/9).

---

## The reference install

This is how the EHU32 author built it into his CD30 MP3 ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2121866276)):

![Reference install in a CD30 MP3](../images/cd30mp3/cd30mp3-reference-install.jpg)

- CAN: two wires on the **TJA1041AT** legs (step 1)
- AUX: three wires on the **AUX vias** (step 3)
- Modules flat on an insulating board in the middle of the radio
- 7805 with capacitors screwed to the chassis at the bottom right (step 2)
- The thin black cable is the **antenna**, led out of the case at the top

## Help wanted

Missing to make this guide complete – see the [research to-do](../research-todo.md):

- [ ] Voltages at the power candidates, especially the DA3664 tab (radio on/off)
- [ ] Confirm the AUX via positions on a second board (continuity check)
- [ ] Photo of the board's bottom side (needs the metal bottom plate removed)
- [ ] Orientation check of the TJA1041AT (pin 3 / pin 10)
