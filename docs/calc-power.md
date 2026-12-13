# Power and USB calculations, rev A

Numbers behind the power sheet `hardware/power.kicad_sch` ("Power & USB"). Part choices and
the power budget are in `component-selection.md` (sections 2 and 7). This file covers the values
the schematic adds and the checks against the requirements.

## 1. Power path

```
USB-C J1 --VBUS--> F1 polyfuse --+5V--> C1, C2 --> U2 TLV1117LV33 --+3V3--> C3, C4, LED1, rest of board
   |                               |
   CC1/CC2: R1, R2 (5.1 k to GND)  U3 USBLC6-2 VBUS pin (clamp reference)
   D+/D-  ------------------------ U3 I/O pins --> USB_DP / USB_DM to the MCU (PA12 / PA11)
```

| Net | What it is | Fed by |
|---|---|---|
| VBUS | Raw 5 V from the plug, before the fuse | USB host or charger |
| +5V | 5 V after the polyfuse | F1 |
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

The other documents write this as 0.19 V (and the regulator input as 4.21 V). That rounding is
2.5 mV on the optimistic side; section 4.1 uses the exact value, and no margin changes.

A new fuse (Rmin 0.15 Ω) drops 0.04 V. TP1 (VBUS) minus TP2 (+5V) measures the real drop.

**Interrupt rating**: Vmax 6 V > 5.25 V USB 2.0 maximum, and > 5.5 V, the most a USB-C source may supply (section 4.2).

## 4. Regulator U2: TLV1117LV33DCYR

Datasheet: TI SBVS160C (revised January 2023).

### 4.1 Dropout headroom at the lowest input

```
VBUS min (USB 2.0, low-power port)   4.40 V
- F1 drop (section 3)                0.1925 V
= U2 input                           4.2075 V
- output                             3.30 V
= headroom                           0.9075 V
Dropout, VOUT >= 3.3 V (6.5):        90 mV typ at 200 mA, 700 mV max at 1 A
0.9075 V > 0.70 V                    -> regulates with the worst-case part at full rated current
```

### 4.2 Input voltage at the top

Recommended VIN max 5.5 V (6.3), absolute maximum 6 V (6.1).

| Source | VBUS max | Margin to U2's recommended 5.5 V |
|---|---|---|
| USB 2.0 port (spec) | 5.25 V | 0.25 V |
| USB-C source, vSafe5V (*unsure - verify in the USB Type-C spec, vSafe5V table*) | 5.50 V | 0 V |

With a USB-C charger at the very top of its range, U2's input sits exactly at its recommended
maximum, still 0.5 V under the absolute maximum. The fuse drop (0.04 V new) gives a little real
margin. Acceptable for a bench board; task 4.1 measures VBUS on the chargers actually used.

Above 5.5 V nothing on the board protects U2. U3 handles short ESD pulses only: its breakdown
starts at 6 V minimum (DS4260 Table 2), which is the same as U2's 6 V absolute maximum, so U3
cannot hold U2 below that limit. A supply that stays above about 6 V may damage U2 and U3; F1
only limits the current once it trips (1 A, after seconds), so nothing burns up. Real
overvoltage protection would need an extra circuit, left out for rev A (bench board).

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

The fuse adds only 0.15 Ω, so it does not limit the plug-in current spike. Everything on VBUS
and +5V counts.

```
nominal              C1 + C2 = 4.7 uF + 1.0 uF = 5.7 uF
+20 % tolerance      5.7 uF x 1.2              = 6.84 uF  <= 10 uF  -> met
remaining budget     10 - 6.84                 = 3.16 uF
```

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
- **VBUS pin on +5V, after the fuse.** U3 is an ESD clamp, not overvoltage protection. If a
  faulty supply holds VBUS above about 6 V, the clamp conducts continuously; behind the fuse,
  F1 limits that current and trips (1 A, after seconds), so nothing burns up. In front of the
  fuse, nothing would limit it. U2 and U3 may still be damaged before F1 trips: U3's 6 V
  breakdown equals U2's 6 V absolute maximum (section 4.2). DS4260 gives no continuous-current
  rating for U3.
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
- A steady overvoltage is a different fault: F1 reacts to current, not voltage, so a 9 V supply
  with the normal 0.28 A load does not trip it (section 4.2).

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
| TP1 | VBUS | Input voltage; TP1 − TP2 = fuse drop |
| TP2 | +5V | Regulator input |
| TP3 | +3V3 | Rail voltage and ripple (REQ-15) |
| TP4 | GND | Probe ground |

These cover the GND, 5 V and 3.3 V entries of REQ-16. The signal test points are on the
interface sheet.

## 10. Bring-up measurements

| Measurement | Expected | Limit |
|---|---|---|
| TP3 at no load and at full load | 3.30 V | 3.20 to 3.40 V (REQ-15) |
| TP1 − TP2 at full load | 0.04 to 0.19 V | ≤ 0.20 V (0.1925 V worst case, rounded up) |
| U2 tab temperature at full load | below 80 °C | TJ ≤ 125 °C |
| VBUS current, worst case | ≤ 275 mA | 300 mA (REQ-11) |
| VBUS current spike at plug-in | record | see section 5 |
