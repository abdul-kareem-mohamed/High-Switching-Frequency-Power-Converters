
ZVS GaN buck, 1MHz, 48V --> 12V, 100W

### Operating point

* Duty cycle: D = Vout/Vin = 12/48 = 0.25. This is the ideal value for continuous conduction.
* Load current: Iout = P/V = 100/12 = 8.33 A.
* Load resistor: Rload = V/I = 12/8.33 = 1.44 Ω.

### Inductor (3.3 µH)

The inductor ripple current is ΔI = Vout(1−D)/(L·fsw). I targeted about 30–40% ripple, which is a common compromise:

* Smaller L means more ripple, more RMS current and more core and AC loss.
* Larger L means a bigger, slower inductor.

For ΔI = 3 A: L = 12 × 0.75 / (1 MHz × 3 A) = 3.0 µH. I rounded up to the standard value 3.3 µH, which gives ΔI = 2.73 A.  

The peak inductor current is 8.33 + 2.73/2 ≈ 9.7 A, so a real inductor needs a saturation rating of about 11–12 A or more. The converter stays in continuous conduction down to a load of about 1.4 A.  

### Output capacitor (22 µF, 3 mΩ ESR)

The capacitive ripple is ΔV = ΔI/(8·fsw·C).

To get 50 mV: C = 2.73/(8 × 1 MHz × 0.05) ≈ 6.8 µF.
I chose 22 µF for margin, which gives ≈ 15 mV.
The ESR adds ΔI × ESR = 2.73 × 3 mΩ ≈ 8 mV.

The total output ripple is therefore in the range of 15–25 mV. Ceramic capacitors lose a lot of capacitance under DC bias, so a real build needs more than 22 µF of physical capacitance.  

### Input capacitor (6.8 µF)

The input ripple is ΔVin = Iout·D(1−D)/(fsw·C) = 8.33 × 0.1875 / (1 MHz × 6.8 µF) ≈ 0.23 V.

The input capacitor must also carry the pulsed current, with an RMS value of Iout·√(D(1−D)) ≈ 3.6 A. A real design needs several ceramic capacitors in parallel to handle this.

### Dead time (10 ns)

GaN switches in a few ns, so a short dead time is enough.

If the dead time is too short, both switches conduct at once (shoot-through).
If it is too long, the reverse-conduction diode loses power: 1.9 V × 8.33 A × 20 ns × 1 MHz ≈ 0.3 W.

I picked 10 ns as a compromise.  

### Gate pulse timing

* High-side on-time: D × T = 0.253 × 1000 ns = 253 ns. The extra 3 ns over the ideal 250 ns compensates for the small voltage losses.
* Low-side delay (td = 263 ns): the high-side on-time plus the 10 ns dead time.
* Low-side width (tw = 727 ns): 1000 − 253 − 2 × 10 = 727 ns, which leaves a dead time at both edges.
* Gate level 0 to 1 V: this is just a logic signal for the ideal switch (threshold 0.5 V). A real GaN gate is driven at about 5 V.

<img width="1872" height="853" alt="image" src="https://github.com/user-attachments/assets/1c3b886e-26b7-4900-af28-dc317b029f86" /> <br>
Figure 1: output voltage waveform

Vout rings up to about 20 V, then settles near 12 V. This is the startup transient. With no soft start or feedback, the L-C filter is underdamped, so it overshoots and rings.  

### Why the output overshoots to ~20 V

At t = 0 the output capacitor is empty and the inductor has no current. The converter suddenly applies a 25% duty cycle with no feedback to limit it. The L and C then form a resonant circuit that gets "kicked", like a spring with little damping, so the voltage overshoots its final value and rings before settling.

Q describes how strongly a resonant circuit rings. The load resistor is what damps it, and for an L–C filter with a parallel load:

Q = R·√(C/L) = 1.44 × √(22 µF / 3.3 µH) ≈ 3.7

Q < 0.5 means no ringing (overdamped).
Q > 0.5 means ringing (underdamped). Higher Q means more ringing.

Equivalently, the damping ratio is ζ = 1/(2Q) ≈ 0.13, which is very light damping.  

For a second-order system the step overshoot is exp(−πζ/√(1−ζ²)) ≈ 65%. So 12 V × 1.65 ≈ 19.8 V, which matches the ~20 V peak in the plot (figure 1).

