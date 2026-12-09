# XIAO-ADS1299-4 4-channel shield, 2-layer, R1.1 (differential inputs)

## R1.1: every resistor and capacitor is 0603, except the VCAP1 tantalum

R1.1 changes only the passives, for hand assembly. Every resistor, capacitor and the LED is now 0603, so one tweezer technique and one pad size cover nearly the whole board. The one exception is C4 on VCAP1, which stays a 100 µF tantalum in 1206.

| Part | R1 | R1.1 | Why |
|---|---|---|---|
| C1 (AVDD bulk) | 10 µF 0805 | **22 µF 10 V X5R 0603** | 0603 X5R loses about half its capacitance at 5 V, so 22 µF keeps about what the 0805 10 µF gave |
| C3 (VREFP) | 10 µF 0805 | **22 µF 10 V X5R 0603** | The datasheet asks for at least 10 µF; 22 µF keeps about 10 µF at the 4.5 V reference |
| C4 (VCAP1) | 100 µF 1206 | **100 µF tantalum 1206, unchanged** | The datasheet asks for 100 µF, which does not come in 0603. A tantalum holds its value, and at 1.1 V a 6.3 V part runs far below its rating |
| C8 (DVDD) | 1 µF 0402 | **1 µF 0603** | Same part as C2, C5, C6 and C7 |

**Layout changes:**
- **C1 and C3** sit in the same places, on the same traces.
- **C4** keeps R1's position, traces and ground via. It is polarised: the banded end goes on the pad marked **+**, nearer the chip.
- **C8** turned 90° in the same spot. Its ground goes through a new via just to its right, and the old via and stub are gone.
- **Silkscreen:** a **+** marks C4's VCAP1 pad, and the title reads R1.1.

**Checks:** design rules match R1: no clearance errors and nothing unconnected, apart from the same library-footprint and silkscreen notes. The schematic was redrawn from the new board and its netlist matches the PCB net for net.

**JLC files:** the old JLC BOM/CPL CSVs are removed, since they no longer match. Generate fresh ones with the KiCad JLC plugin.

Everything below describes R1 and still applies to R1.1.

**R1** is the [ADS1299 2-layer R2.3](../xiao_ads1299_2L) board rebuilt for the **ADS1299-4** (4 channels, same TQFP-64 package). Every channel now has its own positive and negative input on the output header. The negative inputs are no longer tied to SRB1 on the board.

Apart from the input routing and JP6, everything is the same as R2.3:
- Placement, decoupling, power, SPI/CS/DRDY/CLK routing.
- Solder jumpers, guard and ground fill.
- The stacking scheme, and the shape and position of J3.



## What changed from ADS1299 2L R2.3

- **U1:** ADS1299-4PAG (tray) or ADS1299-4PAGR (reel, LCSC **C2651574**).
- **Differential inputs:** chip pins 16 down to 9 (IN1P, IN1N … IN4P, IN4N) go to J3 pins 1–8 in the same order. Each channel takes one header column: P on the inner row, N on the outer row. The traces keep R2.3's diagonals on the bottom layer, under guard copper on both layers, with no vias.
- **Unused inputs and JP6:** pins 1–8 (IN8N … IN5P, channels 5–8 on the 8-channel part) join a short bus under the chip. The bus goes to the centre pad of **JP6**, a 3-pad solder jumper on the top side between C10 and R2. Bridge the centre pad to the pad marked **AV** for AVDD, which is what TI's datasheet asks: *"Connect unused analog inputs directly to AVDD."* Bridge it to the pad marked **G** for the guard. Like every jumper on the board, JP6 ships open, so a board with JP6 left open has the unused inputs floating. That gives three cases to compare; see [Testing the unused-input options](#testing-the-unused-input-options).
- **SRB1 and SRB2:** both leave the chip through vias beside pins 17/18. On the top layer they run straight across, just below C10, toward R2. Before R2 they turn down over the unused-input side of the chip (pins 1–8). Then they drop through two vias to the bottom layer, in the area channels 5–8 used to occupy, and reach J3 pins 9 and 10 from there. No SRB copper runs over or under any active input trace, and nothing on the board connects SRB1 to the negative inputs. The two lines are 0.7 mm apart, so guard copper fills between them.
- **Guard fill:** both guard pours now use the smallest clearance and width the fab supports (0.15 mm), so they reach into every gap of 0.45 mm or more. The top-side guard is one 136 mm² pour over the whole input field. On the bottom, three strips between input traces and the freed channel 5–8 area each have their own guard via, so none of them is left floating. Only the narrowest strips next to the J3 pads, where no via fits, stay bare.
- **Silkscreen:** the bottom-side header labels read `1+ 2+ 3+ 4+` above the inner row and `1- 2- 3- 4-` below the outer row. The chip label reads ADS1299-4, and the title reads XIAO-ADS1299-4 R1.
- **C10's ground via** moved 0.6 mm left to make room for JP6, and the C2 and G/AV labels moved to suit.

Checks:
- The design-rule report shows no clearance errors and nothing unconnected. Its only entries are the same 25 library-footprint notes and 4 jumper-outline silk notes as R2.3.
- `tools/check_via_in_pad.py` finds no via in any part pad.
- Every trace is straight or at 45°.
- Every guard pour piece connects to the guard through a via or the main pour.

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
| JP6 | AV · G | unused inputs (pins 1–8): centre to AV = AVDD, centre to G = guard, open = floating |

**Single board:** bridge JP1 and JP4, and JP6 to AV (TI's recommendation) unless you are testing the other options.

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

## Testing the unused-input options

The datasheet doesn't say whether pins 1–8 connect to anything inside the ADS1299-4. Pin 8 sits 0.2 mm from pin 9 (IN4N), so channel 4 is where any difference should show.

| JP6 | Unused inputs | Expected |
|---|---|---|
| centre–AV | AVDD (5 V) | TI's supported setting. 5 V sits next to IN4N, so flux left between pins 8 and 9 can add drift or noise on channel 4; wash the board after assembly. |
| centre–G | guard (body DC level) | Pin 8 sits at almost the same voltage as IN4N, so there is almost no leakage path. Not tested by TI. |
| open | floating | Unpredictable: the pins may drift. Mainly useful as a comparison. |

To compare them, build boards with each setting and short channel 4's inputs. You can also use the internal input short (CH4SET MUX = 001). Compare channel 4's noise and offset with channels 1–3. Run each test twice: once on a freshly washed board, and once after a few hours in a humid room.

## Second board in a stack

This is the same as R2.3:
- Leave off R2, C9 and R3 on board 2, and set PD_BIAS = 0 in its CONFIG3.
- Link pins 13 and 14 between the boards.
- Use long-tail stacking headers for J1/J2 on the lower board.

For a shared reference in referential mode, wire both boards' SRB1 pins to the same reference electrode.
