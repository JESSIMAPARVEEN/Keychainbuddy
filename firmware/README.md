# Firmware

The first firmware milestone is deliberately small:

1. Initialise the display.
2. Draw a static face.
3. Animate blinking without blocking the main loop.
4. Read one physical input.
5. Change expression in response.

Keep the first version offline. Bluetooth and AI should not complicate the initial display and interaction proof of concept.

See [esp32/README.md](esp32/README.md) for the proposed platform.
