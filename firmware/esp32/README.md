# ESP32-C3 firmware starting point

The compact ESP32-C3 development board is the current proposal, not a locked hardware choice.

## Planned structure
- `src/main.cpp` — setup and main event loop.
- `src/display.*` — OLED initialisation and drawing.
- `src/expressions.*` — face states and eye geometry.
- `src/animation.*` — blink and idle animation timing.
- `src/input.*` — button/touch handling.
- `include/config.h` — pin and display configuration after board selection.

## Implementation notes
- Prefer a non-blocking state machine.
- Separate display drawing from input handling.
- Do not hard-code pins until the exact board is selected.
- Record the OLED controller and I2C address after testing the actual module.
- Add sleep behaviour after active operation is stable.

No firmware is hardware-ready until the exact board and display are confirmed.
