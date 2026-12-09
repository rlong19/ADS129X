# POGO18 R1: 16-channel pogo-pin electrode board, 2-layer

A 26 mm round dry-electrode board. It puts 16 recording pins, a reference pin and a right-leg-drive pin on one spot of the scalp, such as Pz. The pin layout follows FreeEEG16-alpha2. The board sits directly under a stack of two [8-channel differential flex boards](../xiao_ads1299_diff_flex_2L) and connects to them with two 18-pin 0.5 mm flex cables.

- **Size:** 26.0 mm round, 2 layers, about 1.6 mm thick.
- **Parts on the top (stack) side:** two Hirose FH12-18 connectors, two 0603 resistors and one solder jumper.
- **Parts on the bottom (scalp) side:** only the 18 pogo pins.

![top and bottom](plots/POGO18_R1_top_bottom.png)

## How it works

- **Inputs:**
  - Each pogo pin feeds one positive input (INxP) of an ADS1299.
  - **CH1-8** go through **J1** to the lower ADS board, and **CH9-16** through **J2** to the upper one.
- **Reference:**
  - The centre **REF** pin goes through R1 (10 kΩ) and solder jumper JP1 to **SRB1** on *both* boards.
  - Set **MISC1.SRB1 = 1** on both, so every channel is measured against REF.
  - The boards' IN-N contacts aren't used on this board.
- **Right-leg drive:**
  - The other centre pin, **RLD**, is driven by BIASOUT from the board that runs the bias amplifier.
  - The connection is one wire from that board's J4 pin 2 to pad **W1**, then through R2 (10 kΩ).
  - Power the bias amplifier down on the other board (CONFIG3 PD_BIAS = 0).
- **Guard:**
  - Both copper layers are guard pour, apart from the pads and traces.
  - The bottom (scalp) side is almost a solid guard sheet behind the pins, stitched to the top every few millimetres.
  - The guard reaches this board through the connectors' metal tabs and pad **TP1**.
  - Wrap each flex cable in copper tape on both faces. Solder the tape to TP1 at this end and to GUARD at the ADS end.
- **No input resistors:** only REF and RLD have series resistors. The 16 inputs connect straight through to the ADS1299. Its inputs have their own ESD diodes, but nothing limits current into them in a fault. Run the stack from a battery or an isolated USB supply, not a mains-powered laptop, while it touches skin.

## Pin map

The map is shown from the **top (stack) side**, with the cable edge at the bottom. Angles run counter-clockwise from the right.

| Pin | Channel | Board / connector | Position (x, y mm) | Ring |
|---|---|---|---|---|
| P1 | CH1 | lower, J1 | (−7.43, −7.43) | outer, 225° |
| P2 | CH2 | lower, J1 | (−10.14, −2.72) | outer, 195° |
| P3 | CH3 | lower, J1 | (−2.75, −4.77) | inner, 240° |
| P4 | CH4 | lower, J1 | (−2.72, −10.15) | outer, 255° |
| P5 | CH5 | lower, J1 | (2.72, −10.15) | outer, 285° |
| P6 | CH6 | lower, J1 | (2.75, −4.77) | inner, 300° |
| P7 | CH7 | lower, J1 | (10.14, −2.72) | outer, 345° |
| P8 | CH8 | lower, J1 | (7.43, −7.43) | outer, 315° |
| P9 | CH9 | upper, J2 | (−10.14, 2.72) | outer, 165° |
| P10 | CH10 | upper, J2 | (−7.43, 7.43) | outer, 135° |
| P11 | CH11 | upper, J2 | (−2.75, 4.77) | inner, 120° |
| P12 | CH12 | upper, J2 | (−2.72, 10.15) | outer, 105° |
| P13 | CH13 | upper, J2 | (2.72, 10.15) | outer, 75° |
| P14 | CH14 | upper, J2 | (2.75, 4.77) | inner, 60° |
| P15 | CH15 | upper, J2 | (7.43, 7.43) | outer, 45° |
| P16 | CH16 | upper, J2 | (10.14, 2.72) | outer, 15° |
| P17 | REF | both (SRB1) | (−5.5, 0) | inner, 180° |
| P18 | RLD | W1 wire | (5.5, 0) | inner, 0° |

- **Rings:** the inner ring is 5.5 mm from the centre and the outer ring 10.5 mm.
- **Spacing:** each channel is 5.5–16 mm from REF.
- **Silkscreen:** channel numbers are printed next to each pin on the scalp side, and the connectors, jumper and wire pads are labelled on top.

## Flex cables

- **Connectors:** J1 and J2 are FH12-18S-0.5SH(55) bottom-contact connectors on the top side. Both cable entries face the same edge, the one with the GUARD pad.
- **Route:** each cable leaves that edge and makes a U-turn up into its ADS board's 18-pin connector, which sits on that board's underside.
- **Cable type:** standard same-side-contact (type A) 18-pin, 0.5 mm flex, about 30–60 mm long.
- **Pin order:** the U-turn reverses the pin order, so this board is laid out mirrored to match. Pin *m* here meets ADS pin 19 − *m*, as in the table below. Don't use a reversed (type B) cable.
- **Which cable goes where:** J1's cable is the short one, to the lower board. J2's goes to the upper board and lies flat over J1, so latch J1 first.

| Pogo-board pin | Signal | ADS-board pin |
|---|---|---|
| 1 | SRB1 (REF) | 18 |
| 3, 5 … 17 | IN1P … IN8P | 16, 14 … 2 |
| 2, 4 … 16, 18 | (unused SRB2 / IN-N) | 17, 15 … 1 |

## REF jumper JP1 (ships open)

| Bridge | REF comes from |
|---|---|
| **1-2 (P)** | the centre REF pogo pin P17, for a fully local array |
| **2-3 (W)** | a wire on pad **W2**, such as an earlobe or mastoid electrode, for full-amplitude signals referenced away from the array |

## Assembly

1. **Top side:** solder J1, J2, R1 and R2 (reflow or iron).
2. **JP1:** bridge it to P or W.
3. **Pogo pins:** hand-solder the 18 pins on the bottom pads, keeping them square to the board.
4. **RLD wire:** solder a thin wire from W1 to J4 pin 2 (BIASOUT) of the board that drives bias.
5. **Cables:** fit both flex cables, wrap them in copper tape, and solder the tape to TP1 and to GUARD on the ADS boards.

## Checks

- **Design rules:** no clearance errors and nothing unconnected. The only notes are library-name notes for this board's own footprints.
- **Vias:** `tools/check_via_in_pad.py` finds no via in any pad.
- **Guard:** every guard pour piece connects to the guard net. Bare slivers between the straight pad-to-via runs are too narrow to stitch.
- **Schematic:** drawn from the board; its netlist matches the PCB net for net.

## Files

| File | Contents |
|---|---|
| `POGO18_R1.kicad_pcb` / `.kicad_pro` / `.kicad_sch` | KiCad 7 board, rules and schematic |
| `gerber/` | Gerbers and drill file |
| `POGO18_R1_BOM.csv` | Bill of materials |
| `plots/*_top_bottom.png`, `*_layers.png`, `*_schematic.pdf` | Both sides, copper by net, schematic |
