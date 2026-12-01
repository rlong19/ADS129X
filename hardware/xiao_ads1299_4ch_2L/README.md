# XIAO-ADS1299-4 4-channel shield, 2-layer, R1 (differential inputs)

**R1** is the [ADS1299 2-layer R2.3](../xiao_ads1299_2L) board rebuilt for the **ADS1299-4** (4 channels, same TQFP-64 package). Every channel now has its own positive and negative input on the output header. The negative inputs are no longer tied to SRB1 on the board.

Everything else is the same as R2.3:
- Placement, decoupling, power, SPI/CS/DRDY/CLK routing.
- Solder jumpers, guard and ground fill.
- The stacking scheme, and the shape and position of J3.

The CPL file is unchanged from R2.3, apart from its name.

## What changed from ADS1299 2L R2.3

- **U1:** ADS1299-4PAG (tray) or ADS1299-4PAGR (reel, LCSC **C2651574**).
- **Differential inputs:** chip pins 16 down to 9 (IN1P, IN1N … IN4P, IN4N) go to J3 pins 1–8 in the same order. Each channel takes one header column: P on the inner row, N on the outer row. The traces keep R2.3's diagonals on the bottom layer, under guard copper on both layers, with no vias.
- **Unused inputs:** pins 1–8 (IN8N … IN5P, channels 5–8 on the 8-channel part) are tied to **AVDD**, as TI's datasheet asks: *"Connect unused analog inputs directly to AVDD."* They join a short bus under the chip, which links to the AVDD trace inside the pad ring.
- **SRB1:** it still comes out on J3 pin 9, but now runs on the top layer. It leaves pin 17 through a via beside the chip, then runs 0.4 mm alongside SRB2's diagonal and drops straight into J3 pin 9. Nothing on the board connects it to the negative inputs. The top-side guard under the input header pins is still one solid pour.
- **Silkscreen:** the bottom-side header labels read `1+ 2+ 3+ 4+` above the inner row and `1- 2- 3- 4-` below the outer row. The chip label reads ADS1299-4, and the title reads XIAO-ADS1299-4 R1.
- **Bottom-side guard:** the area channels 5–8 used to occupy is now solid guard.

Checks:
- The design-rule report shows no clearance errors and nothing unconnected. Its only entries are the same 25 library-footprint notes and 4 jumper-outline silk notes as R2.3.
- `tools/check_via_in_pad.py` finds no via in any part pad.
- Every trace is straight or at 45°.
- Each of the three bottom-side guard pours connects to the guard through its own via.

## Output header J3 (2×7, 2.54 mm, right angle)

Odd pins are on the inner row, even pins on the outer row. Pin 1 is marked with a dot on the ADS side.

| Column | Inner row | Outer row |
|---|---|---|
| 1 | 1 IN1P | 2 IN1N |
| 2 | 3 IN2P | 4 IN2N |
| 3 | 5 IN3P | 6 IN3N |
| 4 | 7 IN4P | 8 IN4N |
| 5 | 9 SRB1 | 10 SRB2 |
| 6 | 11 BIASOUT | 12 GUARD |
| 7 | 13 BIASINV | 14 GUARD |

Pins 9–14 are unchanged from R2.3, so the 1×2 board-to-board link (BIASINV and GUARD on pins 13/14) works the same way.

**Wiring options:**
- **Differential (bipolar montage):** wire each channel's two electrodes to its P and N pins. Leave SRB1 unconnected, with MISC1.SRB1 = 0.
- **Referential, using SRB1:** wire the reference electrode to SRB1 (pin 9) and leave the N pins open. Set MISC1.SRB1 = 1, which connects SRB1 to every channel's negative input inside the chip.
- **Referential, using SRB2:** to use SRB2 as a common positive reference instead, set the SRB2 bit in each CHnSET register.

## Solder jumpers (top side, all ship open)

These are identical to R2.3.

| Jumper | Silkscreen | Effect when bridged |
|---|---|---|
| JP1 | 1 | chip select on D3 (single board, or board 1 of a stack) |
| JP5 | 2 | chip select on D7 (board 2) |
| JP4 | DRDY | DRDY to D0 (single board or board 1 only) |
| JP2 | CLK | ADS CLK pin to D1, the shared clock (both boards of a stack) |
| JP3 | EXT | CLKSEL to ground: external clock (board 2 only) |

**Single board:** bridge JP1 and JP4.

## XIAO pin use

The pin use is the same as R2.3, so one firmware build serves both boards.

| XIAO pin | Signal |
|---|---|
| D0 | DRDY (JP4) |
| D1 | shared ADS clock (JP2) |
| D3 | CS, board 1 (JP1) |
| D7 | CS, board 2 (JP5) |
| D8 / D9 / D10 | SCK / MISO / MOSI |
| D2, D4, D5, D6 | free; pass through the stacking headers (D4/D5 = I²C) |
| 5V / 3V3 | AVDD (4.75–5.25 V; USB or 5 V fed into the USB port) / DVDD |

This works on the XIAO nRF52840, nRF54L15 (where D8–D10 are SPIM00's high-speed pins), ESP32-S3/C3/C6 and MG24. The Adafruit QT Py ESP32-S3 fits the same footprint, but check its 5V pin with the board fitted: it should read 4.9 V or more.

## Firmware notes

- **ID register:** 0x3C on the ADS1299-4 (0x3E on the 8-channel ADS1299). Use it to detect which board is fitted.
- **Frame size:** each DRDY frame is 3 status bytes plus 4 × 3 channel bytes, 15 bytes in all (27 on the 8-channel part).
- **Channels 5–8:** the ADS1299-4 has only channels 1–4, so only CH1SET–CH4SET are used.
- **Bias drive:** select the channels that feed the bias amplifier in BIAS_SENSP and BIAS_SENSN, bits 0–3. Bias drive and the guard (R3 100 kΩ from BIASOUT, C10 2.2 µF to ground) work as on R2.3.
- **Power:** typical power is about 5 mW per channel, so roughly 20–25 mW for the chip. That is about 4–5 mA from the 5 V supply.

## Second board in a stack

This is the same as R2.3:
- Leave off R2, C9 and R3 on board 2, and set PD_BIAS = 0 in its CONFIG3.
- Link pins 13 and 14 between the boards.
- Use long-tail stacking headers for J1/J2 on the lower board.

For a shared reference in referential mode, wire both boards' SRB1 pins to the same reference electrode.
