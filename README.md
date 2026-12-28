# Board 1: Logic power board

Logic power distribution board for the AGV team's IGVC 2027 vehicle, IIT Kharagpur.
Designed by Arpit Aggarwal.

![The board in 3D, seen from above](docs/figures/board_3d_top.png)

*All parts in place, in the 3D view of KiCad. The modules U1, U2 and U4 and the connectors J3 and J6 have no 3D model, so only their pads and outlines are shown.*

## Status at a glance

| Stage | Status |
| --- | --- |
| Schematic | Complete, revision 0.2. ERC clean (0 errors, 0 warnings) |
| Footprints | Complete. Every part has a footprint, including custom footprints for U1, U2 and U4 |
| PCB layout | Board outline, stackup, design rules and net classes set. All parts placed. Routing and DRC remain |
| Gerbers and fabrication | Not started |
| Build and test | Not started |

## What the board does

Board 1 takes the 4S logic battery and turns it into the two supply rails for the vehicle's logic side. It protects the input and fuses each output. It sends three health signals to Board 2, the safety board, and supplies 5 V to Board 3.

The logic electronics are split across three boards. Board 1 handles power. Board 2 handles the emergency stop and the safety relays. Board 3 interfaces with the drive and takes only 5 V and GND from Board 1. No board carries traction current, and the traction ground never reaches Board 1.

| Rail | Source | Loads |
| --- | --- | --- |
| VBUS, 13.2 to 16.8 V | Logic pack, after the input protection | Both regulators, battery voltage sensing |
| +12 V | Pololu D42V110F12 module | Jetson Orin Nano, SICK picoScan150 lidar, safety light, Board 2 relay and contactor coils |
| +5 V | LM2596S-5.0, built on the board | Board 2's Arduino Nano and radio, Board 3, three WCS1700 current sensors |

![Full schematic](docs/figures/schematic_full.png)

*The complete Board 1 schematic, revision 0.2. A full-resolution PDF is in [`docs/schematic.pdf`](docs/schematic.pdf).*

## Repository contents

| Path | Contents |
| --- | --- |
| `pdb_design_board/pdb_design_board.kicad_sch` | Schematic |
| `pdb_design_board/pdb_design_board.kicad_pcb` | PCB, with outline, rules, net classes and all parts placed |
| `pdb_design_board/pdb_design_board.kicad_pro` | KiCad project file, including net classes |
| `pdb_design_board/AGV_Footprints.pretty/` | Custom footprints for the Pololu #5383, the Pololu D42V110F12 and the WCS1700 |
| `pdb_design_board/fp-lib-table` | Registers `AGV_Footprints` as a project footprint library |
| `pdb_design_board/sym-lib-table` | Registers `AGV_proj1_lib` as a project symbol library |
| `AGV_proj1_lib.kicad_sym` | Custom symbols for the Pololu #5383, the Pololu D42V110F12 and the WCS1700 |
| `docs/schematic.pdf` | Schematic plot |
| `docs/placement_log.md` | Coordinates of every placed part, round by round |
| `docs/figures/` | Figures used in this README |

The project was made in KiCad 10. Open `pdb_design_board/pdb_design_board.kicad_pro`. Both custom libraries are registered in the project's own library tables, so they load with the project.

## Power path

```txt
Logic pack + ─ 10 A fuse ─ master switch ─►  (both off the board, at the battery)

J1 XT60 ─► U1 ideal diode ─► D1 TVS ─► J2 loop through U4 WCS1700 ─► VBUS
VBUS ─┬─► U2 12 V regulator ─┬─ F1 7.5 A ─► J3 XT30 ─► Jetson
      │                      ├─ F2 3 A ───► J4 ─► lidar
      │                      ├─ F3 2 A ───► J5 ─► safety light
      │                      └─ F4 2 A ───► J6 ─► Board 2 coils
      └─► F5 5 A ─► U3 LM2596 ─► crowbar ─► +5 V ─► J6, J7, J8, J9
```

## Input protection

The 10 A main fuse sits at the battery, not on the board. A fuse protects the wire after it, so a fuse at the battery protects the whole cable to J1.

**Reverse polarity.** U1, a Pololu #5383 ideal diode, sits in the + line. It is a MOSFET with a controller, so it drops only about 37 mV at 7.3 A. A plain diode would drop about 0.7 V and waste about 5 W. With the battery reversed, U1 stays off and nothing flows.

