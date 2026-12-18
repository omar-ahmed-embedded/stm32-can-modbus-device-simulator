# Component selection, rev A (BOM v0)

Why each part was chosen and what was rejected. The part list itself is `hardware/bom-v0.csv`.
Stock and prices are from DigiKey on **2026-12-06**.

## 1. Rules

| Rule | Reason |
|---|---|
| Every part hand-solderable: SOIC, SOT-23, SOT-223, LQFP, HC-49 SMD, 0805 passives, THT connectors. No QFN, BGA, 0402 or bottom-pad-only parts. | Omar solders the whole board (D-27). |
| Sourced from DigiKey, in stock, status Active. | One distributor, one order (D-26). Only exception: the MCU comes from Bürklin (D-32). |
| Recommended operating conditions met at the worst USB voltage (4.40 V at the connector). Absolute maximum ratings never approached in normal use. | Absolute max is a damage limit, not a working range. |
| Voltage and current ratings derated by at least 1.5x where the part has a rating to derate. | Margin for estimate errors and temperature. |
| A pin-compatible alternative is listed for every IC where one exists. | Stock changes between this task and the order. |

## 2. Power path

### 2.1 USB-C receptacle: GCT USB4085-GF-A

- **Needs:** USB 2.0 data (D+/D−) for the shell, CC1/CC2 for the 5.1 kΩ pull-downs (REQ-10), hand-solderable.
- **Choice:** USB4085, a 16-pin USB 2.0 Type-C receptacle with through-hole ("DIP") pins, top mount. It carries D+/D− on both sides (A6/A7, B6/B7), CC1/CC2, SBU1/SBU2. Ratings: 0.25 A per signal pin, 5 A total for VBUS. Source: GCT USB4085 spec, sheet 1.
- **Rejected:** SMD 16-pin receptacles (0.5 mm-pitch pads under the body, hard to solder and inspect by hand); 6-pin power-only Type-C parts (no D+/D−).

### 2.2 Polyfuse: Littelfuse 1206L050YR

Values from the DigiKey parameter table for F2112CT-ND (2026-12-06):

| Parameter | Value | Meaning |
|---|---|---|
| Ihold | 0.5 A | Highest current it carries without tripping |
| Itrip | 1 A | Current at which it is sure to trip |
| Vmax | 6 V | Highest voltage it can interrupt |
| Rmin | 0.15 Ω | Lowest resistance of a new part |
| R1max | 0.70 Ω | Highest resistance one hour after a trip: after tripping, a polyfuse does not fully return to its new value |

- **Hold current.** Worst-case board current is 275 mA (section 7). Hold current falls with temperature, to roughly 80 % at 50 °C, so the hold needed is 0.275 A / 0.8 = 0.34 A. 0.5 A is the first standard value comfortably above that. Checked in task 1.3 against the Littelfuse 1206L "Temperature Rerating" table: 0.39 A at 50 °C (78 %), 0.31 A at 70 °C, both above 0.275 A (`calc-power.md` section 3).
- **Voltage drop.** Worst case is a fuse that has tripped once, at R1max: 0.275 A × 0.70 Ω = 0.19 V. Section 2.4 uses this figure.
- **Vmax 6 V** is above the 5.25 V USB maximum, so the fuse can interrupt a short on VBUS.

### 2.3 USB ESD: ST USBLC6-2SC6

- Two low-capacitance lines for D+/D− plus a clamp on VBUS, SOT-23-6. The standard part for USB 2.0. 125,711 in stock.

### 2.4 3.3 V regulator: TI TLV1117LV33DCYR (preferred part out of stock)

The first choice was Diodes AP7361C-33E-13. DigiKey shows **0 in stock**, so the backup Omar named is used. Values from the TLV1117LV datasheet (TI, sections 6.1 to 6.5):

| Parameter | Value | Our condition | OK? |
|---|---|---|---|
| Recommended VIN | 2 to 5.5 V | 4.10 to 5.25 V (USB 2.0); up to 5.5 V from a USB-C charger | Yes. Only 0.25 V margin at the top from a USB 2.0 port, 0 V from a 5.5 V USB-C charger. |
| Absolute max VIN | 6 V | never above 5.9 V steady: the overvoltage switch U6 opens above that (section 2.5, task 1.3a) | Yes |
| Dropout, VOUT ≥ 3.3 V, 200 mA | 90 mV typ | allowed 0.7975 V (see below) | Yes, even against the 700 mV max quoted at 1 A |
| Output accuracy | ±1.5 % | | |
| Load regulation, 0 to 1 A | 35 mV max | | |
| Quiescent current | 100 µA max | | |
| Capacitors | stable with ceramic, 0 Ω ESR; characterised with 1 µF out | | |
| RθJA, SOT-223 (DCY) | 62.9 °C/W | | |

