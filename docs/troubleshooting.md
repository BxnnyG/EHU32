# Troubleshooting

[← Docs index](README.md)

Sorted by symptom. Every line links to the issue where it was solved. **Legend:** ✅ maintainer-confirmed · 🟡 community · ⚠️ our note.

**Before anything else:** a serial log (`#define DEBUG`, 921600 baud) answers most questions. Include it in issues.

---

## No Bluetooth device visible

| Cause | Check / fix | Source |
|---|---|---|
| CAN on the **wrong OBD pins** (6/14 = HS-CAN) | use **pins 3 (H) and 11 (L)** | ✅ [#4](https://github.com/PNKP237/EHU32/issues/4#issuecomment-2275231914) |
| Radio/display not running | BT starts only after radio↔display traffic is seen. Radio on, wait. | ✅ [#1](https://github.com/PNKP237/EHU32/issues/1) |
| First boot learning | wait 30–40 s | ✅ |
| CAN-H/L swapped, broken jumper wire | measure; one "reset loop + no BT" was a broken jumper | 🟡 [#26](https://github.com/PNKP237/EHU32/issues/26) |
| Fake/defective SN65HVD230 (boot loop, `spinlock` asserts) | swap to MCP2551/TJA105x | 🟡 [#20](https://github.com/PNKP237/EHU32/issues/20#issuecomment-3760832774) |
| Wrong board (ESP32-S3/C3) | classic ESP32 only | ✅ [#22](https://github.com/PNKP237/EHU32/issues/22) |
| Antenna inside steel cage | route it out | ✅ [#8](https://github.com/PNKP237/EHU32/issues/8) |

## Audio

| Symptom | Cause / fix | Source |
|---|---|---|
| Stutter, mostly iPhone | **clone ESP32-WROOM-32E with BoyaMicro flash** → use genuine module (WeAct D0WD v3 recommended) | ✅ [#6](https://github.com/PNKP237/EHU32/issues/6#issuecomment-2832689709) |
| Distortion/clipping at high phone volume | phone applies "absolute volume". Android: Developer options → **Disable absolute volume**; keep phone at ~50–80 %; lower radio **Aux in volume** | ✅ [#21](https://github.com/PNKP237/EHU32/issues/21#issuecomment-4033945937), [#1](https://github.com/PNKP237/EHU32/issues/1) |
| Android stutter | Bluetooth settings → EHU32 → disable "Keep volume consistent" (where offered) | ✅ upstream README |
| Whine/hiss changing with engine | supply noise → 7805 instead of cheap buck/charger, 100 nF + 220–1000 µF at PCM5102 | ✅ [#1](https://github.com/PNKP237/EHU32/issues/1#issuecomment-1982783038) · [power](power-supply.md) |
| Hum | ground loop → isolator (suspected on CD40, unverified) | ⚠️ [#3](https://github.com/PNKP237/EHU32/issues/3) |
| Silence, display shows titles | wiring ESP32↔PCM5102; **H3L must be open**; SCK pad | ✅ [#16](https://github.com/PNKP237/EHU32/issues/16#issuecomment-3395278375) |
| Very quiet | another source on the same AUX input; AUX volume menu | ✅ [#1](https://github.com/PNKP237/EHU32/issues/1) |
| Muting iPhone doesn't mute | by design (remote volume disabled) | ✅ [#6](https://github.com/PNKP237/EHU32/issues/6) |

## Display

| Symptom | Cause / fix | Source |
|---|---|---|
| No track info on CD40USB/DVD100 | AUX screen not detected → test build | ✅ [#27](https://github.com/PNKP237/EHU32/issues/27) |
| Text cut off at a character | display can't render that char → rest of the line is dropped (e.g. ő, ű; Cyrillic) | ✅ [wiki](https://github.com/PNKP237/EHU32/wiki/Programming-for-Opel-Vauxhall-displays-and-general-GM-CAN%E2%80%90bus-quirks) · [#23](https://github.com/PNKP237/EHU32/issues/23) |
| Title too long | no scrolling (display doesn't report overflow) | ✅ [#12](https://github.com/PNKP237/EHU32/issues/12) |
| Stray `ÿ` on CID line 3 | buffer limit with very long strings | ✅ [#6](https://github.com/PNKP237/EHU32/issues/6) |
| BID strings truncated | BID-optimised builds in #15 | ✅ [#15](https://github.com/PNKP237/EHU32/issues/15) |
| Speed shows ~half the real value | conversion issue reported, fix not confirmed | 🟡 [#3](https://github.com/PNKP237/EHU32/issues/3) |
| Voltage nonsense on Vectra C/Signum | ECC differences; v0.9.5 falls back to display data | ✅ [#6](https://github.com/PNKP237/EHU32/issues/6), [#5](https://github.com/PNKP237/EHU32/issues/5) |
| Radio clicks/restarts after ~30 min in speed mode | too many display writes; maintainer plans to drop speed readout | ✅ [#15](https://github.com/PNKP237/EHU32/issues/15#issuecomment-3377947717) |
| BID shows only consumption after spamming play/pause | let the car sleep (power cycle didn't help) | 🟡 [#15](https://github.com/PNKP237/EHU32/issues/15) |

## Controls

| Symptom | Fix | Source |
|---|---|---|
| Sound menu needs two presses (CD30/CD40) | expected – press SOUND twice | ✅ |
| Audio menu locked | hold 9 ~1 s, then open menu | ✅ [#15](https://github.com/PNKP237/EHU32/issues/15) |
| Radio ◀ ▶ reversed (some CD30MP3) | beta "reverse" build | ✅ [#21](https://github.com/PNKP237/EHU32/issues/21) |
| Climate menu "moves by itself" (Vectra C) | fixed in 0.9.5 (AC macro only after ≥ 0.4 s hold) | ✅ [#7](https://github.com/PNKP237/EHU32/issues/7) |
| Play/pause on wheel does nothing with factory UHP | intentional – UHP uses that button | ✅ [#23](https://github.com/PNKP237/EHU32/issues/23) |

## Power / stability

| Symptom | Fix | Source |
|---|---|---|
| Radio crashes when ESP32 is connected | don't use radio USB as supply; check CAN wiring | ✅ [#3](https://github.com/PNKP237/EHU32/issues/3) |
| ESP32 resets randomly | bad 5 V → caps, better regulator | ✅ [#3](https://github.com/PNKP237/EHU32/issues/3) |
| Battery drains | permanent supply (OBD pin 16) → switched supply | ⚠️ [power](power-supply.md#battery-drain--what-standby-really-costs) |
| Versions < 0.9.4 crash occasionally | update | ✅ [#1](https://github.com/PNKP237/EHU32/issues/1) |