**Voltage spikes.** D1, a P6KE20A TVS diode, clamps spikes on VBUS to ground. It sits after U1. A reversed battery would otherwise forward-bias it and drive current straight through it.

**Bulk capacitors.** C1 and C3, both 470 µF and 35 V surface-mount aluminium cans, sit at the two regulator inputs. The long battery wires cannot deliver the regulators' fast current pulses. The capacitors supply those pulses locally and damp the ringing on the input wires at switch-on.

## Battery sensing

**Current.** The WCS1700 (U4) is a Hall-effect sensor with a 9 mm hole. The main + wire leaves the board at J2 pin 1, passes three times through the hole and returns at J2 pin 2. Three turns give about 108 mV/A, with 2.5 V at 0 A. J2 is a 2-pin screw terminal rated 24 A, and the board has no power without the loop. C5 (10 nF) filters the output, and C6 (100 nF) decouples the sensor's supply.

**Voltage.** R2 (47 kΩ) and R3 (12 kΩ) divide VBUS by about 4.9. A full pack at 16.8 V gives 3.42 V, and an empty pack at 13.2 V gives 2.68 V. Both are safe for the Nano's 5 V ADC. The two resistors are 1 %, because their ratio sets the accuracy of the reading. C2 (100 nF) filters the result.

## 12 V branch

U2 is a Pololu D42V110F12 step-down module. It gives 12 V at up to 9 A from the 13.2 to 16.8 V input. Its ENA, PFM and ENB pins are left unconnected, which keeps the module enabled.

**Power good.** U2's PG pin is open-drain. It pulls the line low when the 12 V output is out of range. R5 (100 kΩ) pulls the line up to 5 V, the Nano's logic level. Board 2 adds a 1 MΩ pull-down, so an unplugged cable reads as "not good" and the vehicle cannot arm.

**Outputs.** Each 12 V output has its own fuse, sized for its own cable. A fault on one output blows only its own fuse. All five fuses sit in inline holders. Each holder's two leads go into a 2-pin screw terminal on the board, labelled with its fuse and load.

| Fuse | Output | Load | Fuse runs at |
| --- | --- | --- | --- |
| F1, ATO 7.5 A | J3, Jetson Orin Nano | up to 4.2 A | 56 % |
| F2, ATO 3 A | J4, SICK picoScan150 | up to 1.42 A | 47 % |
| F3, ATO 2 A | J5, safety light | about 0.25 A | 13 % |
| F4, ATO 2 A | J6 pin 1, Board 2 coils | up to 0.8 A | 40 % |

D4, a P6KE16A TVS diode, guards the Jetson output against spikes. The Jetson is the most expensive part on the vehicle.

## 5 V branch

U3 is an LM2596S-5.0 switching regulator, protected by F5 (ATO 5 A) on its input. Its internal switch turns VBUS on and off 150,000 times a second. L1 (33 µH) turns the resulting pulses into a nearly steady current, and C4 (220 µF, 25 V) smooths the ripple. The FB pin reads the output, and the chip adjusts the switch timing to hold 5.0 V.

D5 must be a Schottky diode (1N5822). It carries L1's current while the switch is off. An ordinary rectifier such as the 1N4007 stops conducting too slowly for a 6.7 µs switching cycle. It would short VBUS to ground briefly in every cycle.

The regulator is built on the board instead of bought as a module. A module carries the same chip with the inductor, diode and capacitors already fitted. Cheap modules often carry copied chips and an adjustable trimmer that can drift. The final choice between the two is still open with the team.

**Crowbar.** If U3's switch fails short, up to 16.8 V reaches every 5 V part. The 5 V loads draw only about 0.3 A, so F5 would not blow. D6 (6.2 V zener), R6 (100 Ω), R7 (1 kΩ) and D7 (BT151-500R SCR) form a crowbar against this. Above about 7 to 8 V, the zener drives current into the SCR's gate. The SCR shorts the rail, F5 blows, and the 5 V parts survive. R7 holds the gate low in normal use, so noise cannot fire the SCR.

## Rail indicator LEDs

Each rail has an LED that lights only when the rail is above a set voltage. The seniors asked for this. A plain LED lights at a fraction of its rail's voltage, so a sagging 12 V rail or a nearly empty pack would still show a lit LED. A threshold LED stays dark until the rail is healthy.

![Threshold LED circuit](docs/figures/threshold_led.png)

