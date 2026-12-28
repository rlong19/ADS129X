# Dream sensor board R1.1: electrodes, pulse ox and accelerometer, 2-layer

Sits at the bottom of the stack in the Dreamcatcher headband. The [XIAO-ADS1299-6 flex board R1.1](../xiao_ads1299_6ch_diff_flex_2L) plugs onto it, and a straight 18-pin flex cable joins the two. It connects the six electrodes, reference, right-leg drive and guard to the headband, and carries an I²C pulse ox connector and an accelerometer.

![top and bottom](plots/DREAM_SENSOR_R1.1_top_bottom.png)

- **Size:** 17.8 × 32.7 mm (0.90 sq in), 2 layers, about $4.51 for three at OSH Park's $5 per square inch.
- **Board thickness:** order the standard **1.6 mm**, so it doesn't flex.
- **Two halves:** I²C and ground at the pulse ox end; guard copper on both sides at the electrode end.

## How it goes together

```
XIAO                      antenna end clear of the silver cloth
ADS1299-6 board(s)        chip and flex connector face down
Dream sensor board        flex connector faces up
Headband                  J4 and J5 plugs face down into it
```

- **Cable type:** opposite-side contacts. The ADS board's connector faces down and this one faces up, so contact *n* joins contact *n* with no flip or fold needed for orientation. Adafruit's 50 mm EYESPI cable (5462) is this type.
- **Cable slack:** the two cable entries are only about 1.4 mm apart when the board is stacked, so most of a 50 mm cable is spare. Fold it in a flat Z over the connector end, without sharp creases. The 30 mm Molex 0151660184 is the same type and leaves about 20 mm less.
- **Order:** cable into this board, then into the ADS board, then press the stack onto J1/J2.
- **Leave off the ADS board's J4 and J5 pins** on the board that faces this one. They would land on this board's edge and guard holes. Guard, BIASOUT and BIASIN come over the cable instead.

## Connections

**J4, headband plug** (JST SH, 10 pins, marked on the bottom)

| Pin | Mark | Signal | Dreamcatcher electrode |
|---|---|---|---|
| 1 | D | Right-leg drive, through R1 (10 kΩ) | Forehead |
| 2 | G | GUARD | Shield |
| 3 | 6 | CH6 (IN6P) | Left collarbone, ECG |
| 4 | 5 | CH5 (IN5P) | Occipital |
| 5 | 4 | CH4 (IN4P) | Ear canal |
| 6 | 3 | CH3 (IN3P) | Cz or FCz |
| 7 | 2 | CH2 (IN2P) | Right forehead |
| 8 | 1 | CH1 (IN1P) | Left forehead |
| 9 | G | GUARD | Shield |
| 10 | R | Reference (SRB1) | Forehead or ear clip |

**J6, wire holes:** ten plated holes (1.5 mm pitch, 0.7 mm drill) with the same signals in the same order as J4, marked on both sides. Use either one:
- **JST cable** in J4, or
- **wires soldered in J6,** for example 32 AWG silicone, or short wires to a magnetic pogo connector.

Feed wires in from the bottom, solder on the bottom, and trim them flush on top, because the ADS board's flex connector sits just above. Anchor the wires so they can't flex at the joint.

**J5, pulse ox** (Qwiic / STEMMA QT order): 1 GND, 2 3.3 V, 3 SDA, 4 SCL. A MAX30102 is at address 0x57.

**Stack pins used:** GND, 3V3, D4 (SDA), D5 (SCL), and D2 through JP3. The other pins are mechanical only.

**H1, H2:** GUARD holes for the silver cloth. Tie the cloth at one of them only.

**Changed from R1:** J6 added; JP1, JP2 and the H1/H2 guard holes moved. Same size, plugs and pin order.

## Jumpers (all ship open)

| Jumper | Mark | Bridge it to |
|---|---|---|
| JP1 | SRB | Join SRB2 to SRB1, so firmware can use any positive electrode as the reference |
| JP2 | BIN | Join BIASIN to the drive line after R1, so firmware can send the drive out of any channel electrode |
| JP3 | INT | Join the accelerometer interrupt (INT1) to D2. Leave open with three or more ADS boards, where D2 is a chip select |

## Firmware

- **Reference:** set MISC1.SRB1 = 1. All six electrodes are on the positive inputs; the INxN contacts are not connected.
- **Accelerometer:** LIS2DW12 at I²C address **0x19**. CS and SA0 are tied to 3.3 V. INT1 is a push-pull output, so set D2 as an input.

## Safety

No channel or reference line has a series resistor. Use battery power whenever it is worn, and don't charge or connect USB to a mains-powered device while it is on.

## Checks

- **Design rules (6 mil, 0.381 mm copper to edge):** no clearance errors and nothing unconnected. The remaining notes only say this board's footprints aren't in a KiCad library.
- **Mating:** all 14 stack holes and all 18 cable contacts were compared with the ADS board R1.1 file and line up.
- **Schematic:** its netlist matches the PCB net for net.
- **Check before ordering:** the JST SH and LIS2DW12 footprints were drawn for this board, not taken from a library. The JST pads follow the dimensions on JST's drawing. The LIS2DW12 pads assume a standard 2 × 2 mm, 0.5 mm pitch LGA-12 and still need comparing with ST's land pattern.
- **Not yet built or tested.**

## Files

`DREAM_SENSOR_R1.1.kicad_pcb/.kicad_pro/.kicad_sch`, `gerber/`, `DREAM_SENSOR_R1.1_BOM.csv`, `plots/`. Generate the JLC BOM/CPL files with the KiCad JLC plugin.
