# XIAO-ADS1298 8-channel shield, 2-layer, R1 (differential inputs)

**R1** is the [ADS1299 2-layer R2.3](../xiao_ads1299_2L) board rebuilt for the **ADS1298**. It has 8 fully differential channels on a 2×8 right-angle header (J3). RLD− and the guard come out on a vertical 1×2 header (J4) on the left edge, and WCT and RLD on another (J5) on the right edge. A 3-pad solder jumper (JP6) sets what drives the guard: the filtered RLD output or the WCT. There is no SRB pin: the ADS1298 has none.

Board size: 21.2 × 31.9 mm.

![top and bottom](plots/XIAO_ADS1298_8ch_2L_R1_top_bottom.png)

## What changed from ADS1299 2L R2.3

- **U1:** ADS1298IPAG (tray) or ADS1298IPAGR (reel, LCSC **C527440**). The LCSC field is set on the footprint for the JLC BOM/CPL plugin.
- **Board taller:** the board extends downward to make room for the 2×8 header. It is 21.2 mm wide, so there is room for one N lane to the right of every header column.
- **Chip moved down 2.54 mm** toward J3, which shortens the input leads.
- **Input leads:** all 16 run on the bottom layer with no vias, fanning out in a single layer with no crossings. Channels 1–4 fan left and channels 5–8 fan right, as mirror images. Each lead is 8.9–14.4 mm long.
- **Guard:** one guard net. JP6 picks its source: RLDOUT through R3 (100 kΩ) filtered by C10 (2.2 µF), or the WCT. See [Guard source, JP6](#guard-source-jp6).
  - The top-side guard is one continuous 228 mm² pour. It runs from the chip's input pins to J3, over every input lead. The RLD parts (C9, R2, R3, C10) were moved above it so that nothing breaks the pour.
  - On the bottom, guard copper fills every gap between neighbouring leads. Each strip between the leads has its own guard via to the top pour, so none is left out or floating.
- **Ground:** ground fill covers the rest of both layers and is stitched with vias.

Checks:
- The design-rule report shows no clearance errors and nothing unconnected. Its only entries are 4 jumper-outline silk notes and the usual library-footprint notes, the same as the other 2-layer boards.
- `tools/check_via_in_pad.py` finds no via in any part pad.
- Every trace is straight or at 45°.

## Input header J3 (2×8, 2.54 mm, right angle, bottom side)

Odd pins are on the inner row, even pins on the outer row. Pin 1 has the square pad. The silkscreen marks `1+ … 8+` above the inner row and `1- … 8-` below the outer row.

| Column | Inner row | Outer row |
|---|---|---|
| 1 | 1 IN1P | 2 IN1N |
| 2 | 3 IN2P | 4 IN2N |
| 3 | 5 IN3P | 6 IN3N |
| 4 | 7 IN4P | 8 IN4N |
| 5 | 9 IN5P | 10 IN5N |
| 6 | 11 IN6P | 12 IN6N |
| 7 | 13 IN7P | 14 IN7N |
| 8 | 15 IN8P | 16 IN8N |

## RLD / WCT / guard headers J4 and J5 (1×2 each, 2.54 mm, vertical, bottom side)

The headers stand vertically on the two board edges, in line with J3's outer columns, 2.54 mm below the XIAO's D6/D7 pins. The labels are on the bottom silkscreen beside the pins.

| Header | Pin | Position | Silkscreen | Signal |
|---|---|---|---|---|
| J4 | 1 | left edge, upper | RLD- | RLDINV, the RLD amplifier's inverting input (chip pin 61) |
| J4 | 2 | left edge, lower | GRD | guard |
| J5 | 1 | right edge, upper | WCT | Wilson central terminal (chip pin 64) |
| J5 | 2 | right edge, lower | RLD | RLDOUT, the right-leg drive output (chip pin 63) |

J4 carries the two signals shared between stacked boards, so a 2-wire link joins J4 on both boards.

RLDINV crosses to the left on the top layer. It runs above the chip, clear of the inputs, then drops to J4 inside the guard pour. RLDOUT and WCT stay on the bottom layer and run down from the chip to J5.

## Guard source, JP6

JP6 is a 3-pad solder jumper on the top side, just below R3. Its centre pad is the guard. Like every jumper, it ships open, so bridge one side before use.

| JP6 | Guard driven by | Use |
|---|---|---|
| centre–R | RLDOUT through R3, filtered by C10 (about 0.7 Hz) | Default. The guard sits at the DC level the RLD holds the body at, which stops leakage. |
| centre–W | WCT (chip pin 64) | Experimental. The guard follows the input common mode that the RLD leaves behind, which also bootstraps the input-to-guard and shield capacitance. R3 and C10 are disconnected from the guard. |
| open | not driven on this board | Board 2 of a stack, whose guard comes from board 1 through J4. |

Notes for W mode:
- **Choosing the WCT inputs:** the WCT can only use IN1P–IN4N (channels 1–4). Power up one, two or three WCT amplifiers in WCT1/WCT2, and the WCT output is the average of the inputs they select. Pick electrodes that represent the common mode, spread across the head.
- **Drive strength:** TI says the WCT should only drive very high impedances, and should be buffered for anything lower. The guard copper is mostly capacitive, with no resistive load in W mode, so a direct connection is reasonable to try. With long shielded leads on GRD, or if the guard rings, leave JP6 open and drive GRD from an op-amp follower fed by J5 WCT, with 100 Ω–1 kΩ in series.
- **Stability:** the WCT-to-guard path is a bootstrap loop with gain just under 1. Check for peaking with a scope on GRD the first time you try it with leads attached.

## ADS1298 pin handling

| Pin(s) | Name | Connection |
|---|---|---|
| 17, 18 | TESTP_PACE_OUT1/2 | not connected |
| 31 | RESV1 | ground |
| 42, 44, 45 | GPIO1–3 | ground, per the datasheet |
| 46 | GPIO4 | LED D1 (active low) |
| 60 | RLDREF | not connected (use the internal RLD reference) |
| 61 | RLDINV | R2 ∥ C9 feedback to RLDOUT; J4 pin 1 |
| 62 | RLDIN | AVDD |
| 63 | RLDOUT | J5 pin 2; R3 to JP6 R |
| 64 | WCT | J5 pin 1; JP6 W |

## Solder jumpers (top side, all ship open)

JP1–JP5 are identical to R2.3.

| Jumper | Silkscreen | Effect when bridged |
|---|---|---|
| JP1 | 1 | chip select on D3 (single board, or board 1 of a stack) |
| JP5 | 2 | chip select on D7 (board 2) |
| JP4 | DRDY | DRDY to D0 (single board or board 1 only) |
| JP2 | CLK | ADS CLK pin to D1, the shared clock (both boards of a stack) |
| JP3 | EXT | CLKSEL to ground: external clock (board 2 only) |
| JP6 | R · W | guard source: centre to R = filtered RLDOUT, centre to W = WCT, open = not driven (board 2) |

**Single board:** bridge JP1, JP4, and JP6 to R.

## XIAO pin use

The pin use is the same as on the other 2-layer XIAO boards, so one firmware build serves them all.

| XIAO pin | Signal |
|---|---|
| D0 | DRDY (JP4) |
| D1 | shared ADS clock (JP2) |
| D3 | CS, board 1 (JP1) |
| D7 | CS, board 2 (JP5) |
| D8 / D9 / D10 | SCK / MISO / MOSI |
| D2, D4, D5, D6 | free; pass through the stacking headers (D4/D5 = I²C) |
| 5V / 3V3 | AVDD (4.75–5.25 V; USB or 5 V fed into the USB port) / DVDD |

This works on any Seeed XIAO, including the nRF52840, nRF54L15, ESP32-S3/C3/C6 and MG24.

## Firmware notes

- **ID register:** 0x92 on the ADS1298 (0x3E on the ADS1299, 0x3C on the ADS1299-4). Use it to detect which board is fitted.
- **Frame size:** each DRDY frame is 3 status bytes plus 8 × 3 channel bytes, 27 bytes in all.
- **RLD:** set PD_RLD = 1 and RLDREF_INT = 1 in CONFIG3, since RLDREF (pin 60) is not connected. Choose the channels that drive it in RLD_SENSP and RLD_SENSN.
- **WCT:** set WCT1/WCT2 to choose which inputs (IN1P–IN4N only) feed the Wilson terminal and to power up one, two or three of its amplifiers. Leave them off unless WCT is used, at J5 or as the guard source (JP6 W).
- **Pace:** leave PD_PACE = 0, since pins 17/18 are not connected.
- **GPIO:** set GPIO1–3 as inputs (they are tied to ground) and GPIO4 as an output, driven low to light the LED.
- **High-resolution mode:** for EEG, use HR mode (CONFIG1 bit 7) and the 4 V reference (CONFIG3 VREF_4V = 1). With the 5 V supply, the datasheet gives about 0.6 µVrms at gain 12 and 1 kSPS. Averaging channels with the same inputs lowers that by √N.

## Second board in a stack

- Leave off R2, C9, R3 and C10 on board 2, leave its JP6 open, and set PD_RLD = 0 in its CONFIG3.
- Link J4 (RLD− and GRD) between the boards, pin to pin.
- Use long-tail stacking headers for J1/J2 on the lower board.