The ringing is about 18 kHz (roughly 55 µs per cycle). That matches the filter's natural frequency, 1/(2π√(3.3 µH × 22 µF)) ≈ 18.7 kHz, which is a good sign the model behaves as designed.  

### Why it takes ~300 µs to settle

The ringing envelope decays with a time constant of about 2RC = 2 × 1.44 × 22 µF ≈ 63 µs. Settling takes around 4 time constants, or about 250 µs, which is consistent with the plot (figure 1). It settles about 12.2 V.

<img width="1886" height="850" alt="image" src="https://github.com/user-attachments/assets/deed296e-086d-4a4f-8a11-9adb885c1655" /> <br>
Figure 2: output voltage ripple in steady state. Average of Vout = 12.2 V and peak-to-peak output voltage corresponds to 17.1 mV <br>  

<img width="1882" height="753" alt="image" src="https://github.com/user-attachments/assets/fa1442bd-bf71-4f63-b355-eb04eda5f2be" /> <br>
Figure 3: Inductor current ripple in steady state. Average of I(L1) = 8.3 A and peak-to-peak current ripple corresponds to 2.66 A <br>

<img width="1870" height="747" alt="image" src="https://github.com/user-attachments/assets/9bc6f226-d394-48d9-a441-5f70200c016a" /> <br>
Figure 4: Switch node shape. 25% duty cycle = 250ns and switching period = 1us. -1.9 V dip for 10ns as a result of dead time and reverse conduction voltage drop of the switch. <br>  

To prevent shoot-through (both switches conducting simultaneously and shorting the $48\text{ V}$ bus to ground), the gate driver inserts two brief dead-time windows per cycle where both switches are OFF. Because $I_{L1}$ must keep flowing during both windows, it pulls charge out of the switch-node capacitance ($C_{\text{oss}}$), driving $V_{\text{sw}}$ negative until the low-side device begins conducting in the third quadrant (current flowing from Ground/Source up to Switch Node/Drain):

* Falling-edge dead time (High-side OFF $\to$ Low-side ON): When the high-side turns OFF, $I_{L1}$ discharges $V_{\text{sw}}$ rapidly from $\sim 48\text{ V}$ down past $0\text{ V}$. Once $V_{\text{sw}}$ reaches $-V_{\text{SD}}$ ($\approx -1.9\text{ V}$), the low-side switch clamps the node and carries the full inductor current. The moment the low-side gate turns ON, its channel resistance drops to $R_{\text{DS(on)}}$ and $V_{\text{sw}}$ steps up from $-1.9\text{ V}$ to just below $0\text{ V}$ ($-I_L \cdot R_{\text{DS(on)}}$).
* Rising-edge dead time (Low-side OFF $\to$ High-side ON): When the low-side gate turns OFF, $I_{L1}$ is still positive at its valley value. Because the low-resistance forward channel just closed, $V_{\text{sw}}$ immediately drops back down to $\approx -1.9\text{ V}$ to force reverse conduction again until the high-side switch turns ON and pulls $V_{\text{sw}}$ back up to $\sim 48\text{ V}$.

### Why the Dip Is $\approx -1.9\text{ V}$ (GaN vs. Silicon MOSFET)  

The exact depth of that negative shelf reveals the underlying semiconductor physics of the low-side switch. In a standard Silicon MOSFET, a physical parasitic PN body diode exists between source and drain. Once $V_{\text{sw}}$ drops to roughly $-0.7\text{ V}$ to $-1.0\text{ V}$, that diode forward-biases and clamps the node.   

In an enhancement-mode GaN HEMT, there is no physical PN body diode. Instead, GaN devices are laterally symmetric: if the Drain ($V_{\text{sw}}$) drops far enough below the Source (GND), the Drain electrically acts as the new "Source" and the Source acts as the new "Drain." The 2DEG channel turns itself back on once the Gate-to-Drain voltage exceeds the device's gate threshold voltage  

$$V_{\text{th}}$:$$V_{\text{GD}} = V_{\text{GS,off}} - V_{\text{sw}} \ge V_{\text{th}}$$  

Solving for the reverse-conduction drop   

$$V_{\text{SD}} = -V_{\text{sw}}$$ (and adding the voltage drop across the reverse-conducting channel resistance $R_{\text{SD}}$) gives:  

$$V_{\text{SD}} \approx V_{\text{th}} - V_{\text{GS,off}} + I_L \cdot R_{\text{SD}}$$  

