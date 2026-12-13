# Keychain Buddy

A tiny, customisable digital companion designed to live on a keychain.

The first prototype focuses on a compact OLED face, expressive animations, and simple physical interactions. Phone connectivity and AI conversation are later milestones.

## First prototype direction

- Compact ESP32-C3 development board (exact model to be confirmed)
- Small I2C OLED display (controller and resolution to be confirmed)
- Button or touch input
- Rechargeable single-cell LiPo with a verified charging and protection solution
- Custom enclosure designed around the selected components

## Roadmap

1. Confirm exact hardware and dimensions.
2. Bring up the OLED and display a static face.
3. Add blinking, idle animation, and a few expressions.
4. Add button/touch reactions.
5. Validate battery life and safe charging.
6. Design and test the keychain enclosure.
7. Consider Bluetooth and phone-assisted AI after the offline prototype works.

## Safety

Do not assume a USB-C development board includes LiPo charging or battery protection. Verify the exact board schematic, battery specifications, charger, and power path before connecting a cell. Do not connect a bare LiPo directly to an unverified board input.

## Status

Early prototype planning. Hardware choices are not final and this repository is not yet a purchase-ready build guide.
