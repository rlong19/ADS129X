# Hardware index

Each folder holds one board line at its latest revision. Earlier revisions are in the Git history: `git log -- hardware/<folder>` lists them, and each commit message says what changed.

| Folder | Board | Chip | Layers | Latest | Inputs | Status |
|---|---|---|---|---|---|---|
| [`esp32_devkitc`](esp32_devkitc) | ESP32-DevKitC carrier | ADS1299 | 2 | (see its README) | electrode/5 V column | Not ready to fabricate |
| [`xiao_ads1299_main`](xiao_ads1299_main) | XIAO main board, 8 ch | ADS1299 | 4 | R5.2 (history: R5) | 18-pin 0.5 mm flex + 2×3 aux | Current |
| [`xiao_ads1299_addon`](xiao_ads1299_addon) | XIAO add-on, ch 9–16 | ADS1299 | 4 | R6.2 (history: R6) | 18-pin flex + 2×3 aux | Current |
| [`xiao_ads1298_main`](xiao_ads1298_main) | XIAO main board, 8 ch | ADS1298 | 4 | R5.2 (history: R5) | 18-pin flex, WCT on pin 17 | Current |
| [`xiao_ads1298_addon`](xiao_ads1298_addon) | XIAO add-on | ADS1298 | 4 | R6.2 (history: R6) | 18-pin flex | Current |
| [`lolin_ads1299`](lolin_ads1299) | LOLIN board, 8 ch | ADS1299 | 4 | R7.1 (history: R7) | 18-pin flex + 2×3 aux | Current |
| [`lolin_ads1298`](lolin_ads1298) | LOLIN board, 8 ch | ADS1298 | 4 | R7.1 (history: R7) | 18-pin flex + 2×3 aux | Current |
| [`xiao_ads1299_2L`](xiao_ads1299_2L) | XIAO shield, 8 ch, stackable | ADS1299 | 2 | R2.4, 0603 passives + VCAP1 tantalum (history: R1, R2, R2.1, R2.2, R2.3) | 2×7 right-angle 2.54 mm | Current |
| [`xiao_ads1299_4ch_2L`](xiao_ads1299_4ch_2L) | XIAO shield, 4 ch differential, stackable | ADS1299-4 | 2 | R1.1 (from 2L R2.3; 0603 passives + VCAP1 tantalum) | 2×7 RA: IN1–IN4 P/N pairs | Current |
| [`xiao_ads1299_6ch_2L`](xiao_ads1299_6ch_2L) | XIAO shield, 6 ch differential, stackable, 22.3 × 25.7 mm | ADS1299-6 | 2 | R1 (from 4ch 2L R1.1) | 2×9 RA: SRB1/SRB2, IN1–IN6 P/N, BIASOUT/GRD, BIASINV/GRD | New |
| [`xiao_ads1299_diff_flex_2L`](xiao_ads1299_diff_flex_2L) | XIAO shield, 8 ch differential, 18-pin flex input | ADS1299 | 2 | R1 (from 2L R2.4) | 18-pin 0.5 mm FPC (FLEX18 pinout) + 1×2 edge pins: GUARD/BIASOUT, GUARD/BIASINV | New |
| [`xiao_ads1299_6ch_diff_flex_2L`](xiao_ads1299_6ch_diff_flex_2L) | XIAO shield, 6 ch differential, 18-pin flex input, stacks to 4 boards (24 ch), 20.0 × 25.15 mm | ADS1299-6 | 2 | R1.1 (from 8ch diff flex R1) | 18-pin 0.5 mm FPC (FLEX18 pinout, contact 1 = BIASOUT, 2 = BIASIN, 3–4 = GUARD) + 1×2 edge pins: GUARD/BIASOUT, BIASIN/BIASINV | New |

| [`dream_electrode_2L`](dream_electrode_2L) | Dreamcatcher electrode board: 18-pin flex to six electrodes, reference, drive and guard, 17.8 × 14.6 mm; for a XIAO Sense | (none) | 2 | R1 | 18-pin 0.5 mm FPC (opposite-side cable), 10-pin JST SH or wire holes to the headband | New |
| [`dream_sensor_2L`](dream_sensor_2L) | Dreamcatcher sensor board: headband electrode plug, pulse ox connector and accelerometer, 17.8 × 32.7 mm; the 6 ch flex board R1.1 plugs onto it | (none) | 2 | R1.1 | 18-pin 0.5 mm FPC (opposite-side cable), 10-pin JST SH or wire holes to the headband, 4-pin Qwiic for the pulse ox | New |
| [`eeg19_head_hub_2L`](eeg19_head_hub_2L) | 19-electrode EEG hub: three flex cables from three 6 ch flex boards R1.1 to pins on a 10-20 head map, Cz reference, 20.0 × 45.5 mm | (none) | 2 | R1 | 3 × 18-pin 0.5 mm FPC (opposite-side cable), wire holes for electrodes | New |
| [`eeg19_lead_hub_2L`](eeg19_lead_hub_2L) | 19-electrode EEG hub for shielded leads: three flex cables from three 6 ch flex boards R1.1 on top to 20 two-pin plugs underneath (signal pin, guard socket), Cz reference, 27.0 × 27.7 mm | (none) | 2 | R1.1 | 3 × 18-pin 0.5 mm FPC (opposite-side cable), 20 × 2-pin 2.54 mm leads | New |
| [`eeg_sleep_hub_2L`](eeg_sleep_hub_2L) | Sleep-staging hub for one 6 ch flex board R1.1: AASM montage (F4-M1, C4-M1, O2-M1, E1-M2, E2-M2, chin) as true pairs, ten shielded two-pin leads, 27.0 × 16.6 mm | (none) | 2 | R1 | 18-pin 0.5 mm FPC (opposite-side cable), 10 × 2-pin 2.54 mm leads | New |

