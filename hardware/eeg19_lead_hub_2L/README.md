# EEG19 lead hub R1: three flex cables to 20 shielded plug-in leads, 2-layer

Joins three [XIAO-ADS1299-6 boards R1.1](../xiao_ads1299_6ch_diff_flex_2L) into one 19-electrode EEG, like the [head hub](../eeg19_head_hub_2L), but each electrode lead is shielded and unplugs on its own. The head drawing (seen from above, nose toward the cables) is a guide. The leads plug in along both sides.

![top and bottom](plots/EEG19_LEAD_HUB_R1_top_bottom.png)

- **Size:** 27.9 × 42.7 mm (1.85 sq in), 2 layers. About $9.25 for three at OSH Park's $5 per square inch.
- **Channels:** 18, each measured against Cz.
- **Guard:** poured on both sides and stitched with vias. All 18 channel traces stay on the top layer over an almost solid guard.

## The leads

| | Signal | Guard |
|---|---|---|
| **Board** | Male pin (inner row, SIG) | Female socket (outer row, GRD) |
| **Lead** | Female crimp | Male crimp |

Both crimps go in one 2-position, 2.54 mm housing. One male and one female means a lead can't go in backwards.

- **Keep it this way around.** The signal wire reaches the skin, so its contact on the lead must be the recessed female one. The only bare pin on an unplugged lead is the shield.
- Connect the shield at the board end only. At the electrode end, trim it back and cover it so it can't touch skin or the electrode.
- Keep the unshielded part at the plug under about 10 mm.

**Heights:** the guard socket is 8.5 mm tall, so an ordinary header pin would barely reach the plug. Solder the **short** side of PEC10SAEN into the board. Its tips then stand 15.7 mm above the board and go about 7.2 mm into the plug. Check that depth with your crimps before you build all the leads.

## Lead positions, front to back

| Row | Left side | Right side |
|---|---|---|
| 1 | Fp1 | Fp2 |
| 2 | F7 | F8 |
| 3 | F3 | F4 |
| 4 | Fz | RLD (drive) |
| 5 | T3 | T4 |
| 6 | C3 | C4 |
| 7 | Cz (reference) | Pz |
| 8 | T5 | T6 |
| 9 | P3 | P4 |
| 10 | O1 | O2 |

## Channel map (different from the head hub)

| Channel | Board 1 (J1) | Board 2 (J2) | Board 3 (J3) |
|---|---|---|---|
| CH1 (IN1P) | F7 | Fz | T5 |
| CH2 (IN2P) | Fp1 | T3 | P3 |
| CH3 (IN3P) | F3 | C3 | O1 |
| CH4 (IN4P) | F4 | Pz | O2 |
| CH5 (IN5P) | Fp2 | C4 | P4 |
| CH6 (IN6P) | F8 | T4 | T6 |

T3, T4, T5 and T6 are the older names for T7, T8, P7 and P8. Cz is SRB1 of all three boards. The negative inputs (INxN) are not connected.

**Other holes and jumpers**
- **G:** guard, for the silver cloth. **SR2:** SRB2 of all three boards. The two large holes fit M2 screws, or a zip tie to hold the cables.
- **SRB (JP1)** joins SRB2 to SRB1. **BIN (JP2)** joins BIASIN to the drive line after R1 (10 kΩ). Both ship open.

## Cables

- **Type:** 18-pin, 0.5 mm, **opposite-side contacts**, such as Adafruit 5462 (50 mm).
- **Position:** lay this board **beyond the ribbon end of the stack**, connectors up and cable entries facing the stack. Don't fold it underneath.
- **Order:** lowest ADS board to BOARD 1, next to BOARD 2, highest to BOARD 3. BOARD 3 is 18 mm farther away than BOARD 1, so measure before relying on 50 mm there.
- Plug in and latch the ribbons before the leads, while there is room for your fingers.

## Firmware

- Set MISC1.SRB1 = 1 on **all three** boards.
- Turn on the bias amplifier on **stack board 1 only** (PD_BIAS = 0 on the others). The three BIASOUT lines are joined here.
- Set the chip-select and clock jumpers as in the [ADS board's stacking table](../xiao_ads1299_6ch_diff_flex_2L#stacking).

## Safety

No channel or reference line has a series resistor. Use battery power whenever it is worn, and don't charge or connect USB to a mains-powered device while it is on. The leads are not touch-proof to a medical standard. This is not a medical device.

## Checks

- **Design rules (6 mil, 0.381 mm copper to edge):** no clearance errors and nothing unconnected. The remaining notes only say this board's footprints aren't in a KiCad library.
- **Cables:** all 18 contacts on each connector compared with the ADS board R1.1 file.
- **Schematic:** its netlist matches the PCB net for net.
- **Not yet built or tested.**

## Files

`EEG19_LEAD_HUB_R1.kicad_pcb/.kicad_pro/.kicad_sch`, `gerber/`, `EEG19_LEAD_HUB_R1_BOM.csv`, `plots/`. Generate the JLC BOM/CPL files with the KiCad JLC plugin.