Dropout headroom at the lowest input:

```
VBUS min (USB 2.0, low-power port)  4.40   V
- polyfuse drop (R1max, 2.2)        0.1925 V   (0.275 A x 0.70 ohm)
- U6 overvoltage switch (2.5)       0.110  V   (0.275 A x 0.40 ohm, added in task 1.3a)
= LDO input                         4.0975 V
- output                            3.30   V
= headroom                          0.7975 V   >  0.70 V (max dropout at 1 A)  -> regulates
```

Since the CAN transceiver moved to 3.3 V (section 4.1, D-33), the LDO is the only part fed from VBUS (apart from the OLED if task 1.5 puts it on 5 V, which accepts down to 3 V). So the low end of the USB range only has to satisfy this one sum.

Output tolerance (REQ-15, ±3 % = 3.20 to 3.40 V):

```
3.30 V x (1 - 0.015) - 0.035 V - 0.005 V = 3.210 V   >= 3.20 V
3.30 V x (1 + 0.015) + 0.035 V + 0.005 V = 3.390 V   <= 3.40 V   -> inside, on paper
```

Updated in task 1.3 to add line regulation (5 mV) on both sides. The full check, with sources, is in `calc-power.md` 4.3.

Heat, at the highest input and worst-case 3.3 V load (275 mA, section 7, with the OLED on the 3.3 V rail). The fuse drop is ignored here, which overstates the heat slightly: the safe direction.

```
P    = (5.25 V - 3.30 V) x 0.275 A = 0.54 W
rise = 0.54 W x 62.9 C/W           = 34 C   -> 59 C junction at 25 C room
```

The full check, done in task 1.3 at 40 °C ambient (74 °C junction) and with the 5.5 V USB-C case (78 °C), is in `calc-power.md` 4.4.

If the OLED is fed from 5 V instead (decided in task 1.5, section 6), its 90 mA bypasses the LDO: load 185 mA, P = 1.95 V x 0.185 A = 0.36 W, rise 23 °C.

- **Rejected:** AMS1117-3.3 (about 1 V dropout: no headroom at 4.10 V input (4.21 V before task 1.3a), and needs an ESR-tolerant output capacitor); SOT-23-5 LDOs such as AP2112K (about 250 °C/W: 0.54 W gives a 135 °C rise).
- **Note for task 1.3:** SOT-223 regulators do not all share one pin order. If the AP7361C is swapped back in, check its pinout against the TLV1117LV footprint first.

### 2.5 Overvoltage switch: onsemi NCP360SNT1G (task 1.3a, D-43)

- **Needs:** keep a steady overvoltage (a faulty 9–20 V supply) away from U2 (6.0 V absolute maximum) and U3 (6.0 V breakdown). The polyfuse only reacts to current, and a TVS can't work in the 0.5 V window between the 5.5 V USB-C maximum and 6.0 V. Series switch, leaded package, in stock.
- **Choice:** NCP360SNT1G, TSOP-5 (case 483: 3.0 × 1.5 mm, 0.95 mm pitch, same size as SOT-23-5). Internal PMOS switch, OVLO and UVLO comparators, soft start, thermal shutdown. Values from onsemi NCP360/D Rev. 11 (April 2025):

| Parameter | Value (source) | Our condition | OK? |
|---|---|---|---|
| OVLO, SN variant | 5.43 / 5.675 / 5.9 V min/typ/max (Electrical Characteristics, p. 5) | max must be < 6.0 V (U2, U3) | Yes, 0.10 V margin |
| OVLO min vs USB | 5.43 V | USB 2.0 max 5.25 V; USB-C max 5.5 V | USB 2.0 yes; a USB-C charger at 5.43–5.5 V can trip a low chip (D-43) |
| UVLO | 2.85 / 3.0 / 3.15 V (p. 5) | lowest input 4.40 V | Yes |
| IN maximum | 21 V absolute, protects up to 20 V (p. 1, p. 4) | 9–20 V faults | Yes |
| Drop | 105 mV typ, 200 mV max at 500 mA (p. 5) → 0.40 Ω max | 0.275 A × 0.40 Ω = 0.11 V | Yes, headroom 0.7975 V (2.4) |
| Current | 600 mA max; 500 mA DC at 305 °C/W (p. 4, p. 9) | 275 mA | Yes, margin 1.8 |
| RθJA, TSOP-5 | 305 °C/W, minimum copper (p. 4) | 0.030 W → 9 °C rise | Yes |
| Turn-off time | 1.5 µs max (p. 5) | | |
| Start-up delay | 4 / 15 ms typ/max (p. 5) | board starts typically 4 ms, at most 15 ms, after plug-in | Yes |
| EN | high = output off, 170 nA leakage (p. 2, p. 9) | tied to GND | |
| FLAG | open drain, 7 V max (p. 4) | not used, no-connect | |
| Input capacitor | 1 µF low-ESR ceramic required (p. 2) | C5, 1 µF 25 V X7R | |

