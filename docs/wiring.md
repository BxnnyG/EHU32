# Wiring

[← Docs index](README.md)

**What you'll do:** connect the ESP32, the PCM5102A DAC and the CAN module to each other, then to the car.

![Wiring with real modules](images/wiring-modules-photo.jpg)

*Module wiring from the upstream [`EHU32_wiring.pdf`](../EHU32_wiring.pdf). Schematic version incl. the optional GPIO27: [wiring-overview.svg](images/wiring-overview.svg).*

---

## Parts list

| Part | Buy this | Why |
|---|---|---|
| ESP32 | **Classic ESP32** dev board with antenna connector, **"Espressif" etched on the metal shield** – e.g. **WeAct Studio ESP32 D0WD v3** | Only the classic ESP32 has Bluetooth audio (A2DP). S2/S3/C3/C6 don't. |
| Antenna | IPEX/U.FL antenna (an old laptop antenna works) | The radio's metal case blocks Bluetooth – the antenna goes outside. |
| DAC | **PCM5102A** module, purple, with pads H1L–H4L on the back | Converts the digital audio for the radio's AUX input. |
| CAN module | **MCP2551** or **TJA1050** | Proven in many installs. Details: [CAN module choice](#can-transceiver-choice). |
| Power | L7805 + capacitors, or a 5 V buck module | See [power supply](power-supply.md). |
| Wire | thin **flexible** stranded wire (0.14 mm² / AWG26) | Stiff wire pulls solder pads off the radio board. |

**Don't buy:**
- boards labelled **"ESP32-WROOM-32E"** from unknown sellers – many are clones that make audio stutter, especially with iPhones ([#6](https://github.com/PNKP237/EHU32/issues/6#issuecomment-2832689709))
- **"ESP-32S"** boards ([#6](https://github.com/PNKP237/EHU32/issues/6))
- cheap **SN65HVD230** modules – several were fakes that didn't work ([#20](https://github.com/PNKP237/EHU32/issues/20#issuecomment-3764542392))

---

## Step 1 – Set the PCM5102A jumpers

![PCM5102A jumpers](images/pcm5102-jumpers.jpg)

Turn the DAC board over:

1. **H1L, H2L, H4L:** leave them bridged (solder blob to the "L" side) – that's the factory state on most boards.
2. **H3L: remove the solder** so the pads are open. EHU32 controls this signal (mute) itself.
3. Front side, pad next to **SCK**: bridge it with solder (connects SCK to GND).
4. Check with the multimeter: H3L must **not** beep.

---

## Step 2 – Connect the DAC to the ESP32

| ESP32 pin | → PCM5102A pin |
|---|---|
| GPIO26 | BCK |
| GPIO25 | LCK |
| GPIO22 | DIN |
| GPIO23 | XSMT (the H3L signal) |
| VIN (5 V) | VIN |
| GND | GND |

Keep BCK, LCK and DIN **short and about the same length** ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2041044828)).

---

## Step 3 – Connect the CAN module to the ESP32

| ESP32 pin | → CAN module pin |
|---|---|
| GPIO5 | TXD / CTX |
| GPIO4 | RXD / CRX |
| VIN (5 V) | VCC |
| GND | GND |

Leave all other ESP32 pins free – especially GPIO0, 2, 12, 15, TX0, RX0 and EN. Tying them to anything can make the ESP32 start in flash mode ([#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2800013523)).

---

## Step 4 – Connect the CAN module to the car

Connect **CANH** and **CANL** of the CAN module to **one** of these places:

| Where | CANH | CANL | Guide |
|---|---|---|---|
| **OBD socket** under the dashboard | **pin 3** | **pin 11** | picture below |
| CD30 / CD30 MP3 board | TJA1041AT pin 13 | TJA1041AT pin 12 | [CD30 guide](radios/cd30-cd30mp3.md#step-1--can-two-wires-to-the-tja1041at) |
| CD40USB board | TJA1043 pin 13 | TJA1043 pin 12 | [CD40USB](radios/cd40usb.md) |
| CD70 / DVD90 Navi board | test point on the longer track next to the TDA1040 – or TJA1040T pin 7 (underside) | shorter track – or TJA1040T pin 6 | [CD70 guide](radios/cd70-dvd90.md#step-3--can) |

![OBD-II socket](images/obd2-socket.svg)

No extra resistor is needed – the car's bus is already terminated.

**Check it:** radio on → both wires show **about 2.5 V** against the car's ground. If the radio, display or climate panel act up after connecting, CANH and CANL are probably swapped – swap them.

---

## Step 5 – Power and audio out

1. **5 V supply** to VIN/GND of all three boards → [power supply](power-supply.md).
2. **Audio:** PCM5102A output → radio AUX input. White = left, red = right, black = audio ground.
   - Only into the AUX input or active speakers. **No headphones** – the DAC needs at least 1 kΩ load and can be damaged ([datasheet](datasheets.md#pcm5102a), [#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3395278375)).
   - Only **one** source on the AUX input – remove any other Bluetooth/AUX adapter ([#1](https://github.com/PNKP237/EHU32/issues/1)).

---

## Background (optional reading)

### CAN transceiver choice

| Module | Supply | Signal to the ESP32 | Verdict |
|---|---|---|---|
| **MCP2551** | 5 V | 5 V | used in the original build since 2024, works |
| **TJA1050** | 5 V | 5 V | works for users |
| **TJA1051T/3** | 5 V + VIO = 3.3 V | 3.3 V | electrically the cleanest choice |
| SN65HVD230 | 3.3 V only | 3.3 V | fine if genuine – many modules on the market are fakes |

Why "cleanest": the ESP32 inputs are rated for max ≈ 3.6 V ([datasheet](datasheets.md#esp32)), but MCP2551/TJA1050 send 5 V into GPIO4. In practice this has worked for years in many cars. If you want to be on the safe side: use a TJA1051T/3 with VIO on 3.3 V, or put a divider on the RXD line (1 kΩ in series, 2 kΩ to GND).

### GPIO27 – `PCM_ENABLE` (optional)

You can leave GPIO27 unconnected – the standard wiring doesn't use it.

The firmware sets GPIO27 **HIGH while sleeping** and **LOW once the car is awake**. Advanced builds can use that to save standby current:
- switch the DAC's supply with a small LDO that has an enable/inhibit input (e.g. ST KF50 in SO-8 – check which level switches it off, the datasheet doesn't say it clearly), or
- put an SN65HVD230 into standby via its Rs pin (pin 8: LOW = active, high = standby). Most SN65HVD230 modules tie Rs to GND – that trace would have to be cut.