*The threshold circuit, repeated for each rail.*

The TLVH432 is a shunt reference with three pins: cathode (K), anode (A) and reference (REF). When REF is below 1.24 V, almost no current flows from K to A, and the LED stays dark. When REF rises above 1.24 V, the TLVH432 pulls K down to about 1.24 V and the LED current flows. A divider from the rail sets REF, so the LED turns on at

```txt
V_threshold = 1.24 V × (1 + R_top / R_bot)
```

A 100 nF capacitor on REF filters the regulators' switching ripple, so the LED does not flicker near the threshold. With 1 % divider resistors and the TLVH432A's 0.5 % reference, each threshold is accurate to about 1.5 %. The TLVH432 is used instead of the TLVH431 because its SOT-23 pinout (K = 1, REF = 2, A = 3) matches the KiCad TL431DBZ symbol.

| Rail | Shunt | R_top | R_bot | Threshold | LED resistor | LED current |
| --- | --- | --- | --- | --- | --- | --- |
| VIN (13.2 to 16.8 V) | U5 | R9, 97.6 kΩ | R10, 10 kΩ | 13.3 V, just above the empty pack | R1, 4.7 kΩ | 2.2 to 2.9 mA |
| 12 V | U6 | R11, 80.6 kΩ | R12, 10 kΩ | 11.2 V, about 94 % of the rail | R4, 3.9 kΩ | 2.2 mA |
| 5 V | U7 | R13, 27.4 kΩ | R14, 10 kΩ | 4.6 V, about 93 % of the rail | R8, 680 Ω | 2.6 mA |

Together the three LEDs show where power stops. D2 alone lit means the input is fine but the regulators are not running. D2 and D3 lit with D8 dark means the 5 V branch has failed or the crowbar has fired. D2 dark with the pack connected means the pack is below about 3.3 V per cell.

## Connectors

**Link to Board 2 (J6).** J6 is a Molex Micro-Fit 3.0, 2 × 4, latching and keyed.

| Pin | Signal | Purpose |
| --- | --- | --- |
| 1 | COIL_12V | 12 V for Board 2's relay and contactor coils, through F4 |
| 2 | +5V | Supply for the Nano and the radio |
| 3, 4, 8 | GND | Returns. Separate pins keep coil currents off the sense signals' ground |
| 5 | PG | 12 V health. High means good |
| 6 | VBAT_SENSE | Battery voltage, divided by about 4.9 |
| 7 | IBAT_SENSE | Battery current, from the WCS1700 |

The cable between the two boards must keep the same pin numbers at both ends. A mirrored 2 × 4 cable would put 12 V on a signal pin.

**5 V feeds (J7, J8, J9).** J7 and J8 are JST XH 2-pin connectors that supply +5 V and GND to the WCS1700 sensors on the two motor leads. J9, also a JST XH 2-pin connector, supplies +5 V and GND to Board 3. The XH connector holds by friction, an accepted exception to the brief's locking-connector rule.

## Load budget

The stress case assumes every 12 V load at its maximum at the same time.

