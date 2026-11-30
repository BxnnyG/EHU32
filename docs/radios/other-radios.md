# Other radios: CDC40 Opera, DVD100, unsupported units

[← Radio overview](README.md) · [← Docs index](../README.md)

**Confidence legend:** ✅ maintainer · 🟡 community · ⚠️ our note.

---

## CDC40 Opera

**Not supported by the v0.9.5 firmware in this repo.**

The CDC40 has no classic AUX. Its optional **DAB45 module** sits on MS-CAN and, when present, makes the radio open an analogue audio input. Emulating the DAB box over CAN opens that input for EHU32. 🟡 ([#19](https://github.com/PNKP237/EHU32/issues/19#issuecomment-3707340115))

Frames (originally by *salakala*, diagnostics.org.uk; posted in [#19](https://github.com/PNKP237/EHU32/issues/19)):

| Purpose | ID | Data | When |
|---|---|---|---|
| DAB box present | `0x50D` | `1D 21 42 16 20 00 00 00` | periodically |
| DAB signal received | `0x562` | `03 01 01 01 00 00 00 00` | periodically while in DAB mode |
| AUX off | `0x562` | `05 E3 05 01 10 10 00 00` | on entering DAB mode |
| AUX on | `0x562` | `05 E3 05 01 0F 10 00 00` | on entering DAB mode |

Maintainer's findings (Aug 2026) ✅ ([#19](https://github.com/PNKP237/EHU32/issues/19#issuecomment-5246170493)):

- Emulation "mostly working" on a Blaupunkt CDC40 Opera. Send presence **~every 500 ms** and the signal frame **~every 4 s**, and **only while in DAB mode** – stop when leaving it.
- **Delphi CDC40:** works, but audio is very quiet via the DAB input. Maintainer gave up on that route; only alternative is forcing the DSP over I²C like the CD30MP3 does for AUX.
- Audio quality on the Blaupunkt CDC40 is clearly better than CD70.

Status: lives in the maintainer's unreleased ESP-IDF rewrite. PRs welcome.

---

## DVD100 Navi

- Same AUX-detection problem as the CD40USB: no track info with v0.9.5. ✅ ([#26](https://github.com/PNKP237/EHU32/issues/26#issuecomment-5237600738))
- Fixed test build: [#27](https://github.com/PNKP237/EHU32/issues/27#issuecomment-5228237332). OTA and steering-wheel buttons confirmed working. 🟡 ([#26](https://github.com/PNKP237/EHU32/issues/26))
- Retrofitting DVD100 + GID into an Astra required Tech2 programming (as Vectra). 🟡

---

## Not supported

| Unit | Why |
|---|---|
| Aftermarket head units | EHU32 relies on the factory radio for display on/off, anti-theft handshake and knowing the active source ✅ ([#13](https://github.com/PNKP237/EHU32/issues/13)) |
| Astra J / Insignia (CD300/CD400) | protocol not documented, not planned ✅ ([#25](https://github.com/PNKP237/EHU32/issues/25)) |
| Hands-free calling (HFP) | not in v0.9.5; maintainer plans it on a second ESP32 ✅ ([#17](https://github.com/PNKP237/EHU32/issues/17), [#23](https://github.com/PNKP237/EHU32/issues/23)) |