- **Stock:** DigiKey NCP360SNT1GOSCT-ND, 41,918 in stock, €1.29 at qty 1, Active, 2026-12-14 (read from a DigiKey search-page summary; confirm on the live page in task 1.7).
- **Rejected:** NCP360SNAET1G (OVLO max 6.5 V, above 6.0 V); NCP360SNAF/SNAI (discontinued, OVLO 7 V); NCP360MU (UDFN, not hand-solderable); a 5 V TVS diode (clamps at about 9 V, burns up on a steady fault).

## 3. MCU core

### 3.1 MCU: STM32G474RET6 (D-01) — out of stock at DigiKey, bought from Bürklin (D-32)

DigiKey on 2026-12-06: **0 in stock, 52-week manufacturer lead time, no restock date.** The variants that would fit the same footprint are also at 0: STM32G474RET3, RCT6, RBT6. Mouser and Newark did not answer the automated check; LCSC returned no listing. Omar's decision (D-32): the MCU is bought from **Bürklin**, article number **51S2440** (https://www.buerklin.com/en/p/stmicroelectronics/microcontrollers/stm32g474ret6/51S2440/). It is the same part, so the footprint, pinout and every datasheet value below stay as they are. Bürklin stock and price are **not recorded by the automated check**: their site refuses automated requests (HTTP 403). Omar checks them by hand and writes them into the BOM; check again when ordering (task 1.7).

Datasheet values used in this task (DS12288 Rev 6):

| Value | Figure | Where |
|---|---|---|
| HSE crystal range | 4 to 48 MHz | HSE oscillator characteristics, p. 117 |
| Gm_crit_max (HSE) | 1.5 mA/V | same table, p. 117 |
| PLL input | 2.66 to 16 MHz | Table 46, p. 123 |
| VCO output (Range 1) | 96 to 344 MHz | Table 46, p. 123 |
| PLL Q and R outputs | up to 170 MHz in Range 1 boost mode | Table 46, p. 123 |
| Run current, 170 MHz, all peripherals disabled | 35 mA max at 55 °C (31 mA at 25 °C) | Table 21, p. 90 |
| FDCAN peripheral current | 22.2 µA/MHz | Table 35, p. 109 |

No separate FDCAN kernel-clock limit was found in the datasheet. The PLL Q output limit (170 MHz) is the practical one.

### 3.2 Crystal: Jauch J49SMH-A-G-G-K-8M0 (8 MHz, D-28)

- 8 MHz, load capacitance 12 pF, HC-49/US SMD (11.7 × 4.8 mm, two long pads: easy by hand). 5,340 in stock.
- Values from the Jauch J49SMH datasheet: shunt capacitance C0 < 5 pF; ESR max 35 Ω at 8 MHz (DigiKey lists 50 Ω; the higher figure is used below, the safe direction); tolerance ±30 ppm at 25 °C; stability ±30 ppm over −40 to +85 °C; aging ±5 ppm in the first year; drive level 500 µW max (100 µW recommended).

**Start-up check (ST AN2867 Rev 25, section 3.4).** The rule depends on what the STM32 datasheet gives. The G474 datasheet gives **Gm_crit_max = 1.5 mA/V**, so the rule is simply: the crystal's critical transconductance gm_crit must be **below Gm_crit_max**. AN2867: "If Gm_crit_max is specified instead, make sure that gmcrit for the oscillation loop is smaller than the specified Gm_crit_max value." The "gain margin ≥ 5" test is the *other* procedure, for datasheets that give the oscillator's gm; the factor 5 is already built into Gm_crit_max (AN2867: Gm_crit_max = gm / 5), so applying it again would count the margin twice.

