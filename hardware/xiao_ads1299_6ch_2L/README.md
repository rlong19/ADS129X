# XIAO-ADS1299-6 6-channel shield, 2-layer, R1 (differential inputs)

A 6-channel version of the [ADS1299-4 2-layer R1.1](../xiao_ads1299_4ch_2L) board, built for the **ADS1299-6**. The ADS1299-6 uses the same TQFP-64 package and pinout. Every channel has its own positive and negative input on a **2×9 right-angle header**, J3.

Board size: **22.3 × 25.7 mm**. The R1.1 board is 20.1 × 25.8 mm.
- **Width:** a 2×9 header's outer pins sit 20.32 mm apart, so the board grows 2.2 mm wider. The outer four pads are narrowed to 1.38 mm across to keep that to a minimum.
- **Length:** the header moved 0.5 mm down to make room for the input fan-out. The outer-row labels and the title moved up between the two pad rows, and the edge now sits just below the header, leaving a thin continuous guard strip under the outer pads. That makes the board 0.1 mm shorter than R1.1.

![top and bottom](plots/XIAO_ADS1299_6ch_2L_R1_top_bottom.png)

## What changed from the ADS1299-4 R1.1

- **U1:** ADS1299-6PAG (tray, LCSC C717703) or ADS1299-6PAGR (reel, LCSC C2651578; Digi-Key 296-50891-2-ND).
- **Six differential inputs:** chip pins 16 down to 5 (IN1P, IN1N … IN6P, IN6N) all go to J3. Each channel takes one header column: P on the inner row, N on the outer row.
- **Unused pins tied to GND:** pins 1–4 (IN8N … IN7P, the channels the 6-channel part doesn't have) are tied straight to GND (AVSS) under the chip. TI's support forum recommends that for the missing channels of the smaller parts. JP6 and its AVDD/guard choice are gone.
- **Header pinout:** SRB1/SRB2 moved to the first column, so they leave the chip's corner and run straight to the header on the bottom layer. They no longer cross over through vias on the top. BIASOUT/GUARD and BIASINV/GUARD stay in the last two columns.
- **Bias routing on the top layer:**
  - BIASOUT and BIASINV leave the bottom layer through one via beside the chip.
  - Both run down the right side on the top layer to their header pins, clear of every input trace.
  - R3 moved 0.4 mm left to make room.
- **Input routing:**
  - All 12 inputs and both SRB lines are 0.15 mm traces on the bottom layer (the ADS side), with no vias and no crossings.
  - Each line drops straight from its chip pin, makes one bend of 45° steps sideways, and drops straight to its header pin.
  - The N lines pass between the inner-row pads at a 1.27 mm offset.
- **Guard:**
  - **Pocket beside the BIASOUT via:** a guard via fills the bottom-side pocket next to the BIASOUT via. On top, BIASINV runs 0.95 mm from BIASOUT, which leaves a guard channel to the main top pour.
  - **Pockets between IN5N/IN6P/IN6N:** on top, BIASOUT now leaves R3 on its left side and crosses to its header pin 0.3 mm above the header pads. That frees the column under the input fan-out for two more guard vias, so the bottom pockets between IN5N, IN6P and IN6N are filled and tied in. R3 moved 0.4 mm up.
  - **Top right corner:** a guard via ties in the top-side guard between the CS2 trace and BIASINV, right of the last XIAO pin.
  - **Ground at the side edges:** the CS1/CS2 traces (top) and SCK (bottom) run 0.65 mm in from the board edges, so the ground pour fills inside them and stays connected.
  - **Boundary:** the guard/ground boundary at the board edges sits above the last XIAO pins (D6 and D7/CS2), so guard covers the SRB1, SRB2 and IN1P lines where they pass under the XIAO header on both layers. Four ground vias there became guard vias.
  - **Top:** one continuous pour of about 157 mm² covers the whole input field.
  - **Bottom:** about 101 mm² of guard fills the header area and every gap between the input lines wide enough to hold a via. Eight vias tie the pockets between the fan-out lines to the top guard, and two more sit between the BIASOUT and BIASINV columns. The few slivers too narrow for a standard 0.6 mm via are left bare rather than floating.
- **Passives:** every resistor and capacitor is 0603 except C4. C4 (VCAP1) is a single 100 µF tantalum in 1206, in the spot the R2.3 boards used. It is polarised: the banded end goes on the pad marked **+**, nearer the chip. VCAP1 sits near 1.1 V, so a 6.3 V part runs far below its rating.

**Checks:**
- **Design rules:** no clearance errors and nothing unconnected. The only notes are the same library-footprint and silkscreen notes as R1.1.
- **Vias:** `tools/check_via_in_pad.py` finds no via in any part pad.
- **Traces:** every trace is straight or at 45°.
- **Guard pours:** every piece connects to the guard through a via or the main pour.
- **Schematic:** it was drawn from the board, and its netlist matches the PCB.

## Output header J3 (2×9, 2.54 mm, right angle)

Odd pins are on the inner row, even pins on the outer row. The bottom silkscreen labels every pin: inner-row labels sit above the header, outer-row labels between the two rows.

| Column | Inner row | Outer row | Silkscreen |
|---|---|---|---|
| 1 | 1 SRB1 | 2 SRB2 | SR1 / SR2 |
| 2 | 3 IN1P | 4 IN1N | 1+ / 1- |
| 3 | 5 IN2P | 6 IN2N | 2+ / 2- |
| 4 | 7 IN3P | 8 IN3N | 3+ / 3- |
| 5 | 9 IN4P | 10 IN4N | 4+ / 4- |
| 6 | 11 IN5P | 12 IN5N | 5+ / 5- |
| 7 | 13 IN6P | 14 IN6N | 6+ / 6- |
| 8 | 15 BIASOUT | 16 GUARD | BIA / GRD |
| 9 | 17 BIASINV | 18 GUARD | BI- / GRD |

This is **not pin-compatible** with the 4-channel board. The SRB pins moved from column 5 to column 1.

**Wiring options:**
- **Differential (bipolar montage):** wire each channel's two electrodes to its P and N pins. Leave SRB1 open, with MISC1.SRB1 = 0.
- **Referential, using SRB1:** wire the reference electrode to SRB1 (pin 1) and leave the N pins open. Set MISC1.SRB1 = 1, which connects SRB1 to every channel's negative input inside the chip.
- **Referential, using SRB2:** to use SRB2 as a common positive reference instead, set the SRB2 bit in each CHnSET register.

## Solder jumpers (top side, all ship open)

| Jumper | Silkscreen | Effect when bridged |
|---|---|---|
| JP1 | 1 | chip select on D3 (single board, or board 1 of a stack) |
| JP5 | 2 | chip select on D7 (board 2) |
| JP4 | DRDY | DRDY to D0 (single board or board 1 only) |
| JP2 | CLK | ADS CLK pin to D1, the shared clock (both boards of a stack) |
| JP3 | EXT | CLKSEL to ground: external clock (board 2 only) |

**Single board:** bridge JP1 and JP4.

## XIAO pin use

The pin use is the same as R2.3/R2.4 and the 4-channel board, so one firmware build serves all of them.

| XIAO pin | Signal |
|---|---|
| D0 | DRDY (JP4) |
| D1 | shared ADS clock (JP2) |
| D3 | CS, board 1 (JP1) |
| D7 | CS, board 2 (JP5) |
| D8 / D9 / D10 | SCK / MISO / MOSI |
| D2, D4, D5, D6 | free; pass through the stacking headers (D4/D5 = I²C) |
| 5V / 3V3 | AVDD (USB 5 V) / DVDD |

## Firmware notes

- **ID register:** 0x3D on the ADS1299-6. The ADS1299-4 reads 0x3C and the 8-channel ADS1299 reads 0x3E, so one build can tell the boards apart.
- **Frame size:** each DRDY frame is 3 status bytes plus 6 × 3 channel bytes, 21 bytes in all.
- **Channel settings:** use CH1SET–CH6SET only.
- **Bias drive:** select the channels that feed the bias amplifier in BIAS_SENSP and BIAS_SENSN, bits 0–5. The guard filter (R3 100 kΩ from BIASOUT, C10 2.2 µF to ground) is unchanged.
- **Power:** about 33 mW for the chip, roughly 7 mA from the 5 V supply.

## Second board in a stack

- **On board 2:** leave off R2, C9 and R3, and set PD_BIAS = 0 in its CONFIG3.
- **Between the boards:** link pins 17 and 18 (BIASINV and GUARD).
- **Headers:** use long-tail stacking headers for J1/J2 on the lower board.

## Files

| File | Contents |
|---|---|
| `XIAO_ADS1299_6ch_2L_R1.kicad_pcb` / `.kicad_pro` / `.kicad_sch` | KiCad 7 board, rules and schematic |
| `gerber/` | Gerbers and drill file |
| `XIAO_ADS1299_6ch_2L_R1_BOM.csv` | Bill of materials |
| `plots/*_top_bottom.png`, `*_layers.png`, `*_schematic.pdf` | Both sides, copper by net, schematic |

Generate the JLC BOM/CPL files with the KiCad JLC plugin.
