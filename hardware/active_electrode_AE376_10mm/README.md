# AE376 10 mm active electrode, R1

A 10 mm round version of the [AE376 active electrode](../active_electrode_AE388), sized to sit on a standard ECG snap. The circuit, parts and gain options are the same as the 12 mm board; only the layout changed. The 12 mm board stays in its own folder.

A **female snap socket** is soldered to the 7 mm gold pad on the bottom, so the electrode clicks straight onto the male stud of any standard disposable ECG/EEG electrode. For custom fabric or Ag/AgCl electrodes, crimp a male stud onto them.

![top and bottom](plots/AE376_10mm_R1_top_bottom.png)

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
| **Gain-6 preamp (default)** | 1.0 kΩ 0.1 % | 200 Ω 0.1 % | 6 | 4 (G, +, O, M) |
| Gain-10 preamp | 1.8 kΩ 0.1 % | 200 Ω 0.1 % | 10 | 4 (G, +, O, M) |

Gain choice, noise figures, VM wiring and the op-amp notes are in the [12 mm board's README](../active_electrode_AE388/README.md); all of it applies here.

## Layout

- **Top, right half:** a guard pour on the −IN (feedback) node wraps the op-amp's input pins, R1, the gain resistors and the electrode via. In closed loop, −IN follows +IN, so each electrode drives its own guard.
- **Top, left half:** ground pour around the supply, output and cable pads.
- **Bottom:** the 7 mm snap pad, ringed by the same guard under solder mask. A via joins the two guard pours.

## Cable pads (left edge, top to bottom)

| Pad | Bottom silk | Signal |
|---|---|---|
| 1 | M | VM, mid-supply (gain builds only) |
| 2 | O | Buffered output |
| 3 | + | 5 V |
| 4 | G | Ground |

The pads are 1.1 × 0.5 mm on a 1.1 mm pitch. Use 30–32 AWG wire (or a 4-wire shielded cable), and pot the joint and snap in epoxy or resin for strain relief.

## Fabrication

- **Board:** 2 layers, 10 mm round, 0.8 mm thick, **ENIG** finish so the snap pad is gold.
- **Assembly:** JLC places U1, R1–R4 and C1 on the top. Solder the snap socket to the bottom pad by hand afterwards. Its flange should be 7–8 mm or smaller.
- **Placement:** U1 (SC-70-5) has `JLCPCB Rotation Offset` 0, as on the 12 mm board. Check pin 1 against the silkscreen dot in JLC's preview.
- **Silkscreen:** part labels and a pin-1 dot on the top, cable pad letters on the bottom.
- **Design checks:** no errors and nothing unconnected; the only notes are about custom footprints.