With a typical $0\text{ V}$ turn-off drive ($V_{\text{GS,off}} = 0\text{ V}$), a GaN threshold of $V_{\text{th}} \approx 1.4\text{--}1.7\text{ V}$, and a few hundred millivolts of resistive/transconductance drop at $\sim 7\text{--}10\text{ A}$, $V_{\text{SD}}$ lands right around $1.9\text{ V}$, producing the $\approx -1.9\text{ V}$ dead-time shelf.

* Dead-time conduction loss: Each dead-time interval dissipates $P_{\text{dead}} = V_{\text{SD}} \cdot I_L \cdot t_{\text{dead}} \cdot f_{\text{sw}}$. Because $V_{\text{SD}} \approx 1.9\text{ V}$ is 10–20 times larger than the on-state drop ($I_L R_{\text{DS(on)}}$), excess dead time quickly heats the low-side switch at $1\text{ MHz}$—for example, $20\text{ ns}$ of dead time at $1\text{ MHz}$ and $8.3\text{ A}$ burns roughly $0.32\text{ W}$ per edge. Keeping dead time tight (typically $5\text{--}20\text{ ns}$) is essential.

* Penalty of negative gate-off bias: Notice from $V_{\text{SD}} \approx V_{\text{th}} - V_{\text{GS,off}} + I_L R_{\text{SD}}$ that driving a GaN gate to $-3\text{ V}$ when OFF pushes $V_{\text{SD}}$ up to $\sim 5\text{ V}$, more than doubling dead-time losses. That is why low-voltage GaN buck stages usually turn off to $0\text{ V}$ rather than a negative rail.

### Inductor ripple current reduction (version 1)

Now, I want to reduce the current ripple even further down to 5%, so ΔI = 0.05 × 8.33 A ≈ 0.42 A.  

L = Vout(1 − D) / (fsw · ΔI) = 12 × 0.75 / (1 MHz × 0.42 A) ≈ 21.6 µH ≈ 22 µH.

<img width="1902" height="885" alt="image" src="https://github.com/user-attachments/assets/b56b9321-97c5-4843-ba52-f7be4d41eb16" />  

| Quantity | Before (3.3 µH) | After (22 µH) |
|---|---|---|
| Inductor ripple (p-p) | ≈ 2.7 A | ≈ 0.41 A |
| Peak inductor current | ≈ 9.7 A | ≈ 8.5 A |
| Output voltage ripple | ≈ 15–25 mV | ≈ 3–4 mV (ΔI/(8·fsw·C) ≈ 2.3 mV, plus ΔI × ESR ≈ 1.2 mV) |
| LC natural frequency | ≈ 18.7 kHz | ≈ 7.2 kHz (period ≈ 139 µs) |
| Q = R·√(C/L) | ≈ 3.7 | ≈ 1.44 |
| Start-up overshoot | ≈ 65% (about 20 V) | ≈ 30% (about 15–16 V) |
| Inductor current slew (Vin−Vout)/L | ≈ 11 A/µs | ≈ 1.6 A/µs |
| Minimum load for continuous conduction | ≈ 1.4 A | ≈ 0.2 A |  

### Replacing the ideal GaN model with EPC2218 GaN model  

Requirement |	converter |	EPC2218 |	Verdict |
|---|---|---|---|
Voltage |	48 V input (a 48 V bus can reach 55–60 V), plus switching overshoot |	100 V continuous, 120 V repetitive transient | Good margin (48% of rating at nominal) |
Current	| 8.4 A average, about 8.6 A peak |	60 A continuous, 309 A pulsed	| Hugely oversized |
Gate drive |	Logic-level 5 V drive |	5 V drive, 6 V max	| Standard for eGaN |
Models |	Needed a vendor SPICE model |	Available on EPC's site |	Good |  

**Cons**: It might be oversized for 8A at 1MHz  

* Conduction loss is tiny. With 8.4 A RMS: high side ≈ 8.4² × 3.2 mΩ × 0.25 ≈ 0.06 W, low side ≈ 0.17 W, so about 0.2 W in total. The die is rated for 60 A, but only using a small fraction of it.
* Switching loss is large in comparison. The output-capacitance energy is about ½ × 740 pF × 50² ≈ 0.9 µJ per device per cycle (datasheet effective Coss, energy related). At 1 MHz, with both FETs involved, that is on the order of 1–2 W. The overlap loss during the hard-switched turn-on, estimated at about ½ × 48 V × 8.4 A × 5 ns ≈ 1 µJ, adds roughly another 1 W at 1 MHz. Gate-drive loss is only about 0.1 W.

