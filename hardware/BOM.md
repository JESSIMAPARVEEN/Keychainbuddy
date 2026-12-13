# Proposed Bill of Materials

This is a selection checklist, not a purchase-ready list. Exact models and dimensions must be confirmed before ordering.

| Part | Initial direction | Verify before selection |
|---|---|---|
| Microcontroller | Compact ESP32-C3 board (for example, Seeed XIAO ESP32C3) | Dimensions, GPIO, 3.3 V logic, antenna clearance, sleep current, battery input and charging |
| Display | Small I2C OLED | Active area, dimensions, controller, resolution, supply voltage, I2C address |
| Input | Button or capacitive touch | Size, idle current, GPIO compatibility, false-trigger behaviour |
| Battery | Single-cell rechargeable LiPo | Dimensions, capacity, discharge rating, connector polarity, protection |
| Charger / power path | Compatible single-cell charging solution | Charge current, protection, thermal behaviour, load sharing |
| Enclosure | Custom shell | Screen opening, board mounting, USB access, battery restraint, keyring strength |

## Selection rules
- USB-C does not automatically mean a board includes a LiPo charger.
- Confirm battery protection, either built in or in a correctly designed circuit.
- Verify all voltage limits against the exact board and module documentation.
- Keep the antenna area clear as recommended by the board manufacturer.

No components are approved for purchase yet.
