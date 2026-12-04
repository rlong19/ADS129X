# AE376 active electrode, R1 (folder and files keep the AE388 name)

A 12 mm round active EEG electrode, about the size of a 4 mm ECG snap. An OPA376 low-noise CMOS op-amp sits on top in the small SC-70-5 package (OPA376AIDCKR, LCSC C2057475; the SOT-23 version was out of stock at JLC). The board was first drawn for the OPA388, so its folder and files are named AE388; the silkscreen reads AE376. A 7.5 mm gold pad on the bottom takes a soldered snap (a male stud for snap-on dry or gel electrodes, or a female socket for disposable ECG electrodes). The same board builds as a unity-gain buffer, or as a gain-of-6 (default) or gain-of-10 preamp.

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
| **Gain-6 preamp (default)** | 1.0 kΩ 0.1 % | 200 Ω 0.1 % | 6 | 4 (G, +, O, M) |
| Gain-10 preamp | 1.8 kΩ 0.1 % | 200 Ω 0.1 % | 10 | 4 (G, +, O, M) |

- **Gain 6 (default)** is for the ADS1298. Set its PGA to 4 or 6 in firmware. Total input-referred noise at 500 SPS is about 0.20 µVrms at PGA 6 (±111 mV range at the electrode) or about 0.22 µVrms at PGA 4 (±167 mV), which is ADS1299 level. The preamp can swing ±400 mV before saturating, so the ADS1298 always clips first, and the electrode recovers cleanly from artefacts.
- **Gain 10** gets about 0.19 µVrms at PGA 6, but only ±67 mV of range, and the preamp saturates at ±240 mV. Use it only with low-offset gel electrodes.
- **With an ADS1299,** use unity gain, because extra gain doesn't improve on its own noise.
- **Gain matching:** in either gain build, every electrode, the reference included, must use the same 0.1 % resistors. Any mismatch turns leftover common mode into a differential signal.
- **Input range:** gel Ag/AgCl offsets of tens of mV fit any of these settings. For dry electrodes, use gain 6 with PGA 4 (±167 mV), or unity gain.
- **VM (mid-supply):** for either gain build, VM must be one quiet mid-supply shared by all electrodes. A 2 × 10 kΩ divider from 5 V with 10 µF to ground, at the board end, works. Its noise is common to every electrode and cancels in each differential channel.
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
| 4 | M | VM, mid-supply (gain builds only; not used at unity) |

Use thin flexible wire (30–32 AWG), and fix it with a drop of glue or heat-shrink for strain relief.

## Fabrication

- **Board:** 2 layers, 12 mm round, 0.8–1.0 mm thick to keep it light. Use an **ENIG** finish, so the snap pad is gold.
- **Assembly:** JLC places U1, R1–R4 and C1 on the top. Solder the snap to the bottom pad by hand afterwards.
- **Placement file:** U1 (SC-70-5) has `JLCPCB Rotation Offset` set to 0: JLC's SC-70-5 model matches KiCad's orientation, unlike its SOT-23-5 model, which needed 180. Check pin 1 against the silkscreen dot in JLC's placement preview. Note the SC-70 pinout differs from the SOT-23: pin 1 is +IN, 3 is −IN, 4 is OUT.
- **Silkscreen:** part labels (U1, R1–R4, C1) are on the top, plus a pin-1 dot next to U1.
- **Design checks:** the design-rule report shows no errors and nothing unconnected; the only notes are about custom footprints.
- **Power:** the OPA376 draws about 760 µA, so about 3.8 mW per electrode at 5 V.
- **Op-amp choice:** the OPA376 has almost no current noise (2 fA/√Hz), so the electrode-skin impedance adds no noise, even with dry electrodes. Its one weakness is some low-frequency (1/f) noise, about 0.8 µVpp from 0.1 to 10 Hz, which is negligible next to sleep slow waves. Expect about 0.21 µVrms per channel instead of the OPA388's 0.19. The OPA388 is SOT-23-5 only, so going back to it would need the earlier SOT-23 footprint (in the git history). Avoid chopper op-amps with pA-level current noise (for example the SGM8959): through a 10 kΩ electrode they add several times their own voltage noise.

## Using it with the XIAO-ADS1298 board

- **Signal electrodes:** wire each output (O) to that electrode's J3 P pins.
- **Reference electrode:** use another AE388, and wire its output to all the negative (N) pins.
- **RLD electrode:** keep it passive, a plain snap wired to J5 RLD.
- **Lead-off:** the ADS1298's built-in lead-off detection can't see through the buffer. Detect a lifted electrode in firmware instead, from its channels going to a rail.
