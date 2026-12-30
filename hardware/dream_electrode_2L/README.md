# Dream electrode board R1: flex cable to headband electrodes, 2-layer

The small board inside the Dreamcatcher headband. It takes the 18-pin flex cable from the [XIAO-ADS1299-6 board R1.1](../xiao_ads1299_6ch_diff_flex_2L) and breaks it out to the six electrodes, reference, right-leg drive and guard.

![top and bottom](plots/DREAM_ELECTRODE_R1_top_bottom.png)

- **Size:** 17.8 × 14.6 mm (0.40 sq in), 2 layers, rounded corners. About $2 for three at OSH Park's $5 per square inch.
- **Use it with a XIAO "Sense"**, which already has a motion sensor and microphone. For a XIAO without them, the [Dream sensor board](../dream_sensor_2L) adds an accelerometer and a pulse ox connector, and plugs under the stack.

## How it goes together

```
Module, outside the silver cloth:   XIAO Sense + ADS board (flex connector faces the head) + battery
                                    held by magnets through the cloth
Silver cloth (guard)                slit for the flex cable and four pulse ox wires
Inside:                             this board, flex connector facing up, plus the pulse ox
```

- **Cable:** opposite-side contacts, such as Adafruit 5462 (50 mm). Contact *n* joins contact *n*.
- **Position:** lay this board **beyond the ribbon end of the ADS board**, with its flex connector up and its cable entry facing the module. Folding the cable back so this board sits underneath the module, still facing up, reverses the contacts and doesn't work with this cable.
- **Module magnets:** put them in the module's case and the headband, not on either board, away from the flex cable and electrode wires.
- **Pulse ox:** wire it straight to the stack pins 3V3, GND, D4 (SDA) and D5 (SCL). It does not touch this board.

## Connections (J4 plug and J6 wire holes, same order)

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

Set MISC1.SRB1 = 1. The INxN contacts are not connected.

**Jumpers (ship open):** JP1 (SRB) joins SRB2 to SRB1, so firmware can use any positive electrode as the reference. JP2 (BIN) joins BIASIN to the drive line after R1, so firmware can send the drive out of any channel electrode.

## Safety

No channel or reference line has a series resistor. Use battery power whenever it is worn, and don't charge or connect USB to a mains-powered device while it is on.

## Checks

- **Design rules (6 mil, 0.381 mm copper to edge):** no clearance errors and nothing unconnected. The remaining notes only say this board's footprints aren't in a KiCad library.
- **Cable:** all 18 contacts compared with the ADS board R1.1 file.
- **Schematic:** its netlist matches the PCB net for net.
- **Not yet built or tested.**

## Files

`DREAM_ELECTRODE_R1.kicad_pcb/.kicad_pro/.kicad_sch`, `gerber/`, `DREAM_ELECTRODE_R1_BOM.csv`, `plots/`. Generate the JLC BOM/CPL files with the KiCad JLC plugin.
