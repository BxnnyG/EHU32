# Contributing to EHU32

Thank you for your interest in contributing to EHU32! This project is built and maintained by volunteers, and every contribution — whether it's code, documentation, hardware testing, or CAN bus research — makes it better for everyone.

For a project overview, see the [README](README.md).

> **This repository is a documentation-focused fork of [PNKP237/EHU32](https://github.com/PNKP237/EHU32).** Firmware bugs, feature requests and code changes belong upstream (issues and pull requests there). Documentation fixes, photos and measurements are welcome here as pull requests – issues are disabled on this fork.

---

## Table of Contents

- [How to Report Bugs](#how-to-report-bugs)
- [How to Request Features](#how-to-request-features)
- [How to Contribute Code](#how-to-contribute-code)
- [How to Contribute Documentation](#how-to-contribute-documentation)
- [How to Contribute Hardware Research](#how-to-contribute-hardware-research)
- [Code of Conduct](#code-of-conduct)

---

## How to Report Bugs

Before opening a new issue, please search the [existing issues](https://github.com/PNKP237/EHU32/issues) to see if the problem has already been reported.

When filing a bug report, please include as much of the following information as possible:

### Bug Report Template

```
**Hardware**
- ESP32 board:
- CAN transceiver:
- DAC module (e.g. PCM5102A):
- Any other relevant modules:

**Vehicle**
- Make / Model / Year:
- Radio type (e.g. CD30MP3, CD40USB, CDC40 Opera):
- Display type (e.g. CID, GID single-line, GID three-line, BID, TID):

**Firmware**
- EHU32 version or commit SHA:
- ESP32 Arduino Core version:

**Steps to Reproduce**
1.
2.
3.

**Expected behavior:**

**Actual behavior:**

**Serial debug output:**
(Enable by uncommenting `#define DEBUG` in `EHU32.ino`, then paste the output here)
```

Serial debug output is extremely helpful for diagnosing issues. To enable it, uncomment `#define DEBUG` near the top of `src/EHU32.ino` before flashing.

---

## How to Request Features

1. Check the [existing issues](https://github.com/PNKP237/EHU32/issues) and [discussions](https://github.com/PNKP237/EHU32/discussions) to see if someone has already requested the same feature.
2. Open a new issue and describe the use case — what problem would this feature solve, and for which vehicles or configurations?
3. If you are proposing support for a new radio or display model, include CAN message captures if you have them. Even partial captures are useful.

---

## How to Contribute Code

### 1. Fork and Branch

1. Fork the repository to your own GitHub account.
2. Create a feature branch from `main`:
   ```
   git checkout -b feature/your-feature-name
   ```

### 2. Development Environment

- **Arduino IDE** with **ESP32 Arduino Core v2.0.17**
  - Newer versions have been found to be less stable; please use exactly this version.
- **Libraries** (install via the Arduino Library Manager or manually):
  - [ESP32-A2DP](https://github.com/pschatzmann/ESP32-A2DP) **v1.8.7**
  - [arduino-audio-tools](https://github.com/pschatzmann/arduino-audio-tools) **v1.1.1**
- **`sdkconfig` modification** — documented upstream, but verified to have no effect on the binary with core 2.0.17 (precompiled TWAI driver). See [docs/firmware.md](docs/firmware.md#about-the-sdkconfig-edit-in-the-readme).
- **Arduino IDE board settings:**
  - Events on Core **0**
  - Arduino on Core **1**
  - Partition Scheme: **Minimal SPIFFS**

### 3. Code Style Guidelines

- Follow the existing code style: C-style, compact formatting, minimal whitespace.
- Use descriptive variable names.
- Comment CAN message identifiers and data bytes with their meaning (what the ID represents, what each byte does).
- Use `#define` for pin numbers and CAN message identifiers rather than magic numbers.
- Before submitting, enable `#define DEBUG` in `src/EHU32.ino` and verify that your changes produce sensible debug output and do not introduce regressions.

### 4. Submit a Pull Request

1. Push your branch to your fork.
2. Open a Pull Request against the `main` branch of [PNKP237/EHU32](https://github.com/PNKP237/EHU32) (firmware) or of this fork (documentation).
3. Include a clear description of:
   - What the change does
   - Which vehicles or configurations it was tested with
   - Any known limitations

---

## How to Contribute Documentation

Documentation contributions are very welcome. You can improve:

- The `docs/` folder — installation guides, wiring notes, CAN bus message tables, and other reference material.
- Wiki pages on GitHub.
- CAN bus message documentation for radio models that are not yet fully documented.

**Hardware installation photos are extremely valuable.** If you have installed EHU32 inside a radio unit and have photos of the solder points (5V, CAN, AUX), please share them — either in an issue, a pull request, or the wiki.

How to write the guides (getting started, wiring, power, radio guides, troubleshooting):

- **Write for the person holding the soldering iron.** Tell them what to do: "Solder CANH to pin 13", not "The maintainer solders to the TJA1041".
- **Say what's right, not what's wrong.** "OBD pin 3 → CAN-H, pin 11 → CAN-L" – don't list pins the reader must *not* use in an instruction. Wrong-pin cases belong in troubleshooting, phrased as a symptom ("CAN wires on the wrong OBD pins").
- **Steps, then a check.** Numbered steps, followed by how to verify ("both wires show about 2.5 V").
- **Sources go in brackets at the end of the line** – `([#3](link))` – not into the sentence ("according to …").
- **Background goes to the end** of the page ("Background (optional reading)") or into the reference pages.
- Unconfirmed steps get a short ⚠️ "measure first" with the measurement to do.

Rules that keep the docs trustworthy:

- **Every hardware claim needs a source**: a photo, a measurement, or a link to an issue comment. Mark it ✅ (maintainer-confirmed), 🟡 (community report) or ⚠️ (derived/unverified) like the existing pages.
- **Photos**: put them in `docs/images/<radio>/`, JPEG ≤ 500 KB, PCB fully in frame and in focus. Annotate with numbered boxes and explain the numbers in a table in the Markdown (text in the image is hard to translate and to fix).
- **Measurements**: write down what was measured against what (e.g. "pad X vs. chassis, radio on: 8.1 V, radio off: 0 V after 2 min").
- Never copy pinouts from "standard" tables without checking them on the actual car – OBD 6/14 vs. 3/11 is the classic example.

---

## How to Contribute Hardware Research

You do not need to write code to make a valuable contribution. Hardware research helps the project support more vehicles and configurations:

- **CAN bus captures** from radios or vehicles that are not yet supported.
- **PCB photos** with identified solder points: 5V tap, CAN-H/CAN-L, AUX left/right/GND.
- **Testing reports** from different ESP32 boards, phones (especially iPhones and Huawei devices), and vehicle models — documenting what works and what does not.

The best place to share this kind of research is a GitHub issue, where it can be found and referenced by others.

---

## Code of Conduct

- Be respectful and constructive in all interactions.
- This is a hobby project maintained by volunteers in their spare time. Please be patient.
- Feedback and criticism are welcome as long as they are directed at the work, not the person.