| [`pogo18_2L`](pogo18_2L) | 16-channel pogo-pin electrode board (FreeEEG16-alpha2 pin layout); R2 adds stack headers on a 26 × 29.4 mm outline | (none) | 2 | R2 | 18 SMD pogo pins; 2 × FH12-18 flex to two stacked diff flex boards; 8 header pins carry the stack, guard and RLD; R1 (26 mm round) kept | New |
| [`pogo19_2L`](pogo19_2L) | 12-channel pogo-pin electrode board: REF centre, 6-pin RLD ring, 12 outer channels, 26 × 29.4 mm with stack headers | (none) | 2 | R1 | 19 SMD pogo pins; 2 × FH12-18 flex to two stacked diff flex boards with ADS1299-6; REF/RLD jumpers or external wires | New |
| [`xiao_ads1298_2L`](xiao_ads1298_2L) | XIAO shield, 8 ch differential, stackable | ADS1298 | 2 | R1 (from 2L R2.3) | 2×8 RA: IN1–IN8 P/N; 1×2 RLD−/GRD + 1×2 WCT/RLD; JP6 guard source | Current |
| [`active_electrode_AE388`](active_electrode_AE388) | AE376: 12 mm active EEG electrode preamp (gain 6 default), snap on the bottom | OPA376 | 2 | R1 | 4 wire pads: G / 5V / OUT / VM; gain 6 (default), unity or gain 10 | New |
| [`active_electrode_AE376_10mm`](active_electrode_AE376_10mm) | AE376: 10 mm active EEG electrode preamp (gain 6 default), female snap socket on the bottom for standard disposable electrodes | OPA376 | 2 | R1 | 4 wire pads: M / OUT / 5V / G; gain 6 (default), unity or gain 10 | New |
| [`xiao_ad7771_4L`](xiao_ad7771_4L) | XIAO shield, 8 ch | AD7771 | 4 | A2 (history: A1) | 2×7 (R2 pinout) | Current |
| [`xiao_ad7771_2L`](xiao_ad7771_2L) | XIAO board, 8 ch | AD7771 | 2 | A1.2 (history: A1, A1.1) | 2×7 (R2 pinout) | Weak guard; rework only if needed |

The 18-pin flex, aux-header and guard design shared by the main, add-on and LOLIN boards is described in [`FLEX18.md`](FLEX18.md).

Every folder has the KiCad board (`.kicad_pcb`, `.kicad_pro`), its schematic (`.kicad_sch`), its README, the BOM (and JLC BOM/CPL where made), `gerber/` and `plots/`.

## Schematics

Each board's schematic has the same name as its project, so KiCad opens it with the board. A PDF of it is in `plots/<board>_schematic.pdf`.

- **How they were made:** drawn from each board's netlist. Every connection was checked against the PCB: the schematic's netlist matches the board's, net for net.
- **Layout:** each chip pin has its parts wired straight to it, such as decoupling and reference caps, pull-ups, jumpers, filters and the bias network. Connector pins join the chip by net label. Supply decoupling and a few stand-alone parts have their own small blocks.
- **Symbols:** they are built into each file, so no extra libraries are needed. Footprint names, values and fields (LCSC, JLCPCB Rotation Offset) match the PCB.
- **Linking to the board:** in **Tools → Update PCB from Schematic**, tick **Re-link footprints to schematic symbols based on their reference designators** the first time.

**Not yet in this repository:** main board R1–R4 and add-on R5 of the 4-layer line, the touch-proof jack board (paused; must carry the input protection resistors), and any board still only on your drive. Add them with one commit per revision, oldest first.

## XIAO pin maps

