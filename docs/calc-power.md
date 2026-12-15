# Power and USB calculations, rev A

Numbers behind the power sheet `hardware/power.kicad_sch` ("Power & USB"). Part choices and
the power budget are in `component-selection.md` (sections 2 and 7). This file covers the values
the schematic adds and the checks against the requirements.

## 1. Power path

```
USB-C J1 --VBUS--> F1 polyfuse --VBUS_FUSED--> U6 NCP360 --+5V--> C1, C2 --> U2 TLV1117LV33 --+3V3--> C3, C4, LED1, rest of board
   |                               |                          |
   CC1/CC2: R1, R2 (5.1 k to GND)  C5 1 uF 25 V               U3 USBLC6-2 VBUS pin (clamp reference)
   D+/D-  ---------------------------------------------------- U3 I/O pins --> USB_DP / USB_DM to the MCU (PA12 / PA11)
```

| Net | What it is | Fed by |
|---|---|---|
| VBUS | Raw 5 V from the plug, before the fuse | USB host or charger |
| VBUS_FUSED | After the polyfuse, before the overvoltage switch (task 1.3a) | F1 |
| +5V | Protected 5 V after the overvoltage switch | U6 OUT |
| +3V3 | Regulated 3.3 V rail for the whole board | U2 |
| GND | Ground, also the connector shield | USB host |
| USB_DP / USB_DM | USB 2.0 data pair | Joined A6/B6 and A7/B7 |
| CC1 / CC2 | Type-C configuration channel pins | R1 / R2 pull-downs |

## 2. CC pull-downs: R1, R2 = 5.1 kΩ 1 %

A Type-C source keeps VBUS switched off until it sees a pull-down resistor (Rd) on a CC pin.
Rd = 5.1 kΩ (USB Type-C specification, sink termination). Each CC pin gets its own resistor:
the cable carries only one CC wire, and which one depends on how the plug is turned. A single
resistor shared by both pins is a known design error that some sources answer with no power.

1 % parts meet every Rd tolerance in the specification (±20 % for default power, ±10 % if
higher current advertisements are ever read). *Verify the exact tolerance table in the Type-C
specification, sink CC termination section.*

## 3. Polyfuse F1: Littelfuse 1206L050

Datasheet: Littelfuse 1206L series, revised 02/26/24.

**Hold current versus temperature** (page 2, "Temperature Rerating", row 1206L050):

| Ambient around the fuse | 20 °C | 40 °C | 50 °C | 60 °C | 70 °C | 85 °C |
|---|---|---|---|---|---|---|
| Hold current | 0.50 A | 0.42 A | 0.39 A | 0.35 A | 0.31 A | 0.25 A |
| Carries 0.275 A worst case? | yes | yes | yes | yes | yes | no |

```
Margin at 50 C = 0.39 A / 0.275 A = 1.42
```

The fuse is fine up to 70 °C around it. Layout rule: keep F1 away from U2, the hottest part.

**Voltage drop**, worst case = a fuse that has tripped once and is measured at R1max
(maximum resistance one hour after a trip, page 1):

```
R1max = 0.70 ohm
drop  = 0.275 A x 0.70 ohm = 0.1925 V
```

Some documents write this as 0.19 V (and, before task 1.3a, the regulator input as 4.21 V). That rounding is
2.5 mV on the optimistic side; section 4.1 uses the exact value, and no margin changes.

A new fuse (Rmin 0.15 Ω) drops 0.04 V. Since task 1.3a, TP1 (VBUS) minus TP2 (+5V) measures F1 and U6 together (section 11.4).

**Interrupt rating**: Vmax 6 V > 5.25 V USB 2.0 maximum, and > 5.5 V, the most a USB-C source may supply (section 4.2).

## 4. Regulator U2: TLV1117LV33DCYR

Datasheet: TI SBVS160C (revised January 2023).

### 4.1 Dropout headroom at the lowest input

