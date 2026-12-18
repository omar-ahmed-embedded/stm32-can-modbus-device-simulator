# Crystal and MCU core calculations, rev A

Values for the MCU sheet (`hardware/mcu.kicad_sch`): the 8 MHz HSE crystal Y1 with its load
capacitors C17/C18, and the reset and boot networks. Sources are named on every number.

## 1. Inputs

| Value | Figure | Source |
|---|---|---|
| Crystal | Jauch J49SMH-A-G-G-K-8M0, 8.000 MHz, fundamental AT cut | Jauch J49SMH datasheet, ordering code |
| CL (load capacitance) | 12 pF | Jauch, CL code A |
| C0 (shunt capacitance) | < 5 pF, 5 pF used | Jauch |
| ESR max at 8 MHz | 50 Ω max (25 Ω typ) | Jauch J49SMH datasheet (22032019), ESR table, 8.0 MHz row. The 35 Ω in the BOM and component-selection.md is the 10/12 MHz row |
| Drive level | 500 µW max, 100 µW recommended | Jauch |
| Frequency tolerance / stability / aging | ±30 ppm / ±30 ppm / ±5 ppm first year | Jauch |
| Gm_crit_max of the HSE oscillator | 1.5 mA/V | DS12288 Rev 6, Table 41 (p. 117) |
| Recommended CL1, CL2 range | 5 to 20 pF | DS12288 Rev 6, p. 117 |
| I/O pin capacitance CIO | 5 pF typ | DS12288 Rev 6, Table 54 |

## 2. Load capacitors C17 = C18 = 15 pF C0G

The crystal sees C17 and C18 in series, plus the stray capacitance Cs (AN2867 Rev 25, section 3.3):

```
CL = (C1 × C2) / (C1 + C2) + Cs
C1 = C2 = C   →   CL = C/2 + Cs   →   C = 2 × (CL − Cs)
```

Stray capacitance Cs (our estimate): the two OSC pins (5 pF each) are in series as seen by the
crystal, about 2.5 pF, plus 1 to 2 pF of short PCB traces. Cs ≈ 5 pF, the value AN2867 also uses
in its example. DS12288 p. 117 gives 10 pF as a "rough estimate"; that would give C = 4 pF, below
the 5 to 20 pF range it recommends itself, so it is treated as a pessimistic bound.

```
C = 2 × (12 pF − 5 pF) = 14 pF   → next standard value (E12): 15 pF
check: CL = 15 pF / 2 + 5 pF = 12.5 pF   (target 12 pF, +0.5 pF)
with 12 pF instead: CL = 6 pF + 5 pF = 11 pF  (−1 pF): 15 pF is closer
```

Frequency effect of a wrong Cs. The motional capacitance C1m is not in the Jauch datasheet;
15 fF is assumed (typical for an 8 MHz HC-49, *estimate*):

```
pullability ≈ C1m / (2 × (C0 + CL)²)   (AN2867 Rev 25, section 3.7) = 15 fF / (2 × (17 pF)²) ≈ 26 ppm/pF
Cs = 10 pF instead of 5 pF → CL = 17.5 pF, 5.5 pF high → about −140 ppm (linear estimate, on the high side;
the exact AN2867 formula gives about −95 ppm)
```

CAN allows about 0.49 % = 4900 ppm (REQ-24), so even the pessimistic case keeps a factor of 35.
Crystal budget on its own: 30 + 30 + 5 = 65 ppm.

Dielectric: C0G (NP0), 50 V, 0805. Its value does not move with temperature or voltage, so it does
not pull the frequency.

Alternative crystal ECS-80-18-5PX (CL 18 pF, C0 7 pF, ESR 60 Ω): C = 2 × (18 − 5) = 26 pF → 27 pF.
That is above the 5 to 20 pF range DS12288 recommends for CL1/CL2 (p. 117), and the higher CL also
raises gm_crit. It is only a fallback; if it is ever fitted, recheck sections 3 and 4 with its values.

## 3. Start-up check (AN2867 Rev 25, sections 3.4 and 4.2)

