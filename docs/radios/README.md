# Radio overview

[← Docs index](../README.md)

Status as of the upstream issue tracker in **November 2026** (firmware v0.9.5 in this repo).

| Radio | Maker | Works with v0.9.5? | AUX | Guide |
|---|---|---|---|---|
| **CD30MP3** | Delphi-Grundig | ✅ yes | factory AUX | [cd30-cd30mp3.md](cd30-cd30mp3.md) |
| CD30 (non-MP3) | Delphi-Grundig | 🟡 same platform, AUX availability varies | check for AUX menu | [cd30-cd30mp3.md](cd30-cd30mp3.md) |
| **CD70 Navi** | Siemens VDO | ✅ yes | needs resistor/cap mod + coding on some units | [cd70-dvd90.md](cd70-dvd90.md) |
| **DVD90 Navi** | Siemens VDO | ✅ yes, same as CD70 | as CD70 | [cd70-dvd90.md](cd70-dvd90.md) |
| CD40USB | Delphi | ⚠️ audio + buttons yes, **track info often not** (AUX screen not detected) | factory AUX | [cd40usb.md](cd40usb.md) |
| DVD100 Navi | | ⚠️ same AUX-detection issue as CD40; test build exists | | [other-radios.md](other-radios.md#dvd100-navi) |
| CDC40 Opera | Blaupunkt / Delphi | ❌ not yet (coming with the ESP-IDF version) | via DAB input | [other-radios.md](other-radios.md#cdc40-opera) |
| Aftermarket radios | – | ❌ no display integration (EHU32 depends on the factory radio) | – | ✅ [#13](https://github.com/PNKP237/EHU32/issues/13) |
| Astra J / Insignia (CD300/CD400) | – | ❌ different protocol, not planned | – | ✅ [#25](https://github.com/PNKP237/EHU32/issues/25) |

**Requirement for every radio:** MS-CAN display integration (CID/GID/BID/TID) and an AUX input (or the DAB route on CDC40).

Keep the factory display installed – it links other buses to MS-CAN; without it radio and climate control stop working ([#3](https://github.com/PNKP237/EHU32/issues/3#issuecomment-2631885222)).
