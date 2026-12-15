# Industrial Motor Controller

An open hardware industrial motor-control board designed in KiCad. The controller combines an STM32G474 MCU, USB-C and isolated RS-485 communications, DC-motor drivers, a brushed-motor stage, limit-switch inputs, encoder inputs, and two isolated relay outputs.

![Industrial Motor Controller](Photos/Industrial_Motor_Controller.png)

## Features

- **Main controller:** STMicroelectronics STM32G474RET6
- **Clock:** 32 MHz crystal
- **USB:** USB-C connector with USB data and USB-powered 3.3 V rail
- **Industrial communications:** Isolated RS-485 transceiver based on ADM2587EBRWZ
- **Motor outputs:**
  - One DRV8701-based H-bridge stage for a brushed motor
  - Two DRV8874 H-bridge stages for additional DC motors
- **Inputs:**
  - Quadrature encoder interfaces
  - Limit-switch terminals
- **Relay outputs:** Two 24 VDC relay channels with normally open, normally closed, and common contacts
- **Power architecture:**
  - Reverse-polarity protected 24 VDC input
  - 5 V buck converter
  - 3.3 V regulated MCU rail
  - Separate USB and system 3.3 V rail selection
- **Expansion/debug:** SWD interface and BOOT0 reset/programming support

## Repository Structure

| Path | Description |
|---|---|
| `Industrial_Motor_Controller.kicad_sch` | Top-level schematic and MCU connections |
| `Industrial_Motor_Controller.kicad_pcb` | PCB layout |
| `Industrial_Motor_Controller.kicad_pro` | KiCad project file |
| `Power_Input.kicad_sch` | 24 V input, fuse, polarity protection, and TVS protection |
| `5V_Buck_Converter.kicad_sch` | Protected 24 V to 5 V conversion |
| `3v3_buck_converter.kicad_sch` | 5 V/USB to 3.3 V power selection |
| `usb-c.kicad_sch` | USB-C connector and USB interface |
| `isolated_rs485.kicad_sch` | Isolated ADM2587 RS-485 interface |
| `servo_motor.kicad_sch` | DRV8701 servo motor driver stage |
| `dc_motors.kicad_sch` | Two DRV8874 DC-motor channels |
| `24vdc_relays.kicad_sch` | Relay drivers and relay terminal blocks |
| `Fabrication_Files/` | Gerber, drill, BOM, placement, PDF, STEP, and Blender assets |
| `Photos/` | Board render and animated preview |
| `libs/lcsc/` | Local schematic symbols and PCB footprints |

## System Overview

```text
                         ┌──────────────────────┐
24 VDC ── Fuse/TVS ──────┤ Reverse protection   ├── +24V_PROT
                         │ LTC4359 + MOSFET     │
                         └──────────┬───────────┘
                                    ├── 5 V TPS54360 buck
                                    ├── Motor driver supply
                                    └── Relay supply

USB-C ── Connector ── USB interface ── STM32G474
                 └── USB 3.3 V rail

STM32G474 ── ADM2587 ── Isolated RS-485 A/B
          ├── DRV8701 ── Servo Motor
          ├── DRV8874 x2 ── DC Motor 2 / DC Motor 3
          ├── Relay drivers ── Relay 1 / Relay 2
          ├── Encoder and limit-switch inputs
          └── SWD / BOOT0
```

## Electrical Interfaces

| Interface | Board function |
|---|---|
| 24 VDC input | Main power input |
| USB-C | USB data and auxiliary USB power |
| RS-485 A/B | Industrial differential serial communication |
| Servo Motor | One DRV8701 brushed-motor channel with encoder feedback |
| DC Motor 1 | DRV8874 motor channel |
| DC Motor 2 | DRV8874 motor channel |
| Relay 1 | COM / NO / NC contacts |
| Relay 2 | COM / NO / NC contacts |
| Limit switches | Two limit-switch inputs |
| Encoder | Quadrature encoder A/B inputs |

