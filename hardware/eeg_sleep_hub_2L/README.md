# EEG sleep hub R1: the AASM sleep-staging montage on one 6-channel board, 2-layer

Connects one [XIAO-ADS1299-6 board R1.1](../xiao_ads1299_6ch_diff_flex_2L) to ten shielded plug-in leads. The six channels are wired as the recommended EEG, eye and chin channels of the American Academy of Sleep Medicine (AASM) scoring manual. Not affiliated with or approved by the AASM.

![lead side and ribbon side](plots/EEG_SLEEP_HUB_R1_top_bottom.png)

- **Size:** 27.0 × 16.6 mm (0.69 sq in), 2 layers. About $3.50 for three at OSH Park's $5 per square inch.
- **Guard:** poured on both sides and stitched with vias.

## Channels

Each channel is a true pair, so nothing has to be subtracted in software.

| Channel | Positive (INxP) | Negative (INxN) | Shows |
|---|---|---|---|
| CH1 | E2 | M2 | Right eye |
| CH2 | F4 | M1 | Slow waves |
| CH3 | C4 | M1 | Sleep spindles |
| CH4 | O2 | M1 | Alpha |
| CH5 | E1 | M2 | Left eye |
| CH6 | Chin1 | ChinZ | Chin muscle tone |

**Backups:** the manual also lists F3-M2, C3-M2 and O1-M2 as backups. Six channels leave no room to record them at the same time.

**If M1 comes loose, CH2, CH3 and CH4 all fail together.** If M2 comes loose, both eye channels fail. Attach those two with the most care.

## Leads, front to back (left and right are the wearer's)

| Row | Left side | Right side |
|---|---|---|
| 1 | ChinZ | E2 |
| 2 | Chin1 | F4 |
| 3 | E1 | C4 |
| 4 | RLD (drive) | M2 |
| 5 | M1 | O2 |

**Where they go**
- **M1, M2:** the bone behind the left and right ears.
- **E1:** 1 cm out from and 1 cm below the outer corner of the left eye. **E2:** 1 cm out from and 1 cm above the outer corner of the right eye.
- **ChinZ:** midline, 1 cm above the lower edge of the jawbone. **Chin1:** 2 cm below that edge and 2 cm to the left of the midline. Swapping the two only flips the sign.
- **Chin2 (spare):** same as Chin1 but on the right. The manual places it as a backup. There is no eleventh lead position, so if Chin1 fails, plug the Chin2 lead into the Chin1 position.
- **RLD:** anywhere convenient on the forehead.

The plugs are the same as on the [lead hub](../eeg19_lead_hub_2L): signal is the male pin on the board and the **female** crimp on the lead, guard is the reverse. Read that page for pin heights and how to finish the shield. The plastic goes on the bottom, and the pin tails are soldered and trimmed on the top.

**G** is a guard pad for the silver cloth. Tie the wire down so it can't peel the pad off. **BIN (JP1)** joins BIASIN to the drive line after R1 (10 kΩ) and ships open.

**Electrodes:** gold cup or silver-silver chloride both work. Use the same metal for every electrode, including RLD. Aim for 5 kΩ or less on EEG and eye leads, 10 kΩ or less on the chin. Keep collodion away from the eyes.

## Mounting and cable

- Lead side up, ribbon side down, ribbon edge toward the front. The lettering then reads upright for someone facing the wearer.
- **Flip the ADS board over** so its ribbon connector faces **up**. The ADS connector and the hub connector must face **opposite** ways, with the hub beyond the ribbon end and no fold in the cable. If both face the same way, contact 1 meets contact 18. Don't power it like that.
- **Cable:** 18-pin, 0.5 mm, opposite-side contacts, such as Adafruit 5462 (50 mm).
- **Before the first power-up,** check with a meter that G reaches GUARD on the ADS board, and that RLD reads about 10 kΩ to BIASOUT.

## Firmware

- Set MISC1.SRB1 = **0**, so each channel uses its own negative input. This is the opposite of the 19-electrode hubs. SRB1 and SRB2 are not connected here.
- Turn on the bias amplifier, and take its sense signal from the head channels, not from the chin channel.
- Sample at 250 SPS or faster. Chin EMG needs content up to about 100 Hz.

## Safety

No electrode line except RLD has a series resistor. Use battery power whenever it is worn, and don't charge or connect USB to a mains-powered device while it is on. This is not a medical device and can't diagnose a sleep disorder.

## Checks

- **Design rules (6 mil, 0.381 mm copper to edge):** no clearance errors and nothing unconnected. The remaining notes only say this board's footprints aren't in a KiCad library.
- **Cable:** all 18 contacts compared with the ADS board R1.1 file.
- **Schematic:** its netlist matches the PCB net for net.
- **Not yet built or tested.**

## Files

`EEG_SLEEP_HUB_R1.kicad_pcb/.kicad_pro/.kicad_sch`, `gerber/`, `EEG_SLEEP_HUB_R1_BOM.csv`, `plots/`. Generate the JLC BOM/CPL files with the KiCad JLC plugin.