Redone in task 1.3a with the overvoltage switch U6 in the chain (section 11):

```
VBUS min (USB 2.0, low-power port)   4.40   V
- F1 drop (section 3)                0.1925 V
- U6 drop (section 11.4)             0.110  V
= U2 input                           4.0975 V
- output                             3.30   V
= headroom                           0.7975 V
Dropout, VOUT >= 3.3 V (6.5):        90 mV typ at 200 mA, 700 mV max at 1 A
0.7975 V > 0.70 V                    -> regulates with the worst-case part at full rated current
```

The margin is 97.5 mV against a dropout figure that is itself pessimistic: 700 mV is the maximum
at 1 A, and we draw 275 mA. The lowest +5V is now 4.10 V (was 4.21 V before task 1.3a).

### 4.2 Input voltage at the top

Recommended VIN max 5.5 V (6.3), absolute maximum 6 V (6.1).

| Source | VBUS max | Margin to U2's recommended 5.5 V |
|---|---|---|
| USB 2.0 port (spec) | 5.25 V | 0.25 V |
| USB-C source, vSafe5V (*unsure - verify in the USB Type-C spec, vSafe5V table*) | 5.50 V | 0 V |

With a USB-C charger at the very top of its range, U2's input sits exactly at its recommended
maximum, still 0.5 V under the absolute maximum. The fuse drop (0.04 V new) gives a little real
margin. Acceptable for a bench board; task 4.1 measures VBUS on the chargers actually used.

Above 5.5 V the overvoltage switch U6 takes over (task 1.3a, section 11): it opens somewhere
between 5.43 and 5.9 V, so U2 never sees more than 5.9 V steady, under its 6 V absolute maximum.
U3 alone could not do this: its breakdown starts at 6 V minimum (DS4260 Table 2), the same as
U2's limit, and it handles short ESD pulses only.

### 4.3 Output tolerance (REQ-15: 3.3 V ± 3 % = 3.20 to 3.40 V)

```
accuracy +-1.5 % (at IOUT = 10 mA), load regulation 35 mV max (0 to 1 A),
line regulation 5 mV max (6.5)
low : 3.30 V x 0.985 - 0.035 V - 0.005 V = 3.2105 V -> 3.210 V  >= 3.20 V
high: 3.30 V x 1.015 + 0.035 V + 0.005 V = 3.3895 V -> 3.390 V  <= 3.40 V
```

Both sides take every error at its full size. The accuracy is specified at 10 mA, so a load
change in either direction (down to 0 mA, or up to 275 mA) can move the output away from that
point; the datasheet does not say which way, so load regulation counts on both sides. The low
side is rounded down and the high side up: the safe direction for each. This is the one figure
for REQ-15; `component-selection.md` 2.4 points here.

Limit of this check: the ±1.5 % accuracy is specified at TA = 25 °C only (6.5, table conditions).
Over temperature TI gives no guaranteed figure, so 3.210-3.390 V holds at room temperature, not
everywhere. The real REQ-15 check is the TP3 measurement in task 4.1, done warm.

### 4.4 Dissipation (REQ-14)

Worst case: highest USB 2.0 voltage, full worst-case load from `component-selection.md` section 7
(275 mA, OLED on the 3.3 V rail), fuse drop ignored (overstates the heat: the safe direction).

Ambient 40 °C is *our own choice*: a warm lab or a closed case around the board, 15 °C above a
25 °C room, so the check keeps margin for a bench that is not air-conditioned.

```
P        = (VIN - VOUT) x I = (5.25 V - 3.30 V) x 0.275 A = 0.54 W
RthJA    = 62.9 C/W (6.4, DCY package, standard JEDEC test board)
rise     = 0.54 W x 62.9 C/W                               = 34 C
TJ       = 40 C ambient + 34 C                              = 74 C
TJ limit = 125 C (6.5, operating junction temperature max)
P limit at 40 C ambient = (125 - 40) C / 62.9 C/W          = 1.35 W
used     = 0.54 / 1.35                                     = 40 %
```