```
gm_crit = 4 x ESR x (2 pi F)^2 x (C0 + CL)^2
        = 4 x 50 ohm x (2 pi x 8 MHz)^2 x (5 pF + 12 pF)^2
        = 200 x 2.527e15 /s^2 x 2.89e-22 F^2
        = 1.46e-4 A/V = 0.15 mA/V
check:  0.15 mA/V < 1.5 mA/V  -> passes (10x below the limit)
```

- **Frequency error** (REQ-24): tolerance + stability + one year of aging = 30 + 30 + 5 = 65 ppm = 0.0065 %, far inside the 0.49 % CAN limit.
- **Alternative: ECS-80-18-5PX-TR** (CSM-7X datasheet: CL 18 pF, C0 7 pF max, ESR 60 Ω max for 7 to 8.999 MHz, operating range −10 to +70 °C, stability ±50 ppm):

```
gm_crit = 4 x 60 ohm x 2.527e15 /s^2 x (7 pF + 18 pF)^2 = 3.8e-4 A/V = 0.38 mA/V  < 1.5 mA/V -> passes
frequency error = 30 + 50 + 5 ppm = 85 ppm = 0.0085 %
```

  It is a valid substitute. If it is used, the load capacitors (task 1.4) must be recalculated for CL = 18 pF.
- **Rejected:** 3.2 × 2.5 mm four-pad crystals (pads under the body, hot air only).

### 3.3 Debug connector: 2×10 2.54 mm box header, for ST-LINK/V2-ISOL (D-29)

- The ST-LINK/V2-ISOL comes with the standard ARM 20-pin JTAG cable, so the board gets the matching shrouded 2×10 header. Shrouded means the plug only fits one way round.
- Pinout from ST UM1075 Rev 10, Table 4 (ST-LINK/V2) and Table 5 (ST-LINK/V2-ISOL), SWD column. The board side is chosen so it is safe with both probes:

| Pin | ST-LINK/V2 | ST-LINK/V2-ISOL | Board connects |
|---|---|---|---|
| 1, 2 | VAPP (target VCC) | VAPP (target VCC) | 3.3 V |
| 3, 5 | TRST, TDI: "GND for noise reduction" in SWD mode | same | GND |
| 4, 6, 8, 16 | GND | Not connected (pin 16 is missing on the ISOL connector) | GND |
| 12, 18, 20 | GND | GND | GND |
| 10, 14 | GND | Used by SWIM (STM8 interface), Table 5 note 5 | **Not connected** |
| 7 | SWDIO | SWDIO | SWDIO (PA13) |
| 9 | SWCLK | SWCLK | SWCLK (PA14) |
| 13 | SWO | SWO | SWO (PB3) |
| 15 | NRST | NRST | NRST |
| 11, 17 | Not connected | Not connected | Not connected |
| 19 | VDD 3.3 V *output* from the probe | Not connected | **Not connected** (never feed the board from the probe) |

- **Why pin 2 is not GND:** on both probes pins 1 and 2 are VAPP, joined inside the probe. A board that grounds pin 2 would short its 3.3 V rail to GND through the probe the moment the cable is plugged in.
- **Why 10 and 14 stay open:** on the ISOL these carry SWIM signals, so grounding them would short a probe output. On the plain ST-LINK/V2 they are just extra grounds; at least one ground is required (Table 4 note 3), and seven remain.
- Pins 1 and 2 supply the probe's target-side circuitry with the board's voltage (Table 4/5 note 1: "The power supply from the application board is connected to the ST-LINK/V2 ... to ensure signal compatibility"). So the board must be powered from USB while programming. The probe does not power the board.
- Part number chosen in task 1.7.

### 3.4 Reset button

6 × 6 mm THT tactile switch on NRST. Generic, part number in task 1.7.

## 4. CAN

### 4.1 Transceiver: TI TCAN3413DR, 3.3 V supply (D-33)

**Why not the 5 V TCAN1042 chosen first.** Most CAN transceivers need a 4.5 to 5.5 V supply. On this board 5 V can only come from VBUS through the polyfuse. A low-power USB port may deliver as little as 4.40 V (USB 2.0), and the fuse drops up to 0.19 V (section 2.2):

```
4.40 V - 0.19 V = 4.21 V   <  4.5 V minimum (TCAN1042H, SLLSES7D 7.4)
```