The G474 datasheet gives Gm_crit_max, so the rule is gm_crit < Gm_crit_max (AN2867 section 4.2:
"If Gm_crit_max is specified instead, make sure that gmcrit for the oscillation loop is smaller
than the specified Gm_crit_max value").

```
gm_crit = 4 × ESR × (2π F)² × (C0 + CL)²
        = 4 × 50 Ω × (2π × 8 MHz)² × (5 pF + 12 pF)²
        = 200 Ω × 2.527e15 /s² × 2.89e-22 F²
        = 1.46e-4 A/V = 0.15 mA/V
0.15 mA/V < 1.5 mA/V → pass (factor 10)
```

Equivalent gain margin: AN2867 defines Gm_crit_max = gm / 5, so gm = 7.5 mA/V and
gain margin = 7.5 / 0.146 ≈ 51 ≥ 5 → pass. (Applying "≥ 5" to Gm_crit_max / gm_crit would count
the factor 5 twice.) With the real CL of 12.5 pF: 0.15 × (17.5 / 17)² = 0.155 mA/V, no change.

## 4. Drive level, no series resistor (AN2867 Rev 25, section 3.5)

```
DL   = ESR × (π × F × Ctot × Vpp)² / 2,   Ctot = C1 + Cs/2 + Cprobe
Ctot = 15 pF + 2.5 pF + 0 = 17.5 pF
Vpp  = 3.3 V (worst case: full rail swing at OSC_IN)
π × 8 MHz × 17.5 pF × 3.3 V = 1.451e-3 A
DL   = 50 Ω × (1.451e-3 A)² / 2 = 53 µW
```

53 µW < 100 µW recommended < 500 µW max. A series resistor REXT would only reduce drive level and
it adds to ESR in gm_crit, so it is not fitted.

## 5. Reset network (DS12288 Rev 6, section 5.3.15)

- Internal pull-up RPU 25 / 40 / 55 kΩ min / typ / max (Table 58). No external pull-up.
- C16 100 nF to GND at the pin (Figure 27).
- Release time after SW1: τ = 40 kΩ × 100 nF = 4 ms (55 kΩ: 5.5 ms). The input reads high above
  0.7 × VDD, reached after 1.2 τ ≈ 5 to 7 ms.
- Energy dumped into SW1 per press: ½ × 100 nF × (3.3 V)² = 0.5 µJ.

## 6. BOOT0 network

- R4 10 kΩ to GND: BOOT0 low, boot from flash (D-35).
- JP1 to +3V3, fitted: BOOT0 high, ST system bootloader (USB DFU, AN2606 Rev 71, Table 118).
- Current with JP1 fitted: 3.3 V / 10 kΩ = 0.33 mA.

## 7. Decoupling (DS12288 Rev 6, section 5.1.6, Figure 16)

| Pin(s) | Datasheet | Fitted |
|---|---|---|
| VDD 16, 32, 48, 64 | n × 100 nF + 1 × 4.7 µF | C6-C9 100 nF 50 V X7R, one per pin; C10 4.7 µF 16 V X5R |
| VDDA 29 | 10 nF + 1 µF | C12 10 nF 50 V X7R, C13 1 µF 25 V X7R |
| VREF+ 28 | 100 nF + 1 µF | C14 100 nF 50 V X7R, C15 1 µF 25 V X7R |
| VBAT 1 | not shown | C11 100 nF 50 V X7R (VBAT on +3V3; Table 14 note 1: VBAT must be connected) |

VDDA and VREF+ are on +3V3 directly: no ADC, DAC, comparator or op-amp is used, and DS12288
3.11.1 says VDDA "should preferably be connected to VDD when these peripherals are not used".
VREF+ = VDDA is allowed: DS12288 3.11.1 (VREF bullet, p. 24) says "When VDDA ≥ 2 V VREF+ must be
between 2 V and VDDA", and Table 14 limits VREF+ to VDDA + 0.4 V; tied together the difference is 0 V.

## 8. Checks on the built board

- MCO (PA8, test point TP5) outputs the HSE divided by 16 (500 kHz; the divider is set in firmware at bring-up,
  the CubeMX project still has ÷1): measure it with the logic analyzer and multiply by 16
  (bring-up, task 4.2). The offset from 8.000 MHz shows the real load-capacitance error; if it is
  large, swap C17/C18.
- NRST rise after SW1 and the BOOT0 level with and without JP1: scope / multimeter in task 4.2.
