# Board 1: Logic power board

Logic power distribution board for the AGV team's IGVC 2027 vehicle, IIT Kharagpur.
Designed by Arpit Aggarwal.

## Status at a glance

| Stage | Status |
| --- | --- |
| Schematic | Complete, revision 0.1. Every net checked against the design. ERC clean |
| Footprints | Next stage. Four custom footprints still to be drawn |
| PCB layout | Not started |
| Build and test | Not started |

## What the board does

Board 1 takes the 4S logic battery and turns it into the two supply rails for the vehicle's logic side. It protects the input and fuses each output. It also sends three health signals to Board 2, the safety board.

The logic electronics are split across three boards. Board 1 handles power. Board 2 handles the emergency stop and the safety relays. Board 3 interfaces with the drive. No board carries traction current, and the traction ground never reaches Board 1.

| Rail | Source | Loads |
| --- | --- | --- |
| VBUS, 13.2 to 16.8 V | Logic pack, after the input protection | Both regulators, battery voltage sensing |
| +12 V | Pololu D42V110F12 module | Jetson Orin Nano, SICK picoScan150 lidar, safety light, Board 2 relay and contactor coils |
| +5 V | LM2596S-5.0, built on the board | Board 2's Arduino Nano and radio, three WCS1700 current sensors |

## Repository contents

| File | Contents |
| --- | --- |
| `pdb_design_board/pdb_design_board.kicad_sch` | Schematic |
| `pdb_design_board/pdb_design_board.kicad_pro` | KiCad project file |
| `pdb_design_board/pdb_design_board.kicad_pcb` | PCB file, empty until layout starts |
| `AGV_proj1_lib.kicad_sym` | Custom symbols for the Pololu #5383, the Pololu D42V110F12 and the WCS1700 |

The project was made in KiCad 10. The custom symbol library must be added to the project's symbol library table before the schematic opens correctly.

## Power path

```txt
Logic pack + ─ 10 A fuse ─ master switch ─►  (both off the board, at the battery)

J1 XT60 ─► U1 ideal diode ─► D1 TVS ─► J2 loop through U4 WCS1700 ─► VBUS
VBUS ─┬─► U2 12 V regulator ─┬─ F1 7.5 A ─► J3 XT30 ─► Jetson
      │                      ├─ F2 3 A ───► J4 ─► lidar
      │                      ├─ F3 2 A ───► J5 ─► safety light
      │                      └─ F4 2 A ───► J6 ─► Board 2 coils
      └─► F5 5 A ─► U3 LM2596 ─► crowbar ─► +5 V ─► J6, J7, J8
```

## Input protection

The 10 A main fuse sits at the battery, not on the board. A fuse protects the wire after it, so a fuse at the battery protects the whole cable to J1.

**Reverse polarity.** U1, a Pololu #5383 ideal diode, sits in the + line. It is a MOSFET with a controller, so it drops only about 37 mV at 7.3 A. A plain diode would drop about 0.7 V and waste about 5 W. With the battery reversed, U1 stays off and nothing flows.

**Voltage spikes.** D1, a P6KE20A TVS diode, clamps spikes on VBUS to ground. It sits after U1. A reversed battery would otherwise forward-bias it and drive current straight through it.

**Bulk capacitors.** C1 and C3, both 470 µF and 35 V, sit at the two regulator inputs. The long battery wires cannot deliver the regulators' fast current pulses. The capacitors supply those pulses locally and damp the ringing on the input wires at switch-on.

## Battery sensing

**Current.** The WCS1700 (U4) is a Hall-effect sensor with a 9 mm hole. The main + wire leaves the board at J2 pin 1, passes three times through the hole and returns at J2 pin 2. Three turns give about 108 mV/A, with 2.5 V at 0 A. J2 is two large solder pads, and the board has no power without the loop. C5 (10 nF) filters the output, and C6 (100 nF) decouples the sensor's supply.

**Voltage.** R2 (47 kΩ) and R3 (12 kΩ) divide VBUS by about 4.9. A full pack at 16.8 V gives 3.42 V, and an empty pack at 13.2 V gives 2.68 V. Both are safe for the Nano's 5 V ADC. The two resistors are 1 %, because their ratio sets the accuracy of the reading. C2 (100 nF) filters the result.

## 12 V branch

U2 is a Pololu D42V110F12 step-down module. It gives 12 V at up to 9 A from the 13.2 to 16.8 V input. Its ENA, PFM and ENB pins are left unconnected, which keeps the module enabled.

**Power good.** U2's PG pin is open-drain. It pulls the line low when the 12 V output is out of range. R5 (100 kΩ) pulls the line up to 5 V, the Nano's logic level. Board 2 adds a 1 MΩ pull-down, so an unplugged cable reads as "not good" and the vehicle cannot arm.

**Outputs.** Each 12 V output has its own fuse, sized for its own cable. A fault on one output blows only its own fuse.

| Fuse | Output | Load | Fuse runs at |
| --- | --- | --- | --- |
| F1, ATO 7.5 A | J3, Jetson Orin Nano | up to 4.2 A | 56 % |
| F2, ATO 3 A | J4, SICK picoScan150 | up to 1.42 A | 47 % |
| F3, ATO 2 A | J5, safety light | about 0.25 A | 13 % |
| F4, ATO 2 A | J6 pin 1, Board 2 coils | up to 0.8 A | 40 % |

