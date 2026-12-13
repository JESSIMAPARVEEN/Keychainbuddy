# Hardware and Battery Safety

This project uses a rechargeable lithium battery. Treat power design as safety-critical.

- Never short, puncture, crush, bend, or solder directly to a bare LiPo pouch cell.
- Use a charger designed for the exact battery chemistry and cell count.
- Confirm suitable over-charge, over-discharge, and over-current protection.
- Select a charge current within the battery manufacturer's specification.
- Do not leave an early prototype charging unattended.
- Stop using a battery that is swollen, hot, damaged, leaking, or has an unusual smell.
- Insulate exposed conductors and secure the battery away from sharp edges.
- Verify polarity before connecting the battery.
- Never feed battery voltage into a GPIO or pin not rated for it.

A USB-C connector alone does not prove that a board contains a battery charger, protection, or power-path management. Check the exact board schematic and datasheet.
