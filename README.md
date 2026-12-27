# USB-C PD Trigger Board (9 / 15 / 20 V)

A small board that asks any USB-C Power Delivery charger for 9, 15 or 20 V, and only switches that voltage on to a screw terminal once the charger has agreed to it. Turn a laptop or phone charger into a bench supply for a project. Designed in KiCad, two layers, 25 × 40 mm.

![3D render of the board](docs/images/board-3d-angled.png)

> **Status: design only.** This board has passed KiCad's design rule check but has not been manufactured or tested yet. Check it yourself before ordering.

## Features

- **CYPD3177 (EZ-PD BCR)** USB-C PD sink controller: it does the whole PD conversation with the charger by itself, no microcontroller or firmware
- **Voltage picked on a 2-way DIP switch:** 9 V, 15 V or 20 V
- **Asks for up to 3 A**
- **Output switched by a P-MOSFET** (DMP3013SFV) driven by the CYPD3177's VBUS_FET_EN, meant to stay off until the charger agrees to your voltage. The datasheet doesn't spell out what VBUS_FET_EN does when a charger can't supply it, so check this with a 5 V-only charger before trusting it
- **Gate protection:** a 15 V zener and a 10 kΩ series resistor keep the MOSFET's gate within its limit at 20 V
- **Green LED** when the output is on, **red LED** on the chip's FAULT pin, which goes high when the charger can't supply your voltage or 3 A, or VBUS is more than 20% outside the setting
- **Screw terminal** output (5.08 mm), 10 µF on the input and the output

## Voltage switch

| Switch 1 (9 V) | Switch 2 (15 V) | Output |
|---|---|---|
| on | off | 9 V |
| off | on | 15 V |
| off | off | 20 V |
| on | on | 9 V (the lower voltage wins) |

The switch changes a divider on the CYPD3177's VBUS_MIN and VBUS_MAX pins: a 5.1 kΩ pull-up from VDDD, with 1 kΩ (9 V), 5.1 kΩ (15 V) or nothing (20 V) to ground. Change the switch with the charger unplugged.

## Connectors

| Connector | What it is |
|-----------|------------|
| J1 (USB-C) | Charger input |
| J2 (screw terminal) | Output: pin 1 is **+** (VOUT), pin 2 is GND |

## Files

| Path | What it is |
|------|------------|
| `kicad/` | KiCad 7 project: schematic and PCB |
| `gerbers/` | Gerber and drill files |
| `usbc_pd_trigger_gerbers.zip` | The same Gerbers, zipped for uploading to a board house |
| `BOM.csv` | Parts list (all parts on the top side) |
| `docs/schematic.pdf` | Schematic as a PDF |
| `docs/drc_report.txt` | KiCad design rule check report |

## Design notes

- **Current setting.** ISNK_COARSE uses a 5.1 kΩ / 5.1 kΩ divider and ISNK_FINE is tied to ground, which asks the charger for 3 A.
- **Chargers that can't do it.** If the charger doesn't offer the voltage you picked, FAULT goes high and the red LED comes on. Test that the output stays off in that case (see above).
- **VDC_OUT** watches the switched output, as the datasheet asks. It connects to VOUT through R11 (0 Ω) so it can use a thin track.
- **VBUS track is 0.5 mm** near the USB-C connector, the widest that fits between its pins. At a steady 3 A it runs warm. For long runs at full current, keep it under about 2 A or add copper by hand.
- **No surge (TVS) diode on the input.** The MOSFET is rated 30 V, and the TVS diodes that clamp below that would conduct at 20 V. Fine on a bench, but think about it before using the board somewhere with long cables.
- **Unused pins.** The CYPD3177's I²C (HPI) pins, GPIO_1, FLIP and SAFE_PWR_EN are left unconnected. The datasheet gives no guidance for unused HPI pins.
- **Relaxed rule.** Hole clearance is set to 0.15 mm, which the stock USB4105 footprint needs.
- **3D renders.** KiCad 7 has no 3D model for the CYPD3177 or the DMP3013SFV, so the renders use similar-sized packages. The board files use the right footprints.

## Board images

| Top copper | Bottom copper |
|---|---|
| ![Top copper](docs/images/layout-top-copper.png) | ![Bottom copper](docs/images/layout-bottom-copper.png) |

## Video

A walkthrough of every design decision is on the Amazing Fona YouTube channel.

## License

Copyright 2026 Fona Erhabor.

This hardware design is licensed under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (CERN-OHL-P-2.0). You may use, modify, make and sell it, provided you keep this notice and the licence with the design.

Source location: https://github.com/Amazing-Fona/usbc-pd-trigger-board