| XIAO | nRF54L15 | ADS1299/1298 main R5.2 | Add-on R6.2 | ADS1299 2L R2.3 | AD7771 A1/A2-4L | AD7771 2L A1 |
|---|---|---|---|---|---|---|
| D0 | P1.04 | DRDY | — | DRDY (JP4) | MISO | MOSI |
| D1 | P1.05 | CLK pass-through | CLK pass-through | shared ADS clock (JP2) | MOSI | CS1 |
| D2 | P1.06 | PPG_INT | — | free | SCK | SCK |
| D3 | P1.07 | CS | — | CS1 (JP1) | CS1 | CS2 |
| D4 | P1.10 | SDA | — | free (I²C) | CS2 | MISO |
| D5 | P1.11 | SCL | — | free (I²C) | free | free |
| D6 | P2.08 | free | — | free | free | free |
| D7 | P2.07 | free | CS2 | CS2 (JP5) | free | MCLK |
| D8 | P2.01 | SCK | SCK | SCK | RESET | RESET |
| D9 | P2.04 | MISO | MISO | MISO | DRDY (JP2) | free |
| D10 | P2.02 | MOSI | MOSI | MOSI | MCLK | DRDY |

- **Main R5.2 / add-on R6.2:** standard XIAO SPI on D8–D10, so they work on the XIAO ESP32-S3, nRF52840 and nRF54L15. On the nRF54L15 these are SPIM00's fixed high-speed pins (P2.01/P2.04/P2.02), which ESP32 boards can map anywhere but the nRF54L15 can't. DRDY is on P1, which supports interrupts. The ADS clock passes between boards on D1 (P1.05), which has no default peripheral, so D6/D7 stay free for the XIAO UART. With an add-on fitted, D7 is CS2, so disable `uart21` then.
- **2-layer ADS1299-4 R1.1, ADS1299-6 R1, ADS1299 R2.4 and the differential flex R1:** identical to 2L R2.3.
- **2-layer R2.3:** same pin map as main R5.2 / add-on R6.2: SPI on D8–D10 (SPIM00 on the nRF54L15), DRDY D0, clock D1, CS D3/D7. R2–R2.2 used D0/D2/D9 for SPI, which splits across nRF54L15 ports.
- **AD7771 4-layer:** on Nordic XIAOs, fit Y1, bridge JP3 and leave D10 as an input. The 8 MHz MCLK pin is on an nRF52840 low-frequency-only pin.
- **ESP32-C3:** D0, D8 and D9 are boot-strapping pins.

nRF54L15 pin names are from [Seeed's XIAO nRF54L15 wiki](https://wiki.seeedstudio.com/xiao_nrf54l15_sense_getting_started/). The AD7771 2L A1 map was reconstructed from notes; check it against its README.

## Shared output header on the 2×7 boards

R2–R2.3 and all AD7771 boards: pins 1–8 IN1–IN8, 9 SRB, 10 NC, 11 BIASOUT, 12 GUARD, 13 BIASINV, 14 GUARD. It carries no power or I2C; the sensor board takes those from the XIAO stack headers.

ADS1299-4 2L R1: pins 1–8 are IN1P, IN1N, IN2P, IN2N, IN3P, IN3N, IN4P, IN4N (P on the inner row, N on the outer row of each column); pins 9–14 are SRB1, SRB2, BIASOUT, GUARD, BIASINV, GUARD as on R2.3.

ADS1299-6 2L R1 (2×9): pins 1/2 SRB1/SRB2, 3–14 IN1P/IN1N … IN6P/IN6N, 15/16 BIASOUT/GUARD, 17/18 BIASINV/GUARD. The SRB pins move to the first column, so it is not pin-compatible with the 2×7 boards.

8-channel differential flex R1: inputs on the 18-pin FLEX18 connector; GUARD/BIASOUT and GUARD/BIASINV on 1×2 edge headers.

## Firmware channel remaps

| Board | `IN[]` |
|---|---|
| AD7771 A2-4L | `[1, 0, 2, 3, 7, 6, 5, 4]` |
| AD7771 A1-4L | `[1, 0, 3, 2, 7, 6, 5, 4]` |
| AD7771 2L A1 | `[2, 3, 0, 1, 4, 5, 6, 7]` |

## Checking for vias on pads

`tools/check_via_in_pad.py <board.kicad_pcb>` lists every via whose drill or ring touches a component pad, classed as exposed pad (expected), mounting tab, or part pad. Run it before ordering. KiCad's own design-rule check does not flag a via on a pad of the same net.

## Open items

- [ ] Check R2's SPI pins on the nRF54L15 with a Devicetree overlay, or revise R2 to use D8–D10.
- [ ] Measure the XIAO nRF54L15 stack's idle current when powered through USB (its SAMD11 programming chip stays on).
- [ ] Check AVDD at the ADS1299 under load when the 5 V comes from the boost converter (needs 4.75–5.25 V), and look for switching spurs.
- [ ] Consider the R2.1 guard filter (100 k + 2.2 µF) on the main R5.2 guard source (R7, currently 4.7 k with no filter capacitor).
- [ ] Resume the touch-proof jack board, with the input protection resistors on it.
- [ ] Add the missing revisions listed above from your drive.
