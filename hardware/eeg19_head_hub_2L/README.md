# EEG19 head hub R1: three flex cables to a 19-electrode head map, 2-layer

Joins three [XIAO-ADS1299-6 boards R1.1](../xiao_ads1299_6ch_diff_flex_2L) into one 19-electrode EEG. Each 18-pin flex cable plugs in at the top, and the electrode pins sit on a drawing of the head (seen from above, nose toward the cables) at their 10-20 positions.

![top and bottom](plots/EEG19_HEAD_HUB_R1_top_bottom.png)

- **Size:** 20.0 × 45.5 mm (1.41 sq in), 2 layers, rounded corners. About $7 for three at OSH Park's $5 per square inch.
- **Channels:** 18, each measured against Cz.
- **Guard:** poured on both sides around every trace and stitched with vias across the whole board. The smallest vias are 0.508 mm with a 0.254 mm hole, OSH Park's 2-layer minimum.
- **Pins:** 1.07 mm holes for Mill-Max 0552 sockets (DigiKey ED90095-ND), wires, or single 0.64 mm square pins. The pins follow the head, not a 2.54 mm grid, so header strips don't fit.
- **Sockets (optional):** solder one into each hole, then plug in 0.38 to 0.51 mm round pins or solid 24 to 26 AWG wire. Stranded wire needs a pin on its end, and 0.64 mm square jumper pins are too big. The sockets are not touch-proof.

## Channel map

| Channel | Board 1 (J1) | Board 2 (J2) | Board 3 (J3) |
|---|---|---|---|
| CH1 (IN1P) | T3 | C3 | F3 |
| CH2 (IN2P) | F7 | P3 | Fp1 |
| CH3 (IN3P) | T5 | O1 | Fz |
| CH4 (IN4P) | T6 | O2 | Pz |
| CH5 (IN5P) | F8 | P4 | Fp2 |
| CH6 (IN6P) | T4 | C4 | F4 |

T3, T4, T5 and T6 are the older names for T7, T8, P7 and P8.

| Other pins | Signal |
|---|---|
| Cz | Reference: SRB1 of all three boards |
| RLD | Right-leg drive, through R1 (10 kΩ) |
| G (two) | GUARD, for cable shields or silver cloth |
| SR2 | SRB2 of all three boards |

**Jumpers (ship open):**
- **SRB (JP1)** joins SRB2 to SRB1, so firmware can use another electrode as the reference.
- **BIN (JP2)** joins BIASIN to the drive line after R1, so firmware can send the drive out of any channel electrode.

The negative inputs (INxN) are not connected. SRB1 supplies them inside the chip.

## Montages

Record everything against Cz, then subtract in software. Any montage of these 19 electrodes can be calculated later: for example, Fp1−F7 is (Fp1−Cz) − (F7−Cz). For Fz−Cz, use the Fz channel as it is. For Cz−Pz, flip the sign of the Pz channel.

If Cz has poor contact, every channel is affected, so check it first.

## Cables

- **Type:** 18-pin, 0.5 mm, **opposite-side contacts**, such as Adafruit 5462 (50 mm). Contact *n* joins contact *n*.
- **Position:** lay this board **beyond the ribbon end of the stack**, connectors up and cable entries facing the stack. Folding it back under the stack reverses the contacts.
- **Order:** plug the lowest ADS board into BOARD 1, the next into BOARD 2 and the highest into BOARD 3.
- **Length:** the BOARD 3 connector is 18 mm farther away than BOARD 1, and its cable also climbs the stack. Measure before relying on 50 mm there; a longer cable is safer.

## Firmware

- Set MISC1.SRB1 = 1 on **all three** boards.
- Turn on the bias amplifier on **stack board 1 only** (PD_BIAS = 0 on the others). The three BIASOUT lines are joined here.
- Set the chip-select and clock jumpers as in the [ADS board's stacking table](../xiao_ads1299_6ch_diff_flex_2L#stacking).

## Safety

No channel or reference line has a series resistor. Use battery power whenever it is worn, and don't charge or connect USB to a mains-powered device while it is on. This is not a medical device.

## Checks

- **Design rules (6 mil, 0.381 mm copper to edge):** no clearance errors and nothing unconnected. The remaining notes only say this board's footprints aren't in a KiCad library.
- **Cables:** all 18 contacts on each connector compared with the ADS board R1.1 file.
- **Schematic:** its netlist matches the PCB net for net.
- **Not yet built or tested.**

## Files

`EEG19_HEAD_HUB_R1.kicad_pcb/.kicad_pro/.kicad_sch`, `gerber/`, `EEG19_HEAD_HUB_R1_BOM.csv`, `plots/`. Generate the JLC BOM/CPL files with the KiCad JLC plugin.
