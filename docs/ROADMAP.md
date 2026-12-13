# Roadmap

## Milestone 0 — Lock the design
- [ ] Choose target body dimensions and screen orientation.
- [ ] Choose the exact ESP32-C3 board.
- [ ] Choose an OLED module and confirm its controller, resolution, voltage, and I2C address.
- [ ] Choose button or capacitive touch input.
- [ ] Verify the battery, charger, protection, and power path.

**Done when:** each part has a manufacturer/model and its electrical requirements are documented.

## Milestone 1 — Display proof of concept
- [ ] Program the board.
- [ ] Identify the OLED over I2C.
- [ ] Display a static face.
- [ ] Test stable USB-powered operation.

## Milestone 2 — Character and expressions
- [ ] Create original eye designs.
- [ ] Add blinking and idle movement.
- [ ] Add happy, curious, sleepy, and surprised expressions.
- [ ] Keep animation timing non-blocking.

## Milestone 3 — Physical interaction
- [ ] Read button/touch input reliably.
- [ ] Map short press and long press to reactions.
- [ ] Add sleep/wake behaviour.

## Milestone 4 — Portable power and enclosure
- [ ] Validate the complete battery and charging design.
- [ ] Measure active and sleep current.
- [ ] Design a case with screen protection and charging access.
- [ ] Add a mechanically strong keyring attachment.

## Milestone 5 — Phone connectivity (later)
- [ ] Decide whether Bluetooth is needed.
- [ ] Define a minimal phone-to-device protocol.
- [ ] Keep the basic pet functional without a phone.

## Milestone 6 — Optional AI companion (later)
- [ ] Decide whether the phone will provide the AI connection.
- [ ] Define privacy and microphone activation behaviour.
- [ ] Prototype audio separately before integration.
