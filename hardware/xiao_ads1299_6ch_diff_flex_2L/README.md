# XIAO-ADS1299-6 6-channel differential shield, 2-layer, flex input, R1

The 6-channel version of the [8-channel differential flex board](../xiao_ads1299_diff_flex_2L), for the **ADS1299-6**. Everything not listed here is the same: size (**20.0 × 25.05 mm**, 2 layers), circuit, XIAO pin map, solder jumpers, J4/J5 pins, stacking rules and part values.

![top and bottom](plots/XIAO_ADS1299_6ch_diff_2L_R1_top_bottom.png)

## What changed from the 8-channel board

- **Chip:** U1 is the ADS1299-6PAG (6 channels, same TQFP-64 package).
- **Unused chip pins:** pins 1–4 (IN8N … IN7P) are tied to GND (AVSS), as on the [6-channel header board](../xiao_ads1299_6ch_2L). They join a ground patch under the chip, with one via to the top ground.
- **Flex connector J3:** still the 18-pin FH12-18S-0.5SH(55), so the same cables fit and channels 1–6, SRB1 and SRB2 stay on the same contacts. Of the four contacts freed by channels 7 and 8, contact 1 is now **BIASOUT** and contacts 2–4 are **GUARD**.
- **Guard:** the bottom guard now fills the space where the channel 7–8 lines ran, and three guard conductors in the cable separate BIASOUT from IN6N.
- **BIASOUT in two places:** on flex contact 1 for the cable, and still on J4 pin 2 for stacking. Guard is likewise on both the cable and J4/J5. **BIASINV** is only on J5, for joining stacked boards; keep it out of cables because it is the bias amplifier's sensitive input.

The board isn't smaller: its width is set by the XIAO pin rows and its length by the flex connector's depth.

## Flex connector J3 (18 pins, 0.5 mm, ADS side)

| Contact | Signal | Contact | Signal |
|---|---|---|---|
| 1 | BIASOUT | 10 | IN4P |
| 2 | GUARD | 11 | IN3N |
| 3 | GUARD | 12 | IN3P |
| 4 | GUARD | 13 | IN2N |
| 5 | IN6N | 14 | IN2P |
| 6 | IN6P | 15 | IN1N |
| 7 | IN5N | 16 | IN1P |
| 8 | IN5P | 17 | SRB2 |
| 9 | IN4N | 18 | SRB1 |

- **[POGO19](../pogo19_2L):** fits directly; it uses only channels 1–6 of each board.
- **8-channel sensor shields and [POGO18](../pogo18_2L):** channels 7 and 8 would land on guard and, for IN8N (contact 1), on BIASOUT. Leave those electrodes off. **Don't** connect a shield whose channel 7–8 lines are driven by active electrodes: they would drive the guard and the bias output. POGO18 doesn't use contact 1.
- **Bias electrode on the cable:** there is no resistor in the BIASOUT line on this board. Fit about 10 kΩ in series at the sensor end before it reaches skin.
- **Stacks:** BIASOUT is common to all stacked boards through J4, so wire the bias electrode from one cable only.
- **Foil shield:** tie the cable's foil to guard at one end only.

## Firmware

- The device ID register reads 6 channels, and each sample is 3 status bytes + 6 × 3 data bytes = **21 bytes** (27 on the 8-channel chip).
- **Fitting an 8-channel ADS1299IPAG instead:** it works, with 27-byte samples. Power down channels 7 and 8 (CH7SET = CH8SET = 0x81), because their inputs are grounded.

## Checks

- **Design rules:** no clearance errors and nothing unconnected. The only notes are the same library-footprint and silkscreen notes as on the 8-channel board.
- **Guard and ground:** every filled area connects to its net.
- **Vias:** `tools/check_via_in_pad.py` finds no via in any part pad.
- **Schematic:** drawn from the board; its netlist matches the PCB net for net.

## Files

| File | Contents |
|---|---|
| `XIAO_ADS1299_6ch_diff_2L_R1.kicad_pcb` / `.kicad_pro` / `.kicad_sch` | KiCad 7 board, rules and schematic |
| `gerber/` | Gerbers and drill file |
| `XIAO_ADS1299_6ch_diff_2L_R1_BOM.csv` | Bill of materials |
| `plots/` | Both sides, copper by net, schematic |

Generate the JLC BOM/CPL files with the KiCad JLC plugin.
