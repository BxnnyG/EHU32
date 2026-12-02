# Research to-do: datasheets & measurements

[← Docs index](README.md) · [Documentation audit](doc-audit.md)

This is the open work list behind every ⚠️ marker in the docs. Each item links to where the result will be used. **Status:** ⬜ open · 🔄 in progress · ✅ done (result entered + docs updated).

---

## A. Datasheets

**A1–A11 done** (2026-11-30): extracted facts are in [datasheet facts](datasheets.md). Open: only the KF50 inhibit polarity (not in the datasheet text → measure if you use it).

We **link** to vendor datasheets instead of committing the PDFs (vendor terms usually allow download, not redistribution). The relevant facts (pinout, limits) get quoted in the docs with a link.

| # | Part | Why we need it | What to extract | Used in | Status |
|---|---|---|---|---|---|
| A1 | **NXP TJA1041A** | CAN tap on CD30MP3 | SO-14 pinout, pin-1 marking, CANH/CANL pins, VCC/BAT pins (for M2) | [CD30 guide §2](radios/cd30-cd30mp3.md#step-1--can-two-wires-to-the-tja1041at) | ✅ |
| A2 | **ST A5970D** | on-board buck on CD30MP3 | FB reference voltage, Vout formula, pinout (FB pin) → compute output from resistor values | [CD30 guide §3](radios/cd30-cd30mp3.md#step-2--power-build-a-5-v-supply-from-the-radio) | ✅ |
| A3 | **TI PCM5102A** | DAC | functions of XSMT/FMT/FLT/DEMP, SCK auto-detect, full-scale output (2.1 Vrms?) | [wiring](wiring.md#step-1--set-the-pcm5102a-jumpers), [CD30 §4](radios/cd30-cd30mp3.md#step-3--audio-connect-the-dac-output) | ✅ |
| A4 | **Espressif ESP32** + **ESP32-WROOM-32** | 5 V transceivers | GPIO absolute max input voltage, strapping pins | [wiring](wiring.md#can-transceiver-choice) | ✅ |
| A5 | **Microchip MCP2551** | most common transceiver | RXD high level (5 V?), VDD range | [wiring](wiring.md#can-transceiver-choice) | ✅ |
| A6 | **TI SN65HVD230** | 3.3 V transceiver, GPIO27 use | Rs pin levels (standby vs. high speed), VCC range / abs max | [wiring](wiring.md#gpio27--pcm_enable-optional) | ✅ |
| A7 | **NXP TJA1051** (T/3 variant) | recommended clean option | VIO pin, RXD level with VIO = 3.3 V | [wiring](wiring.md#can-transceiver-choice) | ✅ |
| A8 | **ST L7805** (L78 series) | recommended regulator | dropout, max input, recommended caps, thermal resistance TO-220 | [power](power-supply.md#option-a--7805-inside-the-radio-recommended) | ✅ |
| A9 | **ST KF50** (KFxx series) | maintainer's GPIO27 LDO | INHIBIT polarity, inhibit quiescent current | [wiring](wiring.md#gpio27--pcm_enable-optional) | ✅ |
| A10 | **AMS1117** | DevKit LDO | quiescent current → standby estimate | [power](power-supply.md#why-not-the-obd-socket-pin-16) | ✅ |
| A11 | **NXP TJA1043** | CAN tap on CD40USB | pinout | [CD40USB](radios/cd40usb.md) | ✅ |
| A12 | *(optional)* Opel wiring diagram for CD30MP3 harness (TIS2000/EPC) | AUX + AR pins without guessing | Quadlock/rear connector pin table: AUX L/R/GND, AR, CAN, KL30/KL15 | CD30 guide | ⬜ |

How to send them: drop the PDF (or the vendor URL) into the chat with the item number, e.g. "A1".

---

## B. Measurements on the CD30 MP3

**You need:** multimeter (DC V, continuity, mA), a fine needle probe or sewing needle taped to the probe (SO-14 pins are 1.27 mm apart – a slipped probe can short two pins), the radio connected in the car and pulled forward. Black probe on chassis/metal case unless stated otherwise.

**States used below:**
- **ON** = radio switched on (key not needed)
- **OFF** = radio off, key out, after 2 min
- **SLEEP** = OFF after 15 min (bus asleep)

### Verify the CAN tap

| # | What | How | Expected | Result | Status |
|---|---|---|---|---|---|
| M1 | TJA1041 orientation | ON: measure pin 3 and pin 10 (numbering as in [pinout photo](images/cd30mp3/cd30mp3-tja1041-pinout.jpg)) | pin 3 ≈ 5 V (VCC), pin 10 ≈ 12 V (BAT). If not → photo orientation is wrong | | ⬜ |
| M2 | CANH/CANL | ON: pins 13 and 12 | both ≈ 2.5 V; average of 13 slightly above 12 | | ⬜ |
| M3 | CAN continuity | radio unplugged: pin 13/12 → rear connector pins (note which). In car: those harness pins → OBD 3 / 11 | beep | | ⬜ |

### Find the power tap

| # | Point | ON | OFF | SLEEP | Notes | Status |
|---|---|---|---|---|---|---|
| M4 | Output side of the blue 47 µH inductor ([#2 in photo](images/cd30mp3/cd30mp3-top-annotated.jpg)) | | | | | ⬜ |
| M5 | A5970D resistor values on FB pin (photo + values) → compute Vout with A2 | – | – | – | resistor codes not readable on the photos → use M4 instead | ✖️ |
| M6 | Each SOT-223 tab on the board – start with **"DA3664"** above the TJA1041AT ([photo](images/cd30mp3/cd30mp3-macro-annotated.jpg)) | | | | | ⬜ |
| M7 | CD mechanism connector ([#9](images/cd30mp3/cd30mp3-top-annotated.jpg)) – all pins vs. chassis | | | | look for ~8 V | ⬜ |
| M8 | Large electrolytic next to the toroid ([#8](images/cd30mp3/cd30mp3-top-annotated.jpg)) | | | | permanent or switched? | ⬜ |
| M9 | Crank test on the chosen point: ON + start engine, min voltage | | – | – | 7805 needs ≥ 7 V | ⬜ |

### Find the AUX input

| # | What | How | Result | Status |
|---|---|---|---|---|
| M10 | AUX pins on the rear connector | position known from the radio label ([photo](images/cd30mp3/cd30mp3-label-pinout.jpg)): small lower row, right group. Still to do: confirm by continuity | | 🔄 |
| M11 | AUX vias on the PCB | position known from the reference install ([photo](images/cd30mp3/cd30mp3-aux-vias.jpg), #11 in the [board photo](images/cd30mp3/cd30mp3-top-annotated.jpg)). Still to do: continuity to the rear-connector AUX pins | | 🔄 |

### Switched outputs & current

| # | What | How | Result | Status |
|---|---|---|---|---|
| M12 | AR (amp remote) pin | position known from the label (big block, top right). Still to do: radio ON ≈ 12 V, OFF = 0 V | | 🔄 |
| M13 | EHU32 running current | multimeter (mA) in series with the 5 V supply, music playing | | ⬜ |
| M14 | EHU32 standby current | same, radio OFF → SLEEP (if powered permanently) | | ⬜ |

### Photos

| # | What | Status |
|---|---|---|
| P1 | Bottom side of the CD30 MP3 board – it is covered by a metal plate, which has to come off first | ⬜ |
| P2 | Close-up of the rear connector area | ✅ [photo](images/cd30mp3/cd30mp3-rear-connector.jpg) |
| P3 | Close-up of each SOT-223 and the A5970D area | ✅ [photo](images/cd30mp3/cd30mp3-macro-annotated.jpg) (resistor codes not readable) |
| P4 | Radio label (GM part number, Delphi/Grundig number, date) | ✅ [ID](images/cd30mp3/cd30mp3-label-id.jpg), [connector pinout](images/cd30mp3/cd30mp3-label-pinout.jpg) |

---

## Log

| Date | Change |
|---|---|
| 2026-11-30 | List created |
| 2026-12-02 | Solder plan split into overview (boxes A–D) + close-up page; PCM5102 jumper image now from real module photos; DVD90 harness CAN photo and 3D enclosure added. All 26 issues received as saved pages – #1 still only partly (GitHub collapses ~240 comments). |
| 2026-12-02 | Issue #3 read completely (saved page, 107 comments, 64 images). Added: sharper TJA1041AT pinout, CD30 solder map + EHU32_wiring_CD30MP3.pdf, CD70 TJA1040T underside pinout, CD40USB label (same Delphi no. as CD30 MP3), 7805 temperatures, ripped-vias warning. Fixed board-photo label #7 (power amp ICs) and marked the rear connector (#12). |
| 2026-12-01 | Reference-install photos (PNKP237, #3) added: CAN on TJA1041 legs, AUX vias (white L / black GND / red R), 7805 on chassis. Two board generations documented (SAF7730 2008 vs. SAF7741 later). CD70 guide now shows the wiki photos per step. |
| 2026-12-01 | 46 photos received (CD30 MP3 497 316 088 / GM 13289932, 2008). Published 5 cropped photos without metadata, serial numbers or barcodes. The label shows the rear connector pinout (AUX L/R/GND, AR, CAN, +12 V, GND); SOT-223 "DA3664" identified as power candidate. |
| 2026-11-30 | A1–A11 datasheets received; TJA1041A/TJA1043 pinout confirmed (CANH 13, CANL 12), A5970D Vout formula added, ESP32 not 5 V tolerant confirmed, SN65HVD230 Rs logic confirmed, PCM5102A pin functions/load confirmed; corrected the wrong claim that TJA1043 has a different pinout |
