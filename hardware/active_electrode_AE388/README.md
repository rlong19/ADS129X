# AE388 active electrode, R1

A 12 mm round active EEG electrode, about the size of a 4 mm ECG snap. An OPA388 zero-drift op-amp sits on top. A 7.5 mm gold pad on the bottom takes a soldered snap (a male stud for snap-on dry or gel electrodes, or a female socket for disposable ECG electrodes). The same board builds either as a unity-gain buffer or as a gain-of-10 preamp.

![top and bottom](plots/AE388_active_electrode_R1_top_bottom.png)

## Circuit

```
snap pad (E) ── R1 1k ── U1 +IN          U1 OUT ── R4 100R ── O (cable out)
                         U1 −IN (FB) ──┬── R2 ── U1 OUT
                                       └── R3 ── M (VM, mid-supply)
U1 V+ = + (5 V),  V− = G (GND),  C1 1 µF decoupling
```

| Build | R2 | R3 | Gain | Wires |
|---|---|---|---|---|
| Unity buffer | 0 Ω | not fitted | 1 | 3 (G, +, O) |
| Gain-10 preamp | 1.8 kΩ 0.1 % | 200 Ω 0.1 % | 10 | 4 (G, +, O, M) |

- **Gain 10** is for the ADS1298. It lowers that chip's effective noise to about ADS1299 level (about 0.17 µVrms per channel at 500 SPS, with PGA 6). With an ADS1299, use unity gain, because extra gain doesn't improve on its own noise.
- **Gain matching:** at gain 10 every electrode, the reference included, must use the same 0.1 % resistors. Any mismatch turns leftover common mode into a differential signal.
- **Input range:** at gain 10 with PGA 6, the range at the electrode is ±67 mV. That's fine for gel Ag/AgCl electrodes. Dry electrodes can have larger DC offsets, so use unity gain with them.
- **VM (mid-supply):** for gain 10, VM must be one quiet mid-supply shared by all electrodes. A 2 × 10 kΩ divider from 5 V with 10 µF to ground, at the board end, works. Its noise is common to every electrode and cancels in each differential channel.
- **No bias resistor:** the input relies on the body being held near mid-supply by the RLD electrode.

## Guarding

- **Top:** a guard pour on the −IN (feedback) node surrounds the whole high-impedance input path: R1, +IN and the electrode via. In closed loop, −IN follows +IN, so this is a true driven guard for each electrode.
- **Bottom:** the same guard forms a ring around the snap pad, under solder mask. A via joins the two guard pours.
- **Ground:** the rest of the top layer is a ground pour.

## Cable pads (top edge)

| Pad | Top label (bottom silk) | Signal |
|---|---|---|
| 1 | G | Ground, from the board's GND |
| 2 | + | 5 V, from the XIAO header's 5V pin |
| 3 | O | Buffered output, to the J3 pins |
| 4 | M | VM, mid-supply (gain-10 build only) |

Use thin flexible wire (30–32 AWG), and fix it with a drop of glue or heat-shrink for strain relief.

## Fabrication

- **Board:** 2 layers, 12 mm round, 0.8–1.0 mm thick to keep it light. Use an **ENIG** finish, so the snap pad is gold.
- **Assembly:** JLC places U1, R1–R4 and C1 on the top. Solder the snap to the bottom pad by hand afterwards.
- **Design checks:** the design-rule report shows no errors and nothing unconnected; the only notes are about custom footprints.
- **Power:** the OPA388 draws about 1.9 mA, so about 10 mW per electrode at 5 V.

## Using it with the XIAO-ADS1298 board

- **Signal electrodes:** wire each output (O) to that electrode's J3 P pins.
- **Reference electrode:** use another AE388, and wire its output to all the negative (N) pins.
- **RLD electrode:** keep it passive, a plain snap wired to J5 RLD.
- **Lead-off:** the ADS1298's built-in lead-off detection can't see through the buffer. Detect a lifted electrode in firmware instead, from its channels going to a rail.