| Quantity | Value |
| --- | --- |
| 12 V rail | 6.7 A, 80 W |
| 5 V rail | under 0.3 A, 1.5 W (Board 3's share still to be confirmed) |
| Power from the pack, at about 90 % efficiency | about 91 W |
| Pack current, full pack (16.8 V) | about 5.4 A |
| Pack current, empty pack (13.2 V) | about 6.9 A, taken as 7.3 A for margin |
| Main fuse loading | 73 % of 10 A |

Branch currents add up only at VBUS, before the regulators. A regulator keeps the power roughly constant but changes the voltage, so its input and output currents differ. In normal running the pack current is about 4 to 5 A.

## Footprints

Every resistor, capacitor and LED is surface-mount (1206 for the small parts), as the brief asks. Connectors, modules, the TVS diodes, the buck diode and the SCR are through-hole, because they carry high current or take cable strain.

| Ref | Footprint |
| --- | --- |
| U1, U2, U4 | Custom, in `AGV_Footprints.pretty`, drawn from the makers' dimension drawings |
| U3 | TO-263-5, tab on pin 3 |
| U5, U6, U7 | SOT-23 |
| L1 | Bourns SRR1260 |
| C1, C3 / C4 | SMD aluminium can, 10 × 10 mm / 8 × 10 mm |
| R1 to R14, C2, C5 to C9, D2, D3, D8 | 1206 |
| D1, D4 / D5 / D6 | DO-15 / DO-201AD / DO-41 |
| D7 | TO-220, vertical |
| J1 / J3 | AMASS XT60 male, vertical / AMASS XT30PW female, right-angle |
| J2, F1 to F5 | Phoenix MKDS 3/2-5,08 screw terminal |
| J4 / J5 | Phoenix MSTBA 5.08 mm / MCV 3.81 mm |
| J6 | Molex Micro-Fit 3.0 43045-0812, 2 × 4 |
| J7, J8, J9 | JST XH B2B-XH-A, 2-pin |

![Custom footprints](docs/figures/footprint_preview.png)

*The three custom footprints. The Pololu drawings show the D42V110F12 from below, so its footprint is mirrored to the top view.*

The 12 V regulator is joined to the board by 14 AWG solid-wire links through its power holes and held on M2 standoffs. The ideal diode is joined by 18 AWG solid-wire links through its slots. A 0.1 inch header pin carries only about 3 A, so headers alone are not used on the main path.

## PCB layout

### Board outline and stackup

The board is 100 × 100 mm, drawn in KiCad from (50, 50) to (150, 150). Four M3 mounting holes sit 4 mm in from each corner. No part comes within 3.45 mm of a hole's centre.

| Layer | Material | Thickness |
| --- | --- | --- |
| F.Cu | Copper, 2 oz | 0.07 mm |
| Core | FR4 | 1.44 mm |
| B.Cu | Copper, 2 oz | 0.07 mm |
| Total | | 1.6 mm |

### Design rules

| Rule | Value |
| --- | --- |
| Minimum clearance | 0.2 mm |
| Minimum track width | 0.2 mm |
| Minimum annular ring | 0.15 mm |
| Minimum via diameter / drill | 0.6 mm / 0.3 mm |
| Copper to board edge | 0.5 mm |

### Track widths (IPC-2152)

Each track is sized for the rating of the fuse that protects it, at a 20 °C rise in 2 oz (2.74 mil) external copper. The IPC-2152 external chart is used through a published curve fit, which gives the cross-section A in square mils:

```txt
A = (117.555 × ΔT^-0.913 + 1.15) × I^(0.84 × ΔT^-0.108 + 1.159)
W = A / 2.74 mil,   1 mil = 0.0254 mm
```

For the 10 A main path at ΔT = 20 °C, the first bracket is 8.78 and the exponent is 1.767. The cross-section is 8.78 × 10^1.767 = 513 mil², so the width is 513 / 2.74 = 187 mil, or 4.76 mm. The track is drawn at 5 mm. As a cross-check, IPC-2221 (I = 0.048 × ΔT^0.44 × A^0.725) gives only 2.38 mm, so the wider IPC-2152 result is used.

| Track | Design current | IPC-2152 width | IPC-2221 width | Width used |
| --- | --- | --- | --- | --- |
| Main path (J1 to VBUS, 12 V module) | 10 A | 4.76 mm | 2.38 mm | 5 mm |
| Jetson output | 7.5 A | 2.86 mm | 1.60 mm | 3 mm |
| 5 V branch | 5 A | 1.40 mm | 0.91 mm | 1.5 mm |
| Lidar output | 3 A | 0.57 mm | 0.45 mm | 1 mm |
| Safety light and coil supply | 2 A | 0.28 mm | 0.26 mm | 1 mm |

![Track widths](docs/figures/track_widths_ipc2152.png)

A 60 mm run of 5 mm track has about 2.9 mΩ of resistance, so at 10 A it drops about 29 mV and dissipates about 0.29 W.

### Net classes

| Net class | Nets | Track | Clearance | Via / hole |
| --- | --- | --- | --- | --- |
| Main_10A | VIN_RAW, VIN_PROT, VBUS, +12V, GND | 5 mm | 0.3 mm | 1.2 / 0.6 mm |
| Out_7A5 | OUT_JETSON | 3 mm | 0.3 mm | 1.2 / 0.6 mm |
| Pwr_5A | VIN_5V, SW_5V, +5V | 1.5 mm | 0.3 mm | 1.0 / 0.5 mm |
| Out_3A | OUT_LIDAR, OUT_LIGHT, COIL_12V | 1 mm | 0.25 mm | 0.8 / 0.4 mm |
| Default | All signal nets | 0.3 mm | 0.2 mm | 0.6 / 0.3 mm |

### Placement

The board's position in the vehicle is not fixed yet, so the layout follows a default edge plan. The battery enters on the left edge. The 12 V outputs leave from the top edge, each fuse terminal beside its output connector. The Board 2 link, the 5 V fuse and the 5 V feeds leave from the right edge. The rail LEDs go along the bottom edge. Every terminal's wire opening faces outward. J2 and U4 sit inline on the main power path, so the WCS1700 loop wire never leaves the board area (Arpit Aggarwal).

![Layout in the KiCad board editor](docs/figures/board_layout.png)

*The layout in the KiCad board editor. The thin lines show connections that still need tracks.*

![The board in 3D, seen from the side](docs/figures/board_3d.png)

*The 3D view from the edge with the Board 2 link and the 5 V feeds.*

| Round | Parts | Status |
| --- | --- | --- |
| 1. Input path and 12 V module | J1, U1, D1, J2, U4, C1, U2 | Placed |
| 2. Fuse terminals and connectors | F1 to F5, J3 to J9 | Placed |
| 3. 5 V regulator | U3, C3, D5, L1, C4 | Placed |
| 4. Crowbar, sensing and indicators | D4, D6, D7, R1 to R14, C2, C5 to C9, U5 to U7, D2, D3, D8 | Placed |

Exact coordinates are in [`docs/placement_log.md`](docs/placement_log.md).

## Components

| Ref | Part | Value or type |
| --- | --- | --- |
| U1 | Pololu #5383 | Ideal diode, 4 to 60 V, 12 A |
| U2 | Pololu D42V110F12 | 12 V step-down module, 9 A |
| U3 | LM2596S-5.0 | 5 V switching regulator, TO-263-5 |
| U4 | Winson WCS1700 | Hall-effect current sensor |
| U5, U6, U7 | TLVH432ACDBZR | Shunt references for the rail LEDs |
| D1, D4 | P6KE20A, P6KE16A | TVS diodes |
| D5 | 1N5822 | Schottky diode, 40 V, 3 A |
| D6 | Zener | 6.2 V |
| D7 | BT151-500R | SCR, TO-220 |
| D2, D3, D8 | LED | VIN, 12 V and 5 V threshold indicators |
| F1 to F5 | ATO blade fuses | 7.5 A, 3 A, 2 A, 2 A, 5 A, in inline holders on screw terminals |
| L1 | Inductor | 33 µH, 3 A |
| C1, C3 | Aluminium electrolytic, SMD | 470 µF, 35 V |
| C4 | Aluminium electrolytic, SMD | 220 µF, 25 V |
| C2, C6, C7, C8, C9 | Ceramic | 100 nF |
| C5 | Ceramic | 10 nF |
| R1, R4, R8 | LED resistors | 4.7 kΩ, 3.9 kΩ, 680 Ω |
| R9 to R14 | Threshold dividers, 1 % | 97.6 k / 10 k, 80.6 k / 10 k, 27.4 k / 10 k |
| R2, R3 | Battery divider, 1 % | 47 kΩ, 12 kΩ |
| R5 | PG pull-up | 100 kΩ |
| R6, R7 | Crowbar gate | 100 Ω, 1 kΩ |
| J1 | XT60 | Battery input |
| J2 | Screw terminal, 2-pin | WCS1700 wire loop |
| J3 | XT30 | Jetson |
| J4, J5 | Pluggable terminals | 5.08 mm lidar, 3.81 mm light |
| J6 | Micro-Fit 3.0, 2 × 4 | Board 2 link |
| J7, J8 | JST XH, 2-pin | Motor current sensors |
| J9 | JST XH, 2-pin | 5 V feed to Board 3 |

## Next steps

1. Route the board. The ground pour on B.Cu and the keep-outs around the mounting holes are already defined. Use several large vias wherever a power path changes layer.
2. Run DRC, then generate Gerbers and drill files.

## Open items

- LM2596 built on the board or bought as a module.
- Board 3's 5 V current, to confirm that J9 stays within the JST XH 3 A rating.
- Connector part choices are left to the seniors.
- The 12 V regulator's dropout and efficiency at 7 A, from Pololu's graphs.
- The safety light, a 12 V lamp or 5 V WS2812B LEDs.
- The gauge of the lidar's and the lamp's own leads, which must be 24 AWG or thicker.
- The board's position in the vehicle, which may change the edge plan.