The 62.9 °C/W figure comes from a test board with large copper planes. On a small two-layer
board the real value can be higher. Even at 100 °C/W:

```
rise = 0.54 W x 100 C/W = 54 C  ->  TJ = 94 C < 125 C
```

With a USB-C source at 5.5 V (section 4.2, *verify*):

```
P    = (5.50 V - 3.30 V) x 0.275 A = 0.61 W
rise = 0.61 W x 62.9 C/W  = 38 C  ->  TJ = 78 C
rise = 0.61 W x 100 C/W   = 61 C  ->  TJ = 101 C < 125 C
```

Layout rule: give the tab (pin 4 TAB, internally OUT, on +3V3) a copper area of a few cm² on the top layer. If task 1.5
puts the OLED on 5 V instead, the load drops to 185 mA: P = 1.95 V × 0.185 A = 0.36 W.

### 4.5 Capacitors

| Ref | Net | Value | Dielectric / rating | Reason |
|---|---|---|---|---|
| C1 | +5V | 4.7 µF | X5R 16 V, 0805 | Bulk at the board input: holds +5V during load steps and cable ringing |
| C2 | +5V | 1 µF | X7R 16 V, 0805 | U2 input capacitor, next to pin 3. Not needed for stability; TI recommends 0.1 to 1 µF as good practice (8.2.2.1) |
| C3 | +3V3 | 10 µF | X5R 10 V, 0805 | U2 output. Stability needs ≥ 1 µF ceramic, with > 0.5 µF effective after DC bias (8.2.2.1). 10 µF also supplies load steps (CAN dominant, RS-485 transmit) |
| C4 | +3V3 | 100 nF | X7R 10 V, 0805 | High-frequency decoupling at the U2 output |

DC bias: a ceramic capacitor loses capacitance as DC voltage rises. A 10 µF 10 V 0805 X5R at
3.3 V typically keeps around half its value, still far above 0.5 µF. *Check the chosen part's
DC-bias curve in task 1.7.* The ratings meet the 1.5x derating rule: 16 V ≥ 1.5 × 5.25 V = 7.9 V,
and 10 V ≥ 1.5 × 3.3 V = 5 V.

## 5. Capacitance on VBUS (REQ-12: ≤ 10 µF)

The fuse adds only 0.15 Ω, so it does not limit the plug-in current spike. Since task 1.3a, C5
sits directly on the input (VBUS_FUSED). C1 and C2 sit behind U6, which switches on typically 4 ms (at most 15 ms) after
plug-in through an internal soft start (NCP360/D Figure 2), so they arguably no longer count. We
count them anyway (the strict reading):

```
nominal              C5 + C1 + C2 = 1.0 + 4.7 + 1.0 uF = 6.7 uF
+20 % tolerance      6.7 uF x 1.2                      = 8.04 uF  <= 10 uF  -> met
remaining budget     10 - 8.04                         = 1.96 uF
input only           C5 x 1.2                          = 1.2 uF
```

The C1 sizing below was done in task 1.3, before C5 existed; with C5 the 6.8 µF option would no
longer fit ((1.0 + 6.8 + 1.0) uF x 1.2 = 10.56 uF), which confirms the 4.7 µF choice.

The +20 % is *our own choice*: ±20 % (M) and ±10 % (K) are the usual tolerances for X5R/X7R
ceramics, and taking the wider one covers whichever part task 1.7 picks.

Why C1 is 4.7 µF (*our own choice*):

```
C1 = 10 uF   (10 + 1.0) uF x 1.2 = 13.2 uF  > 10 uF  -> breaks REQ-12
C1 = 6.8 uF  (6.8 + 1.0) uF x 1.2 = 9.36 uF <= 10 uF -> fits, 0.64 uF left
C1 = 4.7 uF  (4.7 + 1.0) uF x 1.2 = 6.84 uF <= 10 uF -> fits, 3.16 uF left
```

