# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

Miduino is a hardware-software bridge connecting Arduino microcontrollers to Ableton Live via Max for Live (`.amxd`) devices. It is **not** a traditional software project — there are no package managers, build systems, web servers, or automated test suites.

### Repository Contents

| File | Description |
|---|---|
| `miduino.ino` | Arduino sketch — reads sensor pins, sends values over Serial |
| `Miduino.amxd` | Max for Live host device (binary) — receives Serial data in Ableton |
| `Miduino_client.amxd` | Max for Live client device (binary) — distributes sensor channels via OSC |

### Development Environment

- **Arduino CLI** (`arduino-cli`) is installed at `~/bin/arduino-cli`. Ensure `~/bin` is on `PATH`.
- **Arduino AVR core** (`arduino:avr`) is installed for compiling sketches targeting boards like Arduino Uno.
- To compile the sketch: `mkdir -p /tmp/miduino && cp miduino.ino /tmp/miduino/ && arduino-cli compile --fqbn arduino:avr:uno /tmp/miduino`
  - The sketch must be in a directory matching its filename (Arduino convention).

### Known Issues

- `miduino.ino` has a pre-existing typo: `pinmode()` should be `pinMode()` (capital M). This causes compilation to fail. The toolchain itself is correct — fixing the typo allows successful compilation.

### Limitations in Cloud VM

- **No Ableton Live** — the `.amxd` files cannot be opened or tested without Ableton Live (commercial desktop software with Max for Live).
- **No physical Arduino hardware** — uploading/running sketches requires a USB-connected Arduino board.
- **No automated tests** — the repository contains no test framework or test files.
- **No linting configuration** — there is no `.clang-format`, `.editorconfig`, or linting tooling configured.