That breaks rule 1 of this document (recommended conditions at the worst USB voltage). Asking for a high-power port does not rescue it: USB 2.0 guarantees 4.75 V only at the host's connector, and 4.75 V − 0.19 V = 4.56 V leaves 60 mV before cable drop. A 3.3 V transceiver runs from the regulated rail, which stays at 3.210 V or more for any VBUS from 4.40 V up (section 2.4). So the problem disappears instead of being managed.

**Does a 3.3 V transceiver still make proper CAN levels?** Yes. The ISO 11898-2 standard asks for a dominant differential voltage of 1.5 to 3 V across 60 Ω, whatever the supply. The TCAN341x datasheet (section 8.3.1) states its differential output meets those limits, "the same limiting values for 5 V supplied CAN transceivers", and its receiver thresholds are the same. So it talks to any 5 V node on the bus.

Values from the TCAN341x datasheet (SLLSFS8A, Rev. A, Nov 2023), section numbers in brackets:

| Parameter | Value | Our condition |
|---|---|---|
| VCC, recommended (5.4) | 3.0 to 3.6 V | 3.210 to 3.390 V (calc-power.md 4.3): inside |
| VIO, recommended (5.4) | 1.7 to 3.6 V | 3.3 V |
| ICC dominant, RL = 60 Ω (5.6) | 42 mA typ, 55 mA max | |
| ICC dominant, RL = 50 Ω (5.6) | 50 mA typ, 60 mA max | |
| ICC recessive (5.6) | 7 mA typ, 8.2 mA max | |
| Undervoltage detection, VCC rising (5.6) | 2.75 V typ, 2.9 V max | |
| Bus fault protection (Features) | ±58 V | |
| IEC 61000-4-2 on CANH/CANL (5.3) | ±10 kV | |
| Data rate (Features) | CAN FD, EMC-certified to 5 Mbit/s, up to 8 Mbit/s | 2 Mbit/s needed |
| TXD dominant time-out (5.9) | 1.2 ms min, 4.0 ms max | |
| Pinout, SOIC-8 (4) | 1 TXD, 2 GND, 3 VCC, 4 RXD, 5 VIO, 6 CANL, 7 CANH, 8 STB | |