6.8 µF would fit, but leaves almost no budget, and task 1.5 may still put the OLED module, with
its own capacitors, on +5V. 4.7 µF also sits in the short value series (1, 2.2, 4.7, 10 µF) that
ceramic capacitors are most widely stocked in.

Two notes for later tasks:

- An OLED module fed from +5V would bring its own capacitors onto this net (task 1.5).
- The capacitors behind U2 (C3, C4 and the MCU decoupling) are charged at plug-in too, through
  U2's current limit (≥ 1.1 A, 6.5) for about the 100 µs start-up time. Whether the USB 2.0
  inrush test counts this is *unsure: verify in USB 2.0 section 7.2.4.1*. It is measured in
  bring-up by recording VBUS current at plug-in.

## 6. USB ESD: U3 USBLC6-2SC6

Datasheet: ST DS4260 Rev 7.

| Item | Value | Our condition |
|---|---|---|
| VBUS stand-off (leakage spec at VRM) | 5.25 V | +5V ≤ 5.25 V from a USB 2.0 port; up to 5.5 V from a USB-C source (section 4.2): above VRM the leakage is not guaranteed, but still below the 6 V breakdown, so the clamp does not conduct |
| VBUS to GND breakdown | 6 V min at 1 mA | Starts conducting above 6 V |
| I/O to GND capacitance | 3.5 pF max | Fine for USB full speed (12 Mbit/s) |

- **D+/D−** run through the two channels: the connector side on pins 1 and 3, the MCU side on
  pins 6 and 4. Both sides carry the same net name (USB_DM, USB_DP), so the connection does not
  depend on the chip's internal link between its two I/O1 pins (and its two I/O2 pins).
- **VBUS pin on +5V, behind F1 and U6.** U3 is an ESD clamp, not overvoltage protection, and
  DS4260 gives no continuous-current rating for it. Since task 1.3a a steady overvoltage is
  stopped by U6 before it reaches +5V (section 11), so U3 only sees short ESD pulses there.
- Layout (datasheet section 2.3): U3 as close as possible to J1, with short tracks to the data
  lines, to +5V and to the GND plane.

### 6.1 ESD on the +5V rail (protects U2)

U3 pin 5 sits on +5V, in parallel with U2's input and C1/C2 (no part between them). An ESD pulse
entering through J1's VBUS pins passes F1 and is shared between U3's clamp and the capacitors.

Charge of an IEC 61000-4-2 pulse (human-body model: 150 pF, 330 Ω), spread onto C1 + C2:

| Pulse | Charge Q = 150 pF × V | ΔV on 5.7 µF (nominal) | +5V peak from 5.25 V | ΔV on 3 µF (DC-bias estimate) | Peak |
|---|---|---|---|---|---|
| 8 kV contact (level 4) | 1.2 µC | 0.21 V | 5.46 V | 0.40 V | 5.65 V |
| 15 kV air | 2.25 µC | 0.39 V | 5.64 V | 0.75 V | 6.00 V |

- Nominal case: below U2's 6 V absolute maximum (TI SBVS160C 6.1) in both pulses.
- The 3 µF column is an estimate for C1's DC-bias loss at 5 V (about half of 4.7 µF); replace it
  with the chosen part's curve in task 1.7. In the 15 kV case the rail reaches U3's 6 V breakdown,
  where U3 pin 5 starts to conduct.
- The calculation assumes the charge spreads instantly. The first nanoseconds pass through track
  and capacitor inductance; U3 catches that edge. Layout: C1, C2 and U3 pin 5 close together, short
  GND connections (task 1.8).
