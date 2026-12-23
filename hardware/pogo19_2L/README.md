# POGO19 R1: 12-channel pogo board, REF centre and RLD ring, 2-layer

An alternative layout to [POGO18](../pogo18_2L). The **centre pin is the reference**, a **ring of six RLD pins** surrounds it, and the **12 outer pins are channels**: CH1-6 from one [diff flex board](../xiao_ads1299_diff_flex_2L) fitted with an **ADS1299-6**, CH7-12 from a second one stacked above it. The board has the same outline and stack headers as POGO18 R2, so the stack sits directly on it.

![POGO19 R1 top and bottom](plots/POGO19_R1_top_bottom.png)

- **Size:** 26.0 × 29.4 mm, 2 layers. Stack footprint plus a 26 mm pogo circle.
- **Pins:** 19 SMD pogo pins on the bottom: 12 channels on the outer ring (r 10.5 mm), 6 RLD on the inner ring (r 5.5 mm), REF at the centre.
- **Header pins:** the same 8 as POGO18 R2. **J3/J5** = GUARD (ADS-board J4/J5 pin 1), **J4** = BIASOUT (ADS J4 pin 2), **J6** = unused corner pin, **H1-H4** = four XIAO-row pins (D2, D4, 3V3, D9) for mechanical support only, with no copper connection.

## How it works

- **Inputs:** each outer pin feeds one INxP of an ADS1299-6 (IN1P-IN6P). Pins 15 and 17 of each flex connector (IN7P/IN8P on an 8-channel chip) are left open.
- **Reference:** SRB1 of both boards → R1 (10 kΩ) → pad **TP1**. Bridge **JP1** (ships open) to connect the centre REF pin, or leave it open and solder an external REF wire (earlobe or mastoid) to TP1. Set **MISC1.SRB1 = 1** on both boards.
- **Right-leg drive:** BIASOUT comes up header **J4** → R2 (10 kΩ, bottom) → pad **TP2**. Bridge **JP2** (ships open) to drive the six-pin RLD ring, or leave it open and wire TP2 to an external RLD electrode. Power the bias amplifier down on the other board (CONFIG3 PD_BIAS = 0).
- **Why a ring:** six tied RLD pins give a low-impedance common-mode drive all round the reference, and they sit between REF and every channel, so they also shield the reference.
- **Guard:** both layers are guard pour, stitched with vias, tied to the stack's guard through J3/J5 and the connector tabs. Wrap the flex cables in copper tape tied to guard.
- **No input resistors:** only REF and RLD have series resistors. Run the stack from a battery or isolated USB supply while it touches skin.

## Pin map

Seen from the **top (stack) side**; x right, y toward the cable edge (mm, XIAO centre = origin). Angles counter-clockwise from the right around the array centre (0, −1.75).

| Pin | Signal | Goes to | Position (x, y mm) | Ring |
|---|---|---|---|---|
| P1 | CH1 | lower board, J1 | (10.14, 0.97) | outer, 345° |
| P2 | CH2 | lower board, J1 | (2.72, -11.89) | outer, 75° |
| P3 | CH3 | lower board, J1 | (7.42, -9.17) | outer, 45° |
| P4 | CH4 | lower board, J1 | (10.14, -4.47) | outer, 15° |
| P5 | CH5 | lower board, J1 | (7.42, 5.67) | outer, 315° |
| P6 | CH6 | lower board, J1 | (2.72, 8.39) | outer, 285° |
| P7 | CH7 | upper board, J2 | (-10.14, 0.97) | outer, 195° |
| P8 | CH8 | upper board, J2 | (-7.42, 5.67) | outer, 225° |
| P9 | CH9 | upper board, J2 | (-2.72, 8.39) | outer, 255° |
| P10 | CH10 | upper board, J2 | (-10.14, -4.47) | outer, 165° |
| P11 | CH11 | upper board, J2 | (-7.42, -9.17) | outer, 135° |
| P12 | CH12 | upper board, J2 | (-2.72, -11.89) | outer, 105° |
| P13 | REF | R1 → SRB1 (JP1) | (0.00, -1.75) | centre |
| P14 | RLD | R2 ← BIASOUT (JP2) | (4.76, 1.00) | inner, 330° |
| P15 | RLD | R2 ← BIASOUT (JP2) | (0.00, 3.75) | inner, 270° |
| P16 | RLD | R2 ← BIASOUT (JP2) | (-4.76, 1.00) | inner, 210° |
| P17 | RLD | R2 ← BIASOUT (JP2) | (-4.76, -4.50) | inner, 150° |
| P18 | RLD | R2 ← BIASOUT (JP2) | (0.00, -7.25) | inner, 90° |
| P19 | RLD | R2 ← BIASOUT (JP2) | (4.76, -4.50) | inner, 30° |

## Flex cables

Same as POGO18: FH12-18S-0.5SH(55) bottom-contact connectors on the top side, standard same-side (type A) 18-pin 0.5 mm cables that U-turn up into each ADS board's J3. Pin *m* here meets ADS pin 19 − *m*: pin 1 = SRB1, pins 3, 5 … 13 = IN1P … IN6P. J1 goes to the lower board, J2 to the upper.

## Assembly

1. **Top side:** J1, J2 and R1. **Bottom side:** R2.
2. **Jumpers:** bridge JP1 and JP2 for a fully local array, or leave them open and wire TP1/TP2.
3. **Pogo pins:** hand-solder the 19 pins on the bottom pads, square to the board.
4. **Header pins:** solder single 2.54 mm pins into J3-J6 and H1-H4 from the top, then lower the stack onto them and solder at the stack end (J4/J5 holes and the XIAO row).
5. **Cables:** fit both flex cables (J1 first), wrap them in copper tape and tie it to guard.

## Checks

- **Design rules:** no clearance errors and nothing unconnected; the only notes are library-name notes for this board's own footprints.
- **Vias:** no via in any pad. **Guard:** every pour piece connects to the guard net.
- **Schematic:** drawn from the board; its netlist matches the PCB net for net.

## Files

| File | Contents |
|---|---|
| `POGO19_R1.kicad_pcb` / `.kicad_pro` / `.kicad_sch` | KiCad 7 board, rules and schematic |
| `gerber/` | Gerbers and drill file |
| `POGO19_R1_BOM.csv` | Bill of materials |
| `plots/*_top_bottom.png`, `*_layers.png`, `*_schematic.pdf` | Both sides, copper by net, schematic |