D4, a P6KE16A TVS diode, guards the Jetson output against spikes. The Jetson is the most expensive part on the vehicle.

## 5 V branch

U3 is an LM2596S-5.0 switching regulator, protected by F5 (ATO 5 A) on its input. Its internal switch turns VBUS on and off 150,000 times a second. L1 (33 µH) turns the resulting pulses into a nearly steady current, and C4 (220 µF) smooths the ripple. The FB pin reads the output, and the chip adjusts the switch timing to hold 5.0 V.

D5 must be a Schottky diode (1N5824). It carries L1's current while the switch is off. An ordinary rectifier such as the 1N4007 stops conducting too slowly for a 6.7 µs switching cycle. It would short VBUS to ground briefly in every cycle.

The regulator is built on the board instead of bought as a module. A module carries the same chip with the inductor, diode and capacitors already fitted. Cheap modules often carry copied chips and an adjustable trimmer that can drift. The final choice between the two is still open with the team.

**Crowbar.** If U3's switch fails short, up to 16.8 V reaches every 5 V part. The 5 V loads draw only about 0.3 A, so F5 would not blow. D6 (6.2 V zener), R6 (100 Ω), R7 (1 kΩ) and D7 (BT151-500R SCR) form a crowbar against this. Above about 7 to 8 V, the zener drives current into the SCR's gate. The SCR shorts the rail, F5 blows, and the 5 V parts survive. R7 holds the gate low in normal use, so noise cannot fire the SCR.

## Link to Board 2 (J6)

J6 is a Molex Micro-Fit 3.0, 2 × 4, latching and keyed.

| Pin | Signal | Purpose |
| --- | --- | --- |
| 1 | COIL_12V | 12 V for Board 2's relay and contactor coils, through F4 |
| 2 | +5V | Supply for the Nano and the radio |
| 3, 4, 8 | GND | Returns. Separate pins keep coil currents off the sense signals' ground |
| 5 | PG | 12 V health. High means good |
| 6 | VBAT_SENSE | Battery voltage, divided by about 4.9 |
| 7 | IBAT_SENSE | Battery current, from the WCS1700 |

J7 and J8 are JST XH 2-pin connectors. They supply +5 V and GND to the WCS1700 sensors on the two motor leads.

The cable between the two boards must keep the same pin numbers at both ends. A mirrored 2 × 4 cable would put 12 V on a signal pin.

## Load budget

The stress case assumes every 12 V load at its maximum at the same time.

| Quantity | Value |
| --- | --- |
| 12 V rail | 6.7 A, 80 W |
| 5 V rail | under 0.3 A, 1.5 W |
| Power from the pack, at about 90 % efficiency | about 91 W |
| Pack current, full pack (16.8 V) | about 5.4 A |
| Pack current, empty pack (13.2 V) | about 6.9 A, taken as 7.3 A for margin |
| Main fuse loading | 73 % of 10 A |

Branch currents add up only at VBUS, before the regulators. A regulator keeps the power roughly constant but changes the voltage, so its input and output currents differ. In normal running the pack current is about 4 to 5 A.

## Components

| Ref | Part | Value or type |
| --- | --- | --- |
| U1 | Pololu #5383 | Ideal diode, 4 to 60 V, 12 A |
| U2 | Pololu D42V110F12 | 12 V step-down module |
| U3 | LM2596S-5.0 | 5 V switching regulator, TO-263-5 |
| U4 | Winson WCS1700 | Hall-effect current sensor |
| D1, D4 | P6KE20A, P6KE16A | TVS diodes |
| D5 | 1N5824 | Schottky diode, 3 A |
| D6 | Zener | 6.2 V |
| D7 | BT151-500R | SCR, TO-220 |
| D2, D3, D8 | LED | VIN, 12 V and 5 V indicators |
| F1 to F5 | ATO blade fuses | 7.5 A, 3 A, 2 A, 2 A, 5 A |
| L1 | Inductor | 33 µH, 3 A |
| C1, C3 | Electrolytic | 470 µF, 35 V |
| C4 | Electrolytic | 220 µF, 10 V |
| C2, C6 | Ceramic | 100 nF |
| C5 | Ceramic | 10 nF |
| R1, R4, R8 | LED resistors | 6.8 kΩ, 4.7 kΩ, 1.5 kΩ |
| R2, R3 | Divider, 1 % | 47 kΩ, 12 kΩ |
| R5 | PG pull-up | 100 kΩ |
| R6, R7 | Crowbar gate | 100 Ω, 1 kΩ |
| J1 | XT60 | Battery input |
| J2 | Solder pads | WCS1700 wire loop |
| J3 | XT30 | Jetson |
| J4, J5 | Pluggable terminals | 5.08 mm lidar, 3.81 mm light |
| J6 | Micro-Fit 3.0, 2 × 4 | Board 2 link |
| J7, J8 | JST XH, 2-pin | Motor current sensors |

## Open items

- Footprints for all parts, including custom footprints for U1, U2, U4 and the J2 pads.
- Whether F1 and F5 sit on the board or stay inline in their cables.
- LM2596 built on the board or bought as a module.
- Connectors are not yet in the procurement list.
- The 12 V regulator's dropout and efficiency at 7 A, from Pololu's graphs.
- Track widths checked against IPC-2152 before layout. IPC-2221 gives 4 mm for the 10 A path in 2 oz copper.
- The safety light, a 12 V lamp or 5 V WS2812B LEDs.