- Since task 1.3a the pulse first meets C5 and U6's input (NCP360 rated IEC 61000-4-2 level 4,
  8 kV contact / 15 kV air, with ≥ 1 µF on IN), then passes U6's closed switch onto +5V. C5 adds
  1 µF to the charge-spreading capacitance, so the table above stays a worst case.
- A steady overvoltage is a different fault: F1 reacts to current, not voltage, so a 9 V supply
  with the normal 0.28 A load does not trip it. U6 handles it (section 11).

## 7. USB data lines

D+ goes to PA12 and D− to PA11 directly. The STM32G474 has the USB full-speed transceiver and
the switchable 1.5 kΩ D+ pull-up built in (RM0440, USB chapter, `USB_BCDR.DPPU`). No series
resistors and no external pull-up.

## 8. Power LED: LED1 + R3

```
I = (3.3 V - Vf) / R = (3.3 V - 2.0 V) / 680 ohm = 1.9 mA
P(R3) = (1.9 mA)^2 x 680 ohm = 2.5 mW
```

The LED is on +3V3 (REQ-17), so it lights only when U2 works. AlInGaP red, Vf about 2.0 V: the
same rule as the other LEDs (`component-selection.md` 6.2).

## 9. Test points on this sheet

| Ref | Net | Use |
|---|---|---|
| TP1 | VBUS | Input voltage; TP1 − TP2 = F1 + U6 drop |
| TP2 | +5V | Regulator input (U6 output) |
| TP3 | +3V3 | Rail voltage and ripple (REQ-15) |
| TP4 | GND | Probe ground |

These cover the GND, 5 V and 3.3 V entries of REQ-16. The signal test points are on the
interface sheet.

## 10. Bring-up measurements

| Measurement | Expected | Limit |
|---|---|---|
| TP3 at no load and at full load | 3.30 V | 3.20 to 3.40 V (REQ-15) |
| TP1 − TP2 at full load | 0.07 to 0.30 V (F1 + U6) | ≤ 0.31 V (0.3025 V worst case, rounded up) |
| VBUS on each charger and PC port used | 4.75 to 5.25 V | < 5.43 V, or U6 may trip (D-43) |
| TP2 after plug-in, scope on TP1 and TP2 | +5V follows typically 4 ms, at most 15 ms, after VBUS | U6 start-up delay (section 11.6) |
| U2 tab temperature at full load | below 80 °C | TJ ≤ 125 °C |
| VBUS current, worst case | ≤ 275 mA | 300 mA (REQ-11) |
| VBUS current spike at plug-in | record | see section 5 |

## 11. Overvoltage switch U6: onsemi NCP360SNT1G (task 1.3a, D-43)

Datasheet: onsemi NCP360/D Rev. 11, April 2025 (`docs/datasheets/onsemi-NCP360-D.pdf`).

U6 sits in series between F1 and +5V. Inside: a PMOS transistor used as an on/off switch, and
comparators for an upper (OVLO) and a lower (UVLO) input threshold. Between the two, the switch
is closed; outside, it is open.

```
input:   0 V ....... ~3 V ..................... OVLO ........ 20 V
switch:  open        |------- closed ----------|   open
                     UVLO                      OVLO
              (2.85-3.15 V)              (5.43-5.9 V)
```

Each chip has one OVLO somewhere between the min and max values (manufacturing spread). The
protection side is checked with the highest chip, the false-trip side with the lowest.

### 11.1 Why a series switch and not a TVS

```
highest legal input (USB-C vSafe5V, verify in the Type-C spec)   5.5 V
U2 absolute maximum (TI SBVS160C 6.1), U3 breakdown (DS4260)      6.0 V
window                                                            0.5 V
```

A 5 V TVS diode (e.g. SMBJ5.0A) has a 5 V standoff, starts to break down at about 6.4 V and clamps
at about 9 V at full surge current: entirely above the 6.0 V limit. Clamping a steady supply would
also mean absorbing its whole current. A series switch does not absorb anything: it just opens.