- **Stock:** DigiKey 296-TCAN3413DRCT-ND, about 5,650 in stock, €2.00 (2026-12-06, read from DigiKey's search page; confirm on the product page before ordering). TI's own store shows "out of stock", which does not affect DigiKey's stock.
- **The pinout is the same as the TCAN1042V/MCP2562FD.** Only pin 3's supply differs (3.3 V instead of 5 V). Task 1.5 can add a 0 Ω jumper choice on pin 3 (3.3 V or 5 V). Then a TCAN1042HGVDR can be fitted as an emergency substitute, with the low-voltage limit above.
- **STB (pin 8) has an internal pull-up**, so the transceiver sits in standby (receiver only, not driving the bus) until the MCU pulls STB low. That is the safe state during reset. Firmware must drive STB low to transmit.
- **The TXD dominant time-out matters for the "forced bus-off" fault:** if firmware holds TXD low longer than 1.2 ms, the transceiver releases the bus by itself. Noted for the CAN fault tasks.
- **Alternative:** TCAN3414DR, same family. Pin 5 is SHDN (shutdown) instead of VIO: tie it to GND. Stock not checked.
- **Rejected:** TCAN1042HGVDR and MCP2562FD (5 V supply, see above).

### 4.2 CAN ESD diode: Vishay VCAN36A2-03SHE3A18 (D-34)

**Why not the 24 V part chosen first (PESD2CANFD24U).** A common wiring mistake on 24 V industrial systems is a supply wire landing on CAN_H or CAN_L. A "24 V" supply really sits at 24 to 28 V. A TVS (transient voltage suppressor, a diode that conducts above a set voltage to clamp spikes) with a 24 V standoff starts to conduct there, carries the supply's full current, overheats and usually fails short. That would leave the CAN line stuck at GND. The transceiver itself survives ±58 V, so the 24 V diode would be the weakest part.

Values from the Vishay VCAN36A2-03S datasheet (Rev. 1.0, 20-Jun-2023, document 86207):

| Parameter | Value | Why it matters |
|---|---|---|
| Purpose | "For CAN and FLEX-bus applications", 2 lines, bidirectional | Made for this job |
| Standoff VRWM | 36 V | Does not conduct for any 24 V supply (≤ 28 V): survives that miswire |
| Breakdown VBR min (1 mA) | 39 V | Starts to clamp well below the transceiver's 58 V limit |
| Clamping at 1 A / 2.4 A (8/20 µs) | 54 V / 63 V max | Short surges only; the transceiver's own IEC rating covers the rest |
| Capacitance | 8 pF typ, 10 pF max | Low enough for 2 Mbit/s (see below) |
| IEC 61000-4-2 | ±30 kV contact, ±30 kV air | Meets REQ-19 |
| Pinout, SOT-23 | lines on pins 1 and 2, pin 3 common (to GND) | Same footprint as the 24 V parts |

- **Capacitance check:** at 2 Mbit/s a bit lasts 500 ns. Each CAN line already carries about 15 to 25 pF from the transceiver pins and traces. 10 pF more slows the edges by a few nanoseconds, against the 30 pF parts (ESDCAN24) that double it. *Our own judgement; confirm with a scope capture of the edges in the CAN tests.*
- **Stock:** DigiKey 112-VCAN36A2-03SHE3A18CT-ND, about 16,000 in stock, €0.46 (2026-12-06, read from a summary of the DigiKey page; confirm before ordering).
- **Alternative:** Nexperia PESD36VL2BT-QR (36 V, 8.6 pF, SOT-23, 5,002 in stock). Its datasheet could not be read (Nexperia blocks automated requests): confirm the pinout before using it.
- **Rejected:** PESD2CANFD24U, ESDCAN24-2BLY (24 V standoff, see above); the Nexperia PESD2CANFD36 SOT-23 variants (0 stock).

### 4.3 Terminal block: Phoenix Contact MSTBA 2,5/3-G-5,08 (1757255) + plug MSTB 2,5/3-ST-5,08 (1757022)

5.08 mm pitch, pluggable (D-05, Omar's choice of pitch). Header 7,149 and plug 29,370 in stock. Termination: 120 Ω 0805 resistor plus a 2-pin jumper (REQ-31). Power in the resistor: (2 V)² / 120 Ω = 33 mW, inside an 0805's 125 mW.

## 5. RS-485

### 5.1 Transceiver: TI THVD1410DR

Omar's requirements (3.3 V, half duplex with DE and /RE, true fail-safe, ≥ ±15 kV IEC ESD, 1/8 unit load, SOIC-8, DigiKey stock) and his candidates THVD1450 / SN65HVD72 / SN65HVD75. On 2026-12-06: THVD1450DR 0 (2,500 expected 2026-12-14), SN65HVD72DR 0 (2027-02-08), SN65HVD75DR 0 (2026-12-14). **THVD1410DR: 29 in stock** (search page only; confirm on the detail page before ordering).

The THVD1410 is the 500 kbit/s member of the THVD1450's own family. It has the same datasheet (SLLSEY3E), the same pinout and the same protection. The only difference is a slower, slew-limited driver. At 115200 baud (8.7 µs per bit) the slow edges are an advantage: less ringing and less emission.

| Parameter | Value (SLLSEY3E) |
|---|---|
| Supply | 3 to 5.5 V |
| Data rate | 500 kbit/s |
| |VOD| into 54 Ω | 1.5 V min, 3.5 V max |
| ICC, driver and receiver on, no load | 3 mA max |
| Receiver thresholds | VTH+ ≤ −20 mV, VTH− ≥ −200 mV |
| Fail-safe | open, short and idle bus → output high |
| IEC 61000-4-2 on bus pins | ±18 kV contact, ±25 kV air |
| Unit load | 1/8 (up to 256 nodes) |

- **Why the thresholds give fail-safe:** the receiver output goes high once A − B rises above VTH+, and VTH+ is at most −20 mV. An idle terminated bus sits at A − B ≈ 0 V, which is above −20 mV, so it always reads as high (logic 1, idle). The same holds for an open or shorted bus. No bias resistors are needed (REQ-55). The board keeps unpopulated pads for bias resistors anyway.
- **Alternative:** THVD1450DR (drop-in, once restocked).

### 5.2 RS-485 TVS: Semtech SM712.TCT

Asymmetric: −7 V / +12 V standoff, matching the RS-485 common-mode range. SOT-23. 153,262 in stock. Adds surge protection on top of the transceiver's own ESD (REQ-19).

### 5.3 Terminal block

Same Phoenix header and plug as CAN. Termination: 120 Ω 0805 plus jumper (REQ-56).

## 6. User interface

### 6.1 Display: Joy-IT COM-OLED2.42 (Omar already owns it, not ordered)

2.42" 128 × 64 yellow-on-black OLED module, sold by Reichelt as "DEBO OLED 2.42". Sources: the Reichelt product page, the Joy-IT datasheet (2021-03-11) and the Joy-IT manual (2021-02-05). Both PDFs are linked from the Reichelt page.

| Item | Value | Source |
|---|---|---|
| Controller | **SSD1309**, not SSD1306 | Datasheet and Reichelt page |
| Interface as delivered | SPI. I2C, 6800 and 8080 parallel need resistors BS1/BS2 moved on the back. | Manual section 2 |
| BS1 / BS2 for SPI | 0 / 0. I2C would be 1 / 0. | Manual section 2, table |
| Supply (VCC pin) | 3 to 5 V | Datasheet |
| Logic level | 3 V: VIH ≥ 2.4 V, VIL ≤ 0.6 V. Do not drive it from 5 V logic. | Datasheet; the manual tells 5 V Arduino users to add a level shifter |
| Current | **Conflict:** the datasheet says 90 mA, the Reichelt page says 9 mA. The budget uses 90 mA. | Measure in bring-up (task 4.1) |
| Size | 71 × 50 × 7 mm (Reichelt page: 10 mm high) | Datasheet / Reichelt |
| Mounting holes | Not documented. Measure them on the module. | — |

Pinout, worked out from the manual's wiring tables plus the argument order of the u8g2 library call it uses, `U8X8_SSD1309_128X64_NONAME2_4W_SW_SPI(clock, data, cs, dc, reset)` = `(13, 11, 10, 9, 8)`:

| Module pin | Signal (SPI mode) | MCU side | Evidence |
|---|---|---|---|
| 1 | GND | GND | Manual, all modes |
| 2 | VCC (3 to 5 V) | 3.3 V or 5 V, choose in task 1.5 | Manual: 3.3 V on Arduino Pro Mini, 5 V on Raspberry Pi |
| 4 | D/C (data or command) | GPIO | Arduino pin 9 = `dc` |
| 7 | SCK (D0) | SPI SCK | Arduino pin 13 = `clock` |
| 8 | MOSI (D1, SDIN) | SPI MOSI | Arduino pin 11 = `data` |
| 15 | CS (chip select, active low) | GPIO or hardware NSS | Arduino pin 10 = `cs` |
| 16 | RES (reset, active low) | GPIO | Arduino pin 8 = `reset` |
| 3, 5, 6, 9 to 14 | Not used in SPI mode (R/W, E/RD, D2 to D7) | Leave unconnected, as the manual does | *Verify in the SSD1309 datasheet whether D2 must be left open in SPI mode (task 1.5).* |

This is the standard 16-pin SSD1309 layout, and the I2C and parallel wiring tables in the manual agree with it: in I2C mode pin 4 goes to GND (address bit), pins 8 and 9 are both SDA, and pin 7 is SCL. The MCU needs the same five signals planned in D-30 (SCK, MOSI, CS, D/C, RES), so task 1.2 does not change.

*Open:* the Reichelt page says a "20-pin" header comes with the module, but the manual only uses pins 1 to 16. Count the pads on the module and read the silkscreen on pin 3 before drawing the header in task 1.5.

**SSD1309 vs SSD1306 for the firmware:** same 128 × 64 page-organised display RAM (8 pages of 8 vertical pixels), so the framebuffer is the same. The SSD1309 has no internal charge pump, so the SSD1306's command 0x8D (charge pump on) does not apply; the panel's high voltage comes from the module's own circuit. Use the SSD1309 datasheet for the init sequence (task 6.3).

### 6.2 Other user-interface parts

| Part | Choice | Notes |
|---|---|---|
| Display connector | 1 × 16 female header, 2.54 mm (7 pins wired) | Pin count to confirm on the module (16 or 20). A 7-wire cable is the alternative if the module is not mounted on the board. |
| Encoder | Bourns PEC11R-4220K-S0024 (24 pulses, 24 detents, push switch) | 5,308 in stock. RC filter in task 1.5. |
| LEDs | 5 × 0805, red / yellow / yellow-green, all AlInGaP (forward voltage Vf about 2.0 V) | (3.3 V − 2.0 V) / 680 Ω = 1.9 mA, about 2 mA. No blue, white or true green: those are InGaN with Vf about 2.8 to 3.2 V, which would leave only 0.1 to 0.5 V across the resistor, 0.2 to 0.7 mA and a barely visible LED. Pick parts in task 1.7 by their datasheet Vf. |
| Test points | THT loops | List in REQ-16, placement in task 1.5. |

## 7. Power budget (worst case, datasheet maximums)

Conditions: CAN dominant into 60 Ω, RS-485 driving 54 Ω continuously, OLED all pixels on, all LEDs on, CPU at 170 MHz.

| Load | Rail | Max current | Source |
|---|---|---|---|
| STM32G474, 170 MHz, core | 3.3 V | 35 mA | DS12288 Table 21, max at 55 °C |
| STM32G474, peripherals in use | 3.3 V | 15 mA | Table 35: FDCAN 22.2 µA/MHz × 170 MHz = 3.8 mA; DMA1+DMA2+DMAMUX 12.7 µA/MHz × 170 = 2.2 mA; TIM2+TIM3 2.4 mA; USART, SPI, USB, CRS, GPIO rounded up to 15 mA total |
| STM32G474, oscillators, USB PHY, margin | 3.3 V | 5 mA | Estimate (unsure, check HSE/HSI48/USB lines in DS12288) |
| THVD1410, own supply | 3.3 V | 3 mA | SLLSEY3E, ICC max |
| THVD1410, bus load | 3.3 V | 61 mA | 3.3 V / 54 Ω: the driver cannot put more than its 3.3 V supply across the load |
| OLED module (Joy-IT COM-OLED2.42) | 3.3 V (or 5 V, task 1.5) | 90 mA | Joy-IT datasheet; the Reichelt page says 9 mA. The higher figure is used; measure in bring-up |
| 5 LEDs | 3.3 V | 10 mA | 5 × 2 mA |
| Encoder pull-ups, TCAN3413 VIO | 3.3 V | 1.3 mA | 3 × 3.3 V / 10 kΩ + 0.3 mA (SLLSFS8A 5.6: IIO dominant max 300 µA) |
| TCAN3413, dominant into 60 Ω | 3.3 V | 55 mA | SLLSFS8A 5.6, ICC max |
| LDO quiescent | 5 V | 0.1 mA | TLV1117LV IQ max |

```
3.3 V rail = 35 + 15 + 5 + 3 + 61 + 90 + 10 + 1.3 + 55  = 275.3 mA
5 V total  = 275.3 (LDO passes it through) + 0.1       = 275.4 mA

REQ-11 limit 300 mA  -> margin  24.6 mA (8 %)
USB 2.0 limit 500 mA -> margin 224.6 mA (45 %)
```

The VBUS total is the same whichever rail feeds the OLED: an LDO passes its load current straight through from its input, so moving the OLED to 5 V only takes heat off the LDO (section 2.4).

Moving CAN to 3.3 V lowered the total by 15 mA: the TCAN3413 draws at most 55 mA dominant against the TCAN1042's 70 mA, and the LDO passes current through without adding any. This worst case is under the 300 mA requirement by 8 %. It stacks four pessimistic assumptions: the OLED at its 90 mA datasheet figure (the Reichelt page says 9 mA), the RS-485 driver held on into 54 Ω, CAN held dominant, and every LED on. In real use the RS-485 driver is on only while a reply is being sent. **Measure the real OLED current in bring-up.** If it is near 90 mA, either limit the OLED brightness (contrast command) or loosen REQ-11; that is Omar's call.

## 8. Pin-planning consequences (for task 1.2)

- OLED on **SPI**, not I2C: SCK, MOSI, CS, D/C, RES (5 pins, MISO not needed). Module pins 7, 8, 15, 4, 16 (section 6.1).
- Crystal 8 MHz on PF0/PF1 (OSC_IN/OSC_OUT).
- SWD plus SWO (PB3) routed to the 20-pin header.
- CAN transceiver (TCAN3413) STB pin to a GPIO. It has an internal pull-up, so the transceiver stays in standby until firmware drives STB low.

## 9. Parts not bought from DigiKey

Every part is bought from DigiKey in one order (D-26) except the ones below. No part comes from Reichelt: DigiKey stocks everything else.

| Part | Ref | Bought from | Why | Order number | Stock |
|---|---|---|---|---|---|
| STM32G474RET6 | U1 | Bürklin | DigiKey: 0 in stock, 52-week lead time on 2026-12-06; the same-footprint variants RET3, RCT6, RBT6 also 0. Omar's decision (D-32). | 51S2440 | *Omar adds it, with the date* |
| Joy-IT COM-OLED2.42 | DISP1 | Not bought | Omar already owns it (D-30). A replacement would come from Reichelt, article DEBO OLED 2.42. | — | — |
