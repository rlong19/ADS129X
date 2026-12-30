# XIAO-ADS1299-6 6-channel differential shield, 2-layer, flex input, R1.1

A 6-channel, fully differential **ADS1299-6** board for the Seeed XIAO that **stacks up to four high (24 channels)**. It comes from the [8-channel differential flex board](../xiao_ads1299_diff_flex_2L) and keeps its circuit and part values.

![top and bottom](plots/XIAO_ADS1299_6ch_diff_2L_R1.1_top_bottom.png)

- **Size:** 20.0 × 25.15 mm, 2 layers.
- **Fabrication:** 6 mil (0.1524 mm) minimum trace and spacing, 0.3 mm drill. This fits OSH Park's 2-layer services, including 2 oz / 0.8 mm. JLCPCB asks for 8 mil on 2 oz copper, so order 1 oz there.

## What changed from R1

- **Chip select for four boards:** JP6 and JP7 (bottom side) add D2 and D6 to the existing D3 and D7.
- **BIASIN brought out:** on J5 pin 1 (was GUARD) and on flex contact 2 (was GUARD). GUARD still goes through the stack on J4 pin 1.
- **BIASINV:** still only on J5 pin 2, never on the cable.
- **OSH Park rules:** input traces and guard gaps widened from 0.15 mm to at least 0.1524 mm, and copper kept at least 0.38 mm from the edge. The board is 0.1 mm longer for this.

**Don't stack it with other board types.** On R1, the 8-channel flex board, POGO18 R2 and POGO19 R1, the J5 pin 1 position is GUARD, which would tie BIASIN to guard. If you must combine them, leave that pin out.

## Connections

| Flex contact (J3) | Signal | Flex contact | Signal |
|---|---|---|---|
| 1 | BIASOUT | 10 | IN4P |
| 2 | BIASIN | 11 | IN3N |
| 3 | GUARD | 12 | IN3P |
| 4 | GUARD | 13 | IN2N |
| 5 | IN6N | 14 | IN2P |
| 6 | IN6P | 15 | IN1N |
| 7 | IN5N | 16 | IN1P |
| 8 | IN5P | 17 | SRB2 |
| 9 | IN4N | 18 | SRB1 |

| Through pins | Pin 1 | Pin 2 |
|---|---|---|
| J4 (left) | GUARD | BIASOUT |
| J5 (right) | BIASIN | BIASINV |

| XIAO pin | Use | XIAO pin | Use |
|---|---|---|---|
| D0 | DRDY (JP4) | D6 | CS, board 4 (JP7) |
| D1 | shared ADS clock (JP2) | D7 | CS, board 2 (JP5) |
| D2 | CS, board 3 (JP6) | D8 | SCK |
| D3 | CS, board 1 (JP1) | D9 | MISO |
| D4, D5 | free: I²C for sensors | D10 | MOSI |

## Stacking

All jumpers ship open. Bridge **only one** chip-select jumper per board.

| Board | Chip select | DRDY (JP4) | CLK (JP2) | EXT (JP3) | R2, C9, R3, C10 |
|---|---|---|---|---|---|
| Single board | 1 (JP1) | bridge | open | open | fit |
| Stack, board 1 | 1 (JP1) | bridge | bridge | open | fit |
| Stack, board 2 | 2 (JP5) | open | bridge | bridge | leave off |
| Stack, board 3 | 3 (JP6) | open | bridge | bridge | leave off |
| Stack, board 4 | 4 (JP7) | open | bridge | bridge | leave off |

JP6 and JP7 are on the bottom, so bridge them before stacking.

**Sensor boards (pulse ox, accelerometer) in the same stack:** I²C on D4/D5 is separate from the ADS boards and always free. Some sensor boards also use **D2** for an interrupt (PPG_INT), and D2 is the chip select for board 3:
- **One or two ADS boards:** D2 is free, so the interrupt can stay there.
- **Three boards:** disconnect the interrupt from D2 and move it to D6.
- **Four boards:** no pin is free for it. Disconnect it and poll the sensor over I²C.

**Firmware:**
- **All chip selects:** set every CS pin in the stack high before starting SPI.
- **Clock:** set CLK_EN in CONFIG1 on board 1 only. Leave D1 as an input on the XIAO.
- **Start together:** pull all CS lines low, send START, then read the boards one at a time after board 1's DRDY.
- **Bias amplifier:** on for board 1 only (PD_BIAS = 0 on the others). The other boards' BIAS_SENS channels still reach it through BIASINV.
- **SPI speed:** a four-board stack hasn't been tested. Start near 4 MHz and raise it.
- **Samples:** 21 bytes per board (3 status + 6 × 3). Four boards at 250 SPS make 21 kB/s.

**Reference:** SRB1 and SRB2 are not on the stacking pins. Join the boards' reference lines at the cable end.

## Options at the cable end

- **Right-leg drive electrode:** contact 1 (BIASOUT) through about 10 kΩ at the sensor end. There is no series resistor on this board.
- **Drive through any electrode:** also join contact 1 to contact 2 (BIASIN) through about 10 kΩ. Setting a channel's MUX bits to 110 (positive pin) or 111 (negative pin) then sends the drive out of that electrode. In a stack, one such link serves every board through J5. Take that channel out of BIAS_SENSP/N first. Don't use 111 with SRB1 on, because it would drive the reference.
- **Reference chosen in software:** join contacts 17 and 18 (SRB2 to SRB1), turn on SRB1, then set the SRB2 bit on the channel whose positive electrode is to be the reference.
- **Foil shield:** tie the cable's foil to guard at one end only.

## Notes

- **Unused chip pins:** 1–4 (channels 7–8 on the 8-channel part) are tied to GND (AVSS).
- **8-channel ADS1299IPAG:** also fits. Samples become 27 bytes; power down channels 7 and 8 (0x81), because their inputs are grounded.
- **8-channel sensor shields:** contacts 1–4 are channels 7–8 there. Don't connect one whose channel 7–8 lines are driven by active electrodes.

## Checks

- **Design rules (6 mil, 0.381 mm copper to edge):** no clearance errors, nothing unconnected. What remains is library-name notes and four silkscreen lines clipped by solder mask.
- **Ground and guard:** every filled area is joined to its net.
- **Vias:** none in a part pad.
- **Schematic:** its netlist matches the PCB net for net.
- **Not yet built or tested.**

## Files

| File | Contents |
|---|---|
| `XIAO_ADS1299_6ch_diff_2L_R1.1.kicad_pcb` / `.kicad_pro` / `.kicad_sch` | KiCad 7 board, rules and schematic |
| `gerber/` | Gerbers and drill file |
| `XIAO_ADS1299_6ch_diff_2L_R1.1_BOM.csv` | Bill of materials |
| `plots/` | Both sides, copper by net, schematic |

Generate the JLC BOM/CPL files with the KiCad JLC plugin.
