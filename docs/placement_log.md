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

## Rounds 3 and 4 (placed December 2026)

Round 3: U3, C3, L1, D5, C4. Round 4: crowbar (D6, D7, R6, R7), sensing (R2, R3, C2, R5), D4, C5, C6, LEDs and thresholds (D2, D3, D8, U5 to U7, R1, R4, R8 to R14, C7 to C9).

All of these parts are placed. Their coordinates are not listed here yet.
