# Troubleshooting

[← Docs index](README.md)

Find your symptom, go through the causes from top to bottom. The last column links to the issue where it was solved.

**Nothing helps?** Build with `#define DEBUG` in `src/EHU32.ino`, open the serial monitor at 921600 baud and look at (or share) the log.

---

## No Bluetooth device visible

| Cause | Check / fix | Source |
|---|---|---|
| CAN wires on the wrong OBD pins | CANH must be on **pin 3**, CANL on **pin 11** ([picture](images/obd2-socket.svg)). Many generic OBD pinouts mark other pins as "CAN" – that's a different bus. | [#4](https://github.com/PNKP237/EHU32/issues/4#issuecomment-2275231914) |
| Radio is off | Switch the radio on – EHU32 only starts Bluetooth when the radio is running. | [#1](https://github.com/PNKP237/EHU32/issues/1) |
| First start after flashing | wait 30–40 s | |
| CANH/CANL swapped or a wire broken | measure both wires (≈ 2.5 V with radio on) and check continuity | [#26](https://github.com/PNKP237/EHU32/issues/26) |
| Fake SN65HVD230 module (ESP32 keeps restarting) | replace it with an MCP2551 or TJA1050 module | [#20](https://github.com/PNKP237/EHU32/issues/20#issuecomment-3760832774) |
| Wrong board (ESP32-S3/C3/C6) | use a classic ESP32 | [#22](https://github.com/PNKP237/EHU32/issues/22) |
| Antenna inside steel cage | route it out | [#8](https://github.com/PNKP237/EHU32/issues/8) |
| Phone sees EHU32 but pairing asks for a PIN, fails or keeps dropping | EHU32 uses no PIN. Check the antenna (connected, cable not frayed, outside the case), full flash erase + reflash, try another ESP32 board (one failing board had a 41 MHz crystal instead of 40 MHz) | [#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-3032127665) |

## Audio

| Symptom | Cause / fix | Source |
|---|---|---|
| Stutter and disconnects on Android, newer ESP-IDF firmware | AAC runs the ESP32 out of RAM without PSRAM → turn off "HD audio" for EHU32 / use SBC only | [CD30 field notes](radios/cd30-cd30mp3.md#field-notes-from-a-real-install-december-2026) |
| Stutter, mostly iPhone | **clone ESP32-WROOM-32E with BoyaMicro flash** → use genuine module (WeAct D0WD v3 recommended) | [#6](https://github.com/PNKP237/EHU32/issues/6#issuecomment-2832689709) |
| Distortion/clipping at high phone volume | phone applies "absolute volume". Android: Developer options → **Disable absolute volume**; keep phone at ~50–80 %; lower radio **Aux in volume** | [#21](https://github.com/PNKP237/EHU32/issues/21#issuecomment-4033945937), [#1](https://github.com/PNKP237/EHU32/issues/1) |
| Android stutter | Bluetooth settings → EHU32 → disable "Keep volume consistent" (where offered) | upstream README |
| Xiaomi/Poco: one player (e.g. Deezer) clips, others don't | Bluetooth settings → arrow next to EHU32 → disable "Keep volume consistent"; if needed toggle Bluetooth and reconnect | [#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2661007381) |
| Audio "slips" or sounds slowed down | 1. weak Bluetooth signal – antenna outside the metal case, phone closer; 2. weak 5 V – solder 470–1000 µF between 5 V and GND directly on **both** the ESP32 and the PCM5102 board; 3. test with a power bank | [#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-2041576527) |
| Whine/hiss changing with engine | supply noise → 7805 instead of cheap buck/charger, 100 nF + 220–1000 µF at PCM5102 | [#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-1982783038) · [power](power-supply.md) |
| Hum | ground loop → isolator (suspected on CD40, unverified) | [#3](https://github.com/PNKP237/EHU32/issues/3) |
| Silence, display shows titles | wiring ESP32↔PCM5102; **H3L must be open**; SCK pad | [#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3395278375) |
| Very quiet | another source on the same AUX input; AUX volume menu | [#1](https://github.com/PNKP237/EHU32/issues/1) |
| Muting iPhone doesn't mute | by design (remote volume disabled) | [#6](https://github.com/PNKP237/EHU32/issues/6) |

## Display

| Symptom | Cause / fix | Source |
|---|---|---|
| No track info on CD40USB/DVD100 | AUX screen not detected → test build | [#27](https://github.com/PNKP237/EHU32/issues/27) |
| Text cut off at a character | display can't render that char → rest of the line is dropped (e.g. ő, ű; Cyrillic) | [wiki](https://github.com/PNKP237/EHU32/wiki/Programming-for-Opel-Vauxhall-displays-and-general-GM-CAN%E2%80%90bus-quirks) · [#23](https://github.com/PNKP237/EHU32/issues/23) |
| Whole middle line empty after sending symbols | the display can't draw Unicode arrows and drops the line – use ASCII | [CD30 field notes](radios/cd30-cd30mp3.md#field-notes-from-a-real-install-december-2026) |
| Title too long | no scrolling (display doesn't report overflow) | [#12](https://github.com/PNKP237/EHU32/issues/12) |
| Stray `ÿ` on CID line 3 | buffer limit with very long strings | [#6](https://github.com/PNKP237/EHU32/issues/6) |
| BID strings truncated | BID-optimised builds in #15 | [#15](https://github.com/PNKP237/EHU32/issues/15) |
| Speed shows ~half the real value | conversion issue reported, fix not confirmed | [#3](https://github.com/PNKP237/EHU32/issues/3) |
| Voltage nonsense on Vectra C/Signum | ECC differences; v0.9.5 falls back to display data | [#6](https://github.com/PNKP237/EHU32/issues/6), [#5](https://github.com/PNKP237/EHU32/issues/5) |
| Radio clicks/restarts after ~30 min in speed mode | use mode 1 or 3 instead of the speed mode (2) – the display doesn't like the fast updates | [#15](https://github.com/PNKP237/EHU32/issues/15#issuecomment-3377947717) |
| BID shows only consumption after spamming play/pause | let the car sleep (power cycle didn't help) | [#15](https://github.com/PNKP237/EHU32/issues/15) |

## Controls

| Symptom | Fix | Source |
|---|---|---|
| Sound menu needs two presses (CD30/CD40) | expected – press SOUND twice | |
| Audio menu locked | hold 9 ~1 s, then open menu | [#15](https://github.com/PNKP237/EHU32/issues/15) |
| Radio ◀ ▶ reversed (some CD30MP3) | beta "reverse" build | [#21](https://github.com/PNKP237/EHU32/issues/21) |
| Climate menu "moves by itself" (Vectra C) | fixed in 0.9.5 (AC macro only after ≥ 0.4 s hold) | [#7](https://github.com/PNKP237/EHU32/issues/7) |
| Play/pause on wheel does nothing with factory UHP | intentional – UHP uses that button | [#23](https://github.com/PNKP237/EHU32/issues/23) |
| Only key 8 seems to work | number keys need a long press (≈ 0.5 s; 8 = 5 s, 9 = 10 s) | [CD30 field notes](radios/cd30-cd30mp3.md#field-notes-from-a-real-install-december-2026) |
| CD30 MP3 (2008): titles shown, but wheel ▲▼ and ◀ ▶ dead (newer ESP-IDF firmware) | radio reports AUX as `05 08`, firmware expected `05 07` – fix pending upstream | [CD30 field notes](radios/cd30-cd30mp3.md#field-notes-from-a-real-install-december-2026) |
| The 4-way button on CD30 MP3 / CD70 does nothing for EHU32 | it sends no CAN messages – EHU32 can't see it. Use the steering wheel or the ◀ ▶ buttons (hold ≥ 0.4 s, test build) | [#15](https://github.com/PNKP237/EHU32/issues/15#issuecomment-3289876405) |

## OTA update

| Symptom | Fix | Source |
|---|---|---|
| OTA upload stops at ~70 % ("error receiving"), EHU32 restarts | retry; factory-reset (hold 9 for 5 s) and flash again; as last resort flash by USB. An upload normally takes 90–120 s | [#15](https://github.com/PNKP237/EHU32/issues/15#issuecomment-3324805564) |

## Power / stability

| Symptom | Fix | Source |
|---|---|---|
| Radio crashes when ESP32 is connected | don't use radio USB as supply; check CAN wiring | [#3](https://github.com/PNKP237/EHU32/issues/3) |
| ESP32 resets randomly | bad 5 V → caps, better regulator | [#3](https://github.com/PNKP237/EHU32/issues/3) |
| Battery drains | permanent supply (OBD pin 16) → switched supply | [power](power-supply.md#why-not-the-obd-socket-pin-16) |
| Versions < 0.9.4 crash occasionally | update | [#1](https://github.com/PNKP237/EHU32/issues/1) |