### 11.2 Variant choice and the top threshold (Electrical Characteristics, page 5)

| Variant | OVLO min | OVLO max | Max < 6.0 V? | Status (page 11) |
|---|---|---|---|---|
| NCP360**SN**T1G | 5.43 V | 5.90 V | yes | Active |
| NCP360SNAET1G | 6.00 V | 6.50 V | no | Active |
| NCP360SNAF / SNAI | 6.75 / 7.0 V | 7.4 V | no | Discontinued |

```
OVLO max                        5.90 V
U2 absolute max, U3 breakdown   6.00 V
margin                          0.10 V
```

OVLO hysteresis 50 / 100 / 125 mV (page 5): after a trip, the switch closes again only once the
input is that much below the chip's OVLO.

### 11.3 The bottom threshold: false trips (D-43)

```
OVLO min                              5.43 V
USB 2.0 port max                      5.25 V   -> 0.18 V margin, never trips
USB-C source max (vSafe5V, verify)    5.50 V   -> 0.07 V ABOVE OVLO min
```

A USB-C charger at 5.43-5.5 V can trip a chip whose OVLO sits at the bottom of its spread. The
result is harmless: the board does not start (LED1 off). Chargers usually sit at 5.0-5.2 V; task
4.1 measures VBUS on the supplies actually used. It is the price of the 6.0 V limit: no variant has
OVLO min above 5.5 V and OVLO max below 6.0 V.

### 11.4 Voltage drop (page 5, "Vin versus Vout Dropout")

The datasheet gives the drop at 5 V input and 500 mA, over -40 to +85 C: 105 mV typ, 200 mV max.

```
RDS(on) max = 200 mV / 500 mA = 0.40 ohm
RDS(on) typ = 105 mV / 500 mA = 0.21 ohm
drop at 275 mA, worst case = 0.275 A x 0.40 ohm = 0.110 V
drop at 275 mA, typical    = 0.275 A x 0.21 ohm = 0.058 V
TP1 - TP2 (F1 + U6), worst case = 0.1925 V + 0.110 V = 0.3025 V
TP1 - TP2, new fuse, typical U6 = 0.04 V + 0.058 V   = 0.10 V
```

The dropout headroom with this drop is in section 4.1: 0.7975 V > 0.70 V.

### 11.5 Heat and current (Maximum Ratings, page 4; PCB notes, page 9)

```
P     = I^2 x RDS(on) = (0.275 A)^2 x 0.40 ohm = 0.030 W
RthJA = 305 C/W   (TSOP-5, minimum PCB copper: the worst case)
rise  = 0.030 W x 305 C/W = 9.2 C
TJ    = 40 C ambient + 9.2 C = 49 C   < 150 C (TJ max, page 4)
current: 275 mA < 500 mA DC allowed at 305 C/W (page 9), < 600 mA max   -> margin 1.8
```

A short on +5V is the one case above 600 mA: F1 trips for sure only at 1 A, so between 0.6 and
1 A U6 runs above its rating until F1 trips. U6's thermal shutdown at 150 C (page 5) limits it;
the datasheet shows a direct output short in Figure 15. Recorded as a limit, not a design error.

### 11.6 Timing (page 5, Figures 3 and 4)

| Event | Time | What it means here |
|---|---|---|
| Start-up delay (input valid -> output on) | 4 ms typ, 15 ms max | +5V appears typically 4 ms, at most 15 ms, after plug-in (no minimum given). A 9-20 V supply plugged in keeps the input above OVLO, so the switch never closes |
| Turn-off (input > OVLO -> output < 0.3 V) | 0.8 us typ, 1.5 us max | Reaction to a supply that is running and then rises |

**The one gap: a running supply that jumps up.** With the switch closed, the input has to charge
C1 + C2 through the switch, so +5V lags behind the input (RC low-pass filter). For this check a
**low** resistance and a **small** capacitance are the worst case, because they filter less:

| Value | Worst case for this check | Why |
|---|---|---|
| RDS(on) | 0.19 ohm (cold, about -40 C, read from Figure 16 on page 8; the datasheet gives no minimum; 0.21 ohm typical at 25 C) | Less R = +5V follows the input faster |
| C1 + C2 | 3.0 uF (C1 about half of 4.7 uF after DC-bias loss at 5 V, the same estimate as section 6.1; C2 about 1 uF) | Less C = same |

```
tau, worst case     = 0.19 ohm x 3.0 uF = 0.57 us   (well below the 1.5 us turn-off time)
corner              = 1 / (2 x pi x 0.57 us) = ~280 kHz
tau, max R, nominal = 0.40 ohm x 5.7 uF = 2.3 us    (for comparison)
```

+5V rise for a ramp of slope s into the RC: dV = s x (t - tau x (1 - e^(-t/tau))), where t is the
time from the start of the rise until the switch is open (time to reach OVLO 5.9 V, plus 1.5 us).

| Supply rise (start level) | +5V peak, worst case (0.19 ohm, 3.0 uF) | +5V peak, 0.40 ohm, 5.7 uF |
|---|---|---|
| ~0.03 V/us, USB-PD voltage change (*unsure: verify vSrcSlewPos in the USB PD spec*), from 5.85 V | 5.93 V | 5.89 V |
| 1 V/us from a normal 5.0 V | 6.84 V | 5.92 V |
| 1 V/us from 5.85 V | 6.87 V | 6.28 V |

The limit, found by solving the same formula for a 6.0 V peak at worst case: 0.1075 V/us from
5.0 V, 0.1055 V/us from 5.85 V, rounded **down** to **about 0.1 V/us** (down is the safe direction
for a limit). A rise slower than that stays under 6.0 V from any starting level. A USB-PD voltage
change, if 0.03 V/us is right, is about 3 times slower.

So: a supply that steps up by about 1 V/us or faster, **from any normal level**, can put up to
about 0.9 V over 6.0 V on +5V for about a microsecond before U6 opens. F1's resistance and the
cable inductance slow the rise further (not counted). U3 starts clamping at 6.0 V, which is its
job for short pulses. U2's 6.0 V is an absolute maximum for steady voltage; the datasheet does
not promise survival of a 1 us excursion, nor rule it out. Accepted as the remaining risk for a
bench board (D-43).

### 11.7 Pins and the input capacitor (pin table, page 2; application notes, page 9)

| Pin | Name | Net | Why |
|---|---|---|---|
| 1 | IN | VBUS_FUSED | After F1 |
| 2 | GND | GND | 25-85 uA supply current only |
| 3 | EN | GND | High = output off; GND = always on. An MCU pin would be pointless: the MCU is unpowered whenever U6 is off |
| 4 | FLAG | no-connect | Open drain, low on a fault. Nothing can read it on a fault (+3V3 gone). Not used for an LED: FLAG is rated 7 V max (page 4), an LED pulled up to a 12-20 V input would exceed it before FLAG pulls low (2 us max, page 5) |
| 5 | OUT | +5V | Protected output |

```
C5 = 1 uF X7R 0805, 25 V
required: >= 1 uF low-ESR ceramic between IN and GND (page 2); also part of the ESD rating (page 1)
25 V >= 20 V        highest input on a fault (IN abs max 21 V)
25 V >= 1.5 x 5.25 V = 7.9 V   (our derating rule in normal operation)
output: >= 1 uF required (page 2) -> C2 (1 uF) and C1 (4.7 uF) on +5V already meet it
```

onsemi's own application circuit uses 1 uF 25 V X5R on both sides (Figure 1).

Layout (task 1.8): C5 next to U6 pin 1 with a short GND return; U6 between F1 and C1/C2 on the
input path. Heat is negligible (11.5), so no copper area is needed for U6.
