# XIAO-ADS1299 8-channel differential shield, 2-layer, flex input, R1

An 8-channel **fully differential** ADS1299 shield for the XIAO. The inputs come in on an **18-pin 0.5 mm flex cable**. It is based on the 2-layer [R2.4](../xiao_ads1299_2L) board: same circuit, XIAO pin map, solder jumpers, stacking and 0603 passives. The changes are the inputs, the cable connector and the guard/bias pins.

Board size: **20.0 × 25.05 mm**, 2 layers (R2.3/R2.4: 20.0 × 25.8 mm).

![top and bottom](plots/XIAO_ADS1299_8ch_diff_2L_R1_top_bottom.png)

## What changed from the 2-layer R2.4

- **Differential inputs:**
  - Each channel's negative input (IN1N … IN8N) now has its own line. On R2.x they were all tied to SRB1.
  - All 16 inputs, SRB1 and SRB2 go to the flex connector.
- **Flex connector J3:**
  - **Part:** Hirose FH12-18S-0.5SH(55), on the ADS side.
  - **Placement:** centred on the board, directly below the chip's input pins, with the cable entering from the bottom edge.
  - **Pinout:** the same connector and pinout as the 4-layer flex boards ([FLEX18.md](../FLEX18.md)), so the same cable and sensor shield work.
- **Straight input runs:**
  - Each input runs straight down from its chip pin to its contact on the bottom layer. The bottom layer is the ADS side; the top is the XIAO side.
  - Every line has one identical 45° step of 0.5 mm, which centres the connector on the board.
  - SRB1 and SRB2 come around the chip's corner the same way as on the 4-layer boards.
  - All 18 lines are 0.15 mm wide on a 0.5 mm pitch, with no vias and no crossings, and run 2.2 mm from chip pin to contact.
- **Guard and bias pins:** two 1×2 2.54 mm headers on the board edges, beside the connector (below).
- **Guard:**
  - **Top side:** one continuous guard pour covers the whole input area, 154 mm² over the chip-to-connector run and beyond. Nothing crosses it. A separate 12 mm² guard piece at the right edge, beyond the BIASINV trace, connects through J5's guard pin.
  - **Bottom side:** guard fills around the input bus and under the connector body.
  - **Vias:** five stitching vias tie the top and bottom guard together.
- **C4 (VCAP1):** back to a single **100 µF tantalum in 1206**. It is polarised: the **+** on the silkscreen marks the VCAP1 pad, toward the board centre, where the banded end goes. Every other resistor and capacitor is 0603, as on R2.4.
- **Jumper values:** JP4 now reads "DRDY to D0" and JP2 "CLK to D1", matching the R2.3 pin map.

**Checks:**
- **Design rules:** no clearance errors and nothing unconnected. The only notes are library-footprint and silkscreen notes, as on the other 2-layer boards.
- **Vias:** `tools/check_via_in_pad.py` finds no via in any part pad.
- **Traces:** every trace is straight or at 45°.

## Flex connector J3 (18 pins, 0.5 mm, ADS side)

| Contact | Signal | Contact | Signal |
|---|---|---|---|
| 1 | IN8N | 10 | IN4P |
| 2 | IN8P | 11 | IN3N |
| 3 | IN7N | 12 | IN3P |
| 4 | IN7P | 13 | IN2N |
| 5 | IN6N | 14 | IN2P |
| 6 | IN6P | 15 | IN1N |
| 7 | IN5N | 16 | IN1P |
| 8 | IN5P | 17 | SRB2 |
| 9 | IN4N | 18 | SRB1 |

- **Silkscreen:** contacts 1 and 18 are marked on the ADS side.
- **Mounting tabs:** they are tied to guard.
- **Shielding:** there are no guard conductors in the cable. Shield the cable with copper foil soldered to guard at the sensor end, as described in FLEX18.md.

## Guard and bias pins J4, J5 (1×2, 2.54 mm, board edges)

| Header | Pin | Position | Top silkscreen | Signal |
|---|---|---|---|---|
| J4 | 1 | left edge, upper | GRD | guard |
| J4 | 2 | left edge, lower | BOUT | BIASOUT, the bias drive output (chip pin 63) |
| J5 | 1 | right edge, upper | GRD | guard |
| J5 | 2 | right edge, lower | BINV | BIASINV, the bias amplifier's inverting input (chip pin 61) |

- **Position:** the headers sit right beside the flex connector, on the XIAO pins' 2.54 mm grid, one pitch below D6/D7.
- **Mounting:** fit them from the ADS side, like J3, and trim the short tails on the XIAO side. The XIAO's body overhangs the upper pins.
- **Bottom silkscreen:** BOUT and BINV are also marked along the bottom edge.

**Routing:**
- **BIASOUT** is low-impedance. It runs on the bottom layer down the right side of the connector, then underneath the connector body, below the contact row and well clear of the inputs, to J4.
- **BIASINV** stays on the right, on the top layer, from the bias parts (R2, C9) to J5. It never crosses the input area.

## Wiring options

- **Differential (bipolar montage):** wire each channel's electrodes to its P and N contacts. Leave SRB1 open and set MISC1.SRB1 = 0.
- **Referential, using SRB1:** wire the reference to SRB1 (contact 18) and leave the N contacts open. Set MISC1.SRB1 = 1, which connects SRB1 to every negative input inside the chip.
- **Referential, using SRB2:** to use SRB2 as a common positive reference instead, set the SRB2 bit in each CHnSET register.

## Everything else

Everything else is as on the 2-layer R2.3/R2.4: the [XIAO pin map](../xiao_ads1299_2L/README.md) (SPI on D8–D10, DRDY on D0, shared clock on D1, CS on D3 or D7), the solder jumpers JP1–JP5 (all ship open), the LED on GPIO4 (active-low), the guard filter (R3 100 kΩ from BIASOUT, C10 2.2 µF), and the stacking rules for a second board.

**Stacking:**
- **Board 2:** leave off R2, C9 and R3, and set PD_BIAS = 0.
- **Links between the two boards:** join BIASINV pin to BIASINV pin (J5 pin 2) and GUARD to GUARD (pin 1 on J4 or J5).

## Files

| File | Contents |
|---|---|
| `XIAO_ADS1299_8ch_diff_2L_R1.kicad_pcb` / `.kicad_pro` / `.kicad_sch` | KiCad 7 board, rules and schematic |
| `gerber/` | Gerbers and drill file |
| `XIAO_ADS1299_8ch_diff_2L_R1_BOM.csv` | Bill of materials |
| `plots/*_top_bottom.png`, `*_layers.png`, `*_schematic.pdf` | Both sides, copper by net, schematic |

Generate the JLC BOM/CPL files with the KiCad JLC plugin.
