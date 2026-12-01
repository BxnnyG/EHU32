# Getting started

[← Docs index](README.md)

You want Bluetooth music in your Astra H / Zafira B / Corsa D / Vectra C / Signum, with the song title on the original display and the steering-wheel buttons working. Follow these steps in order.

---

## 1. Check your car (5 minutes)

- [ ] Your radio is a **CD30 MP3, CD30, CD70 Navi or DVD90 Navi**. (CD40USB / DVD100: music works, song titles need a test build. CDC40: not yet.) → [radio overview](radios/README.md)
- [ ] The radio has an **AUX** source – an AUX entry in the source menu or an AUX socket in the console. CD70 Navi: maybe not, [check here](radios/cd70-dvd90.md#step-1--aux-must-exist).
- [ ] The car has the factory display (CID / GID / BID / TID) that shows the radio station.
- [ ] You have the radio code, just in case.

## 2. Choose how to install

### Route 1: external, no soldering in the radio

![OBD-II socket](images/obd2-socket.svg)

- **CAN:** two wires from the OBD socket under the dashboard: **pin 3 → CAN-H**, **pin 11 → CAN-L** of your CAN module.
- **Audio:** 3.5 mm cable from the PCM5102 jack into the car's AUX socket.
- **Power:** a 5 V USB car charger to test; for daily use a buck module on a 12 V wire that switches off with the car ([power](power-supply.md)).

Good for: trying EHU32 out, cars with an AUX socket, people who don't want to open the radio.

### Route 2: inside the radio

Everything sits invisibly in the radio and switches on/off with it. Needs fine soldering.

Guides: [CD30 / CD30 MP3](radios/cd30-cd30mp3.md) · [CD70 / DVD90 Navi](radios/cd70-dvd90.md) · [CD40USB](radios/cd40usb.md)

**Tip:** start with Route 1. When everything works, move it into the radio.

## 3. Buy the parts

| Qty | Part | ≈ Price* |
|---|---|---|
| 1 | ESP32 dev board with a **genuine Espressif module** and antenna connector – e.g. **WeAct ESP32 D0WD v3** | 5–10 € |
| 1 | IPEX/U.FL antenna | 1–3 € |
| 1 | PCM5102A module (purple, with H1L–H4L pads on the back) | 2–4 € |
| 1 | CAN module: MCP2551 or TJA1050 | 1–3 € |
| 1 set | L7805CV (TO-220) + 470 µF/25 V + 1000 µF/10 V + 220 µF/10 V + 2× 100 nF – **or** a 5 V buck module | 1–3 € |
| – | thin flexible wire, heat shrink, kapton tape | |

*rough online prices, not checked.

Tools: soldering iron with fine tip, **multimeter (you'll need it)**, flux.

Why exactly these parts: [wiring → parts list](wiring.md#parts-list).

## 4. Build & test on the desk

1. On the PCM5102 board: **remove the solder from pad H3L**, leave the others ([how](wiring.md#step-1--set-the-pcm5102a-jumpers)).
2. Wire the three modules as in the [wiring diagram](wiring.md).
3. Flash the firmware ([firmware](firmware.md)).
4. Without a car EHU32 goes to sleep right away – that's normal, it waits for the car.

## 5. In the car

1. Connect CAN, audio and power. Switch the radio on.
2. **Wait 30–40 seconds** on the very first start – EHU32 learns your display.
3. Pair `EHU32` on your phone, select AUX on the radio, play music.
4. Phone volume **50–80 %**, adjust the volume with the radio knob.

Something doesn't work → [troubleshooting](troubleshooting.md).