### Gate Driver Selection  

1. Datasheet numbers that set the requirements

Parameter |	Datasheet |	What it means for the driver |
|---|---|---|
Gate drive |	5 V on, 0 V off (negative voltage not needed) |	Needs a regulated 5 V output |
Max VGS	| +6 V / −4 V	| Only 1 V of headroom above 5 V, so the supply must be tight and ringing must stay small |
VGS(th)	| 1.1 V typ (0.8 min, 2.5 max)	| Low threshold, so the off-state needs a strong pull-down to avoid false turn-on |
QG	| 10.5 nC typ, 13.6 nC max (5 V, 50 V)	| Sets gate-drive current and power |
QGD	| 1.5 nC	| Miller charge, which sets the switching speed |
Ciss / Cmill	| 1189 pF / 4.3 pF (at 50 V)	| Sets the gate-loop damping and the dv/dt coupling |
RG (internal)	| 0.4 Ω	| Adds to the external gate resistor |
QOSS	| 46 nC typ (69 max) at 50 V	| Sets how fast the switch node can move |

2. Sizing the drive

* **Gate drive power (per FET)**: P = QG · VG · fsw = 10.5 nC × 5 V × 1 MHz ≈ 53 mW (68 mW at the max QG). For both FETs, about 0.1–0.14 W. The average gate supply current is QG · fsw ≈ 10–14 mA per FET.
* **Gate current for the switching speed**: From the datasheet, the VPlateau (or Vgp) is at about 2.05 V (measured at 25 A, VDS = 50 V). Ig = (VDRIVE − Vplateau) / Rg(total) = (5 V − 2.05 V) / Rg(total). Rg(total) = 0.4 Ω (internal, datasheet) + external Rg + driver output resistance. For Rg = 2Ω, Rg(total) = 3.4Ω, then Ig (plateau) = 0.87 A and average Cgd ≈ QGD / ΔV = 1.5 nC / 50 V ≈ 30 pF and dv/dt = Ig/Cgd = 29 V/ns. Turn on voltage fall time, tvf = QGD/Ig = 1.7ns. At the start of turn-on the gate current peaks at about 5 V / Rg(total) (about 1.5 A for 3.4 Ω), so the driver needs to supply roughly 1.5 A peak with that gate resistor. Therefore a driver about 1A or more and a very high current driver is not needed. The edge speed will more likely be limited by how fast the load current can move the output charge (QOSS ≈ 46 nC at 8 A takes about 6 ns).
* **Gate loop damping**: for critical damping the total series resistance should be at least 2·√(L/Ciss). With 2 nH loop inductance (assumed) and 1.2 nF (at 50V, from datasheet): 2·√(2 nH / 1.2 nF) ≈ 2.6 Ω in total. That total includes the driver output resistance (~1 Ω for a typical GaN driver) and the 0.4 Ω internal gate resistance, so an external Rg of about 1–2 Ω is a sensible start: External Rg = 2.6 − 0.4 (internal, datasheet) − 1 (driver, assumed) ≈ 1.2 Ω. Ringing frequency = 1 / (2π√(L·Ciss)) ≈ 103 MHz.
* **False turn-on check (the main risk with 1.1 V threshold)**: when the switch node rises, the Miller current Crss · dv/dt flows into the off-state FET's gate. At 4.3 pF and 20 V/ns that is about 86 mA. To keep VGS under the 0.8 V minimum threshold, the total gate pull-down resistance must be below roughly 0.8 V / 86 mA ≈ 9 Ω. That's a rough check using the 50 V value, and Cgd is larger at low VDS, so need a margin. It is easier to meet with a low-resistance pull-down, so a split Rg is common: for example 2–3 Ω for turn-on and 1 Ω (or a diode-bypassed resistor) for turn-off.

3. What to look for in a real driver

* Regulated 5 V gate output, or a driver that is explicitly designed for eGaN FETs, since the margin to 6 V is small.
* Switch-node voltage rating: at least 100 V (rail is 48 V, with ringing on top), and tolerance of the negative swing during dead time.
* dv/dt immunity (CMTI): the GaN edges can exceed 50 V/ns on a real board.
* Propagation delay matching and dead-time control, so you can keep the dead time to about 5–10 ns.
* Speed: comfortably above 1 MHz, with minimum pulse width well below your 250 ns on-time.