> The exact voltage, current, and relay ratings of the final assembly must be verified against the installed components and PCB markings before energizing the board.

## Power Rails

- **+24V_PROT:** Reverse-polarity protected 24 VDC motor and relay input
- **+5V:** 5 V output from the TPS54360 buck converter
- **+3V3:** Logic rail from the AP63203 buck converter
- **+3V3_MCU:** Selected MCU supply
- **+3V3_USB:** USB-derived 3.3 V supply
- **+5V_ISO:** Isolated supply for relay circuitry
- **GND_PWR / GND_ISO / GND_RELAY:** System, isolated, and relay grounds

The 3.3 V stage includes TPS2121 priority control for selecting between the available system sources.

## Key Components

| Reference | Part | Function |
|---|---|---|
| U1 | STM32G474RET6 | Main ARM Cortex-M4 MCU |
| U2 | LTC4359IMS8 | Reverse-polarity protection control |
| U3 | TPS54360DDAR | 5 V step-down converter |
| U4 | AP63203WU-7 | 3.3 V step-down converter |
| U5 | TPS2121RUXR | 3.3 V source selection |
| U8 | DRV8701ERGER | Servo/motor H-bridge driver |
| U9, U10 | DRV8874PWPR | DC-motor H-bridge drivers |
| U11 | ADM2587EBRWZ | Isolated RS-485 transceiver |
| K1, K2 | JQC-3FF-style HF relay | Relay 1 and relay 2 |
| USB1 | USB-C receptacle | USB interface and power |

The complete component set is listed in `Fabrication_Files/Industrial_Motor_Controller.csv`.

## Board Preview

![Board render](Photos/Industrial_Motor_Controller.gif)

The 3D model is available at:

- `Fabrication_Files/Industrial_Motor_Controller.step`
- `Fabrication_Files/Blender/Industrial_Motor_Controller.glb`

## Manufacturing Files

The `Fabrication_Files/` directory contains production assets:

- **Gerber:** `Gerber/`
- **Drill data:** `Drill/`
- **Schematic Diagram:** `Fabrication_Files/Industrial_Motor_Controller.pdf`
- **Pick-and-place:** `Industrial_Motor_Controller-all.pos`
- **BOM:** `Industrial_Motor_Controller.csv`
- **STEP model:** `Industrial_Motor_Controller.step`
- **Gerber job:** `Gerber/Industrial_Motor_Controller-job.gbrjob`

Review the following before sending boards to fabrication:

1. Confirm the copper, mask, and silkscreen artwork.
2. Verify the controlled component footprints.
3. Confirm connector pin numbering and terminal-block orientation.
4. Use the supplied drill and Gerber files for the selected board-house format.
5. Validate isolation and creepage requirements for the intended environment.

## Opening in KiCad

This project was created with KiCad 10. Open the project with:

```text
Industrial_Motor_Controller.kicad_pro
```

The project also uses the included LCSC symbol and footprint libraries. Local project library tables are provided by:

- `sym-lib-table`
- `fp-lib-table`
- `libs/lcsc/symbols/lcsc_imported.kicad_sym`
- `libs/lcsc/footprints.pretty/`

## Safety and Commissioning

This board contains external 24 VDC power, motor drivers, relay contacts, and isolated communications. It is not a consumer appliance and requires appropriate electrical-engineering review.

- De-energize the 24 V supply before wiring or changing motor terminals.
- Verify supply polarity and voltage before first power-up.
- Keep high-current motor traces and relay circuits away from logic wiring.
- Confirm fuse, MOSFET, relay coil, driver, and connector ratings.
- Use current-limited bench supplies during initial bring-up.
- Verify encoder and limit-switch signal levels before connection.
- Use the RS-485 isolated ground and shield/termination arrangement appropriate for the installation.
- Do not connect or disconnect motor or relay wiring while energized.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
