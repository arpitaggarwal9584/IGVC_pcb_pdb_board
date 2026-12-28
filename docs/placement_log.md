# Board 1 placement log

Positions read from `pdb_design_board.kicad_pcb`. Coordinates are KiCad sheet coordinates in mm (origin at the sheet's top-left corner, Y grows downward). Each position is the footprint's anchor, not its edge. Rotation is in degrees, counter-clockwise.

## Board

| Item | Value |
|---|---|
| Outline (Edge.Cuts) | (50, 50) to (150, 150), 100 x 100 mm |
| Mounting holes, M3 | (54, 54), (146, 54), (54, 146), (146, 146) |

## Round 1: 10 A path (placed 2 Dec 2026)

| Ref | Part | X | Y | Rotation | Anchor |
|---|---|---|---|---|---|
| J1 | XT60, male, vertical | 58.000 | 117.000 | -90 | pin 1 |
| U1 | Pololu #5383 ideal diode | 71.000 | 118.000 | 90 | centre |
| D1 | P6KE20A TVS, DO-15 | 75.000 | 129.000 | 0 | pin 1 |
| J2 | MKDS 3 screw terminal, WCS loop | 87.955 | 120.168 | 0 | pin 1 |
| U4 | WCS1700 | 74.000 | 136.000 | 0 | midpoint between pegs |
| C1 | 470 uF SMD can | 97.000 | 105.000 | 0 | centre |
| U2 | Pololu D42V110F12 | 74.000 | 90.000 | 0 | centre (moved down 4 mm in round 2 to clear J3) |

Layout decision: J2 and U4 sit inline on the power path (J1, U1, J2, C1, U2) instead of on the board edge, because the loop wire never leaves the board.

## Round 2: edge connectors and fuses (placed 2 Dec 2026)

Screw terminals (MKDS 3) have their wire openings on the side away from the pin-1 chamfer marker. At 0 degrees they face into the board, so the top edge uses 180 degrees and the right edge 90 degrees. J4 (MSTBA, right-angle) also faces into the board at 0 degrees and is turned to 180 degrees.

| Ref | Part | X | Y | Rotation |
|---|---|---|---|---|
| F1 | Jetson fuse terminal | 66.08 | 56.00 | 180 |
| J3 | XT30, Jetson | 74.00 | 64.65 | 0 |
| F2 | Lidar fuse terminal | 92.00 | 56.50 | 180 |
| J4 | Lidar connector | 104.55 | 60.50 | 180 |
| F3 | Light fuse terminal | 117.05 | 56.00 | 180 |
| J5 | Light connector | 123.61 | 55.14 | 0 |
| F4 | Coil-supply fuse terminal | 143.50 | 66.50 | 90 |
| J6 | Micro-Fit, Board 2 | 142.50 | 83.00 | 90 |
| F5 | 5 V branch fuse terminal | 143.67 | 95.50 | 90 |
| J9 | JST XH, Board 3 | 145.50 | 104.50 | 90 |
| J7 | JST XH, motor sensor L | 145.47 | 113.25 | 90 |
| J8 | JST XH, motor sensor R | 145.50 | 122.00 | 90 |

Checked: all on F.Cu, no courtyard overlaps, closest gaps 0.2 to 0.5 mm.

## Round 3: 5 V regulator (placed December 2026)

| Ref | Part | X | Y | Rotation |
|---|---|---|---|---|
| U3 | LM2596S-5.0 | 128.00 | 88.00 | -90 |
| C3 | 470 uF SMD can | 131.00 | 70.00 | 90 |
| D5 | 1N5822 Schottky | 119.00 | 81.50 | -90 |
| L1 | 33 uH inductor | 115.00 | 72.00 | 180 |
| C4 | 220 uF SMD can | 110.15 | 85.00 | -90 |

## Round 4: crowbar, sensing and indicators (placed December 2026)

| Ref | Part | X | Y | Rotation |
|---|---|---|---|---|
| D4 | P6KE16A TVS, Jetson output | 100.00 | 66.00 | -90 |
| D6 | 6.2 V zener, crowbar | 124.00 | 118.00 | 0 |
| D7 | BT151-500R, crowbar | 126.00 | 112.00 | 0 |
| R6 | 100 ohm, crowbar | 137.40 | 114.50 | 90 |
| R7 | 1 k, crowbar | 137.40 | 109.40 | 90 |
| R2 | 47 k, battery divider | 110.00 | 103.00 | 0 |
| R3 | 12 k, battery divider | 116.00 | 103.00 | 0 |
| C2 | 100 nF, battery divider | 122.00 | 103.00 | 0 |
| R5 | 100 k, PG pull-up | 128.00 | 103.00 | 0 |
| C5 | 10 nF, WCS1700 output | 78.00 | 144.50 | 0 |
| C6 | 100 nF, WCS1700 supply | 72.00 | 144.50 | 0 |
| D2 | VIN LED | 92.00 | 145.50 | 0 |
| D3 | 12 V LED | 107.00 | 145.50 | 0 |
| D8 | 5 V LED | 122.00 | 145.50 | 0 |
| U5 | TLVH432, VIN | 95.20 | 137.50 | 0 |
| U6 | TLVH432, 12 V | 110.20 | 137.50 | 0 |
| U7 | TLVH432, 5 V | 125.20 | 137.50 | 0 |
| R1 | 4.7 k, VIN LED | 88.80 | 141.00 | 0 |
| R4 | 3.9 k, 12 V LED | 103.80 | 141.00 | 0 |
| R8 | 680 ohm, 5 V LED | 118.80 | 141.00 | 0 |
| R9 | 97.6 k, VIN | 88.80 | 134.00 | 0 |
| R10 | 10 k, VIN | 95.20 | 134.00 | 0 |
| R11 | 80.6 k, 12 V | 103.80 | 134.00 | 0 |
| R12 | 10 k, 12 V | 110.20 | 134.00 | 0 |
| R13 | 27.4 k, 5 V | 118.80 | 134.00 | 0 |
| R14 | 10 k, 5 V | 125.20 | 134.00 | 0 |
| C7 | 100 nF, VIN | 88.80 | 137.50 | 0 |
| C8 | 100 nF, 12 V | 103.80 | 137.50 | 0 |
| C9 | 100 nF, 5 V | 118.80 | 137.50 | 0 |
