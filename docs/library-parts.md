# Library parts (KiCad project `hardware/simulator.kicad_pro`)

Every part on the board has three library items, all kept inside the repository:

| Item | What it is | Where |
|---|---|---|
| Symbol | The drawing in the schematic: pin names, pin numbers, electrical pin types | `hardware/lib/simulator.kicad_sym` (library nickname `simulator`) |
| Footprint | The copper pads, holes, silkscreen and courtyard on the PCB | `hardware/lib/simulator.pretty/` (nickname `simulator`) |
| 3D model | The STEP body shown in the 3D viewer and used for enclosure checks | `hardware/lib/3d/*.step` |

Both libraries are registered in the project's own `hardware/sym-lib-table` and `hardware/fp-lib-table`
with `${KIPRJMOD}` paths, and every footprint points at its model as `${KIPRJMOD}/lib/3d/<name>.step`.
`${KIPRJMOD}` is KiCad's variable for "the folder the .kicad_pro is in", so the project opens on any PC
without the global KiCad libraries.

Tool versions: KiCad 10.0.8. Checks done 2026-12-12.

## Sources

- **KiCad official libraries (10.0.8)**: copied into the project library. Symbols that KiCad defines
  through `extends` (one symbol derived from another) were flattened into stand-alone symbols, and
  each symbol got `Footprint`, `Datasheet`, `MPN` and `Manufacturer` fields. Footprints were copied
  unchanged except for the 3D model path. Licence: CC-BY-SA 4.0 with the KiCad library exception,
  which allows use in any design.
- **Drawn for this project**: the TCAN3413DR symbol (from TI datasheet SLLSFS8A, Table 4-1) and the
  PEC11R footprint (from the Bourns PEC11R drawing, "PEC11R-4xxxF-Sxxxx" PC-board layout).
- **Downloaded by hand**: the PEC11R 3D model `PEC11R-4X30K-SXXXX.stp` (PEC11R family model with a 30 mm shaft; our part has 20 mm, so the model's shaft is 10 mm taller than the real one). Its STEP header names an internal file `ED1232S-M7B7-Y30A12.stp`, so its origin and orientation against our footprint are not yet confirmed (see "Open items").

## Parts

| Ref | Part (MPN) | Symbol | Footprint | 3D model | Source |
|---|---|---|---|---|---|
| U1 | STM32G474RET6 | `STM32G474RET6` | `LQFP-64_10x10mm_P0.5mm` | `LQFP-64_10x10mm_P0.5mm.step` | KiCad `MCU_ST_STM32G4:STM32G474RETx` (flattened from `STM32G474R_B-C-E_Tx`) |
| Y1 | J49SMH-A-G-G-K-8M0 | `Crystal_8MHz_J49SMH` | `Crystal_SMD_HC49-SD_HandSoldering` | `Crystal_SMD_HC49-SD.step` | KiCad `Device:Crystal`, `Crystal` footprint lib |
| U2 | TLV1117LV33DCYR | `TLV1117LV33DCY` | `SOT-223-3_TabPin4` | `SOT-223.step` | KiCad `Regulator_Linear:TLV1117-33` (flattened from `LT1117-2.85`); footprint from KiCad `SOT-223-3_TabPin2`, tab pad renumbered 4 (task 1.3) |
| F1 | 1206L050YR | `Polyfuse_1206L050` | `Fuse_1206_3216Metric_Pad1.42x1.75mm_HandSolder` | `Fuse_1206_3216Metric.step` | KiCad `Device:Polyfuse` |
| J1 | USB4085-GF-A | `USB4085-GF-A` | `USB_C_Receptacle_GCT_USB4085` | `USB_C_Receptacle_GCT_USB4085.step` | KiCad `Connector:USB_C_Receptacle_USB2.0_16P`; pins un-stacked and shell pads renumbered S1-S4 (task 1.3) |
| U3 | USBLC6-2SC6 | `USBLC6-2SC6` | `SOT-23-6_Handsoldering` | `SOT-23-6.step` | KiCad `Power_Protection:USBLC6-2SC6` (flattened from `USBLC6-2P6`) |
| U6 | NCP360SNT1G | `NCP360SN` | `SOT-23-5_HandSoldering` | `SOT-23-5.step` | KiCad has no NCP360. Symbol drawn for this project with the same pin layout as KiCad `Power_Protection:NCP361SN` (sister part, identical TSOP-5 pinout); footprint and model KiCad `Package_TO_SOT_SMD` (task 1.3a) |
| U4 | TCAN3413DR | `TCAN3413DR` | `SOIC-8_3.9x4.9mm_P1.27mm` | `SOIC-8_3.9x4.9mm_P1.27mm.step` | Symbol drawn for this project; footprint KiCad |
| D1 | VCAN36A2-03SHE3A18 | `VCAN36A2-03S` | `SOT-23_Handsoldering` | `SOT-23.step` | KiCad `Device:D_TVS_Dual_AAC` |
| U5 | THVD1410DR | `THVD1410DR` | `SOIC-8_3.9x4.9mm_P1.27mm` | `SOIC-8_3.9x4.9mm_P1.27mm.step` | KiCad `Interface_UART:THVD1450D` (flattened from `MAX481E`) |
| D2 | SM712.TCT | `SM712` | `SOT-23_Handsoldering` | `SOT-23.step` | KiCad `Power_Protection:SM712` |
| J2, J3 | Phoenix 1757255 (MSTBA 2,5/3-G-5,08) | `Conn_Terminal_1x03_5.08mm` | `PhoenixContact_MSTBA_2,5_3-G-5,08_1x03_P5.08mm_Horizontal` | same name `.step` | KiCad `Connector_Generic:Conn_01x03`, `TerminalBlock_Phoenix` footprint lib |
| ENC1 | PEC11R-4220K-S0024 | `PEC11R-4220K-S0024` | `RotaryEncoder_Bourns_Vertical_PEC11R-4xxxK-Sxxxx` | `PEC11R-4X30K-SXXXX.stp` | Symbol KiCad `Device:RotaryEncoder_Switch_MP`; footprint drawn for this project |
| J4 | 1x16 female header 2.54 mm (generic, part in 1.7) | `Conn_01x16` | `PinSocket_1x16_P2.54mm_Vertical` | same name `.step` | KiCad |
| J5 | 2x10 shrouded box header 2.54 mm (generic) | `Conn_ARM_JTAG_SWD_20` | `IDC-Header_2x10_P2.54mm_Vertical` | same name `.step` | KiCad `Connector:Conn_ARM_JTAG_SWD_20` |
| JP1, JP2 | 1x2 header 2.54 mm + shunt (generic) | `Conn_01x02` | `PinHeader_1x02_P2.54mm_Vertical` | same name `.step` | KiCad |
| SW1 | 6x6 mm tactile switch (generic) | `SW_Push` (4 pins since task 1.4) | `SW_PUSH_6mm` (pads 1-4 since task 1.4) | `SW_PUSH_6mm.step` | KiCad |
| TP* | Keystone 5005-5009 compact test point (generic family) | `TestPoint` | `TestPoint_Keystone_5005-5009_Compact` | same name `.step` | KiCad |
| R* | 0805 resistor | `R` | `R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` | `R_0805_2012Metric.step` | KiCad |
| C* | 0805 capacitor | `C` | `C_0805_2012Metric_Pad1.18x1.45mm_HandSolder` | `C_0805_2012Metric.step` | KiCad |
| LED1-5 | 0805 LED | `LED` | `LED_0805_2012Metric_Pad1.15x1.40mm_HandSolder` | `LED_0805_2012Metric.step` | KiCad |
| - | power symbols | `GND`, `+3V3`, `+5V`, `VBUS`, `PWR_FLAG` | - | - | KiCad `power` |

DISP1 (the OLED module) has no footprint of its own: it plugs into J4. The plugs P2/P3 are not on the PCB.

## Datasheet checks

"Pin 1" = which pad is pin 1 and how it is marked. "Pitch" = centre-to-centre distance of pins.
Pad sizes are copper sizes in mm.

| Part | Symbol pins checked | Footprint checked (pin 1, pitch, pads) | Result |
|---|---|---|---|
| STM32G474RET6 | All 64 pin numbers and names compared by script with ST's CubeMX pin database for STM32G474R(B-C-E)Tx: 0 mismatches. NRST is named `PG10` and BOOT0 `PB8` in the symbol (both functions share those pins); nets in the schematic will be labelled NRST / BOOT0. | LQFP-64 10x10 mm, pitch 0.5 mm. ST recommended land (DS12288 section 6.4, Figure 63): pads 0.3 x 1.2, rows 10.3 mm apart inside and 12.7 mm outside. KiCad pads 0.30 x 1.55, 9.8 mm inside and 12.9 mm outside, so they cover ST's land fully; lead tips at 12.0 mm across (Table 115, D). Pin 1 at top-left, marked on silk and fab. KiCad has no hand-solder variant; the copper past the lead tip (0.45 mm) is enough for drag soldering. | pass |
| J49SMH crystal | 2 pins, non-polarised. | Datasheet pad layout: two pads 5.5 x 2.0, gap 4.4, so pad centres at +/-4.95. Hand-solder footprint: pads 7.875 x 2.0 at +/-5.94, inner edges at +/-2.0 (datasheet +/-2.2). The pads cover the recommended land and reach 2.2 mm further out for the iron (9.875 - 7.7 mm). Body 11.5 x 4.8 vs package 11.7 x 4.8 max. | pass |
| TLV1117LV33 (DCY) | 1 GND, 2 OUT, 3 IN, 4 TAB: matches TI datasheet pin table (the tab is internally OUT). Pin 4 TAB is its own drawn pin, wired to +3V3 on the schematic. | SOT-223: pitch 2.3, pads 2.0 x 1.5, tab pad 2.0 x 3.8 numbered 4, matching the DCY package. | pass |
| 1206L050 polyfuse | 2 pins, non-polarised. | Generic 1206 (3216) hand-solder pads 1.425 x 1.75 at +/-1.4875, so copper from 0.775 to 2.2 mm from centre (gap 1.55 mm, outer span 4.4 mm). Littelfuse 1206L datasheet (rev. 02/26/24, page 4, "Pad Layout"): pads 1.00 x 1.80, gap 1.80, so copper from 0.9 to 1.9 mm. Ours covers it lengthwise and is 0.05 mm less tall (1.75 vs 1.80), negligible. | pass |
| USB4085-GF-A | 16 contacts A1-A12/B1-B12 (USB 2.0 subset) + 4 shell tabs S1-S4, numbering matches GCT drawing. Every contact is its own visible pin: VBUS A4/A9/B4/B9 and GND A1/A12/B1/B12 no longer stacked or hidden. | GCT drawing sheets 1-2: pitch 0.85, rows 1.35 apart, pin drill 0.40 (KiCad pad 0.7, GCT recommends 0.65), shell slots 0.6 x 2.1 and 0.6 x 1.4 (pads 0.9 x 2.4 / 0.9 x 1.7). | pass |
| USBLC6-2SC6 | 1 and 6 I/O1, 2 GND, 3 and 4 I/O2, 5 VBUS: matches ST datasheet. | SOT-23-6 hand-solder: pitch 0.95, pads 1.56 x 0.65, pin 1 top-left. | pass |
| NCP360SNT1G | 1 IN (power in), 2 GND (power in), 3 ~{EN} (input), 4 ~{FLAG} (open collector), 5 OUT (power out): matches onsemi NCP360/D Rev. 11, TSOP-5 pin table (page 2). EN and FLAG carry an overbar because both are active low (EN low = on, FLAG low = fault); the page 2 pin table writes them without it, the page 5 table with it. All 5 pins visible, none stacked. | onsemi case 483 (page 12): body 2.85-3.15 x 1.35-1.65 mm, lead span E 2.50-3.00, lead width 0.25-0.50, pitch 0.95; recommended land 0.70 x 1.00 pads, rows 2.40 apart (copper 0.70-1.70 mm from centre). KiCad `SOT-23-5_HandSoldering`: pads 1.56 x 0.65 at +/-1.35 (copper 0.57-2.13 mm from centre), so it covers the recommended land lengthwise and reaches 0.43 mm further out for the iron; 0.65 mm wide vs 0.70 recommended, still above the 0.50 mm lead. Pad order 1-2-3 on one side, 4 opposite 3, 5 opposite 1, as on the case 483 top view. KiCad's own `Package_SO:TSOP-5_1.65x3.05mm_P0.95mm` was not used: its pads (0.70 x 0.51 at +/-1.16) are shorter than onsemi's land and it is no hand-solder variant. | pass |
| TCAN3413DR | 1 TXD, 2 GND, 3 VCC, 4 RXD, 5 VIO, 6 CANL, 7 CANH, 8 STB: drawn from TI Table 4-1 and read back. | SOIC-8 (TI D package, 4.9 x 6.0 mm): pitch 1.27, pads 1.95 x 0.6 at +/-2.475, so copper from 1.5 to 3.45 mm from centre; lead tips at 3.0 mm (6.0 mm typical span), leaving 0.45 mm of pad beyond the tip for the iron; 0.35 mm with the widest part (6.2 mm span, tip at 3.1 mm). | pass |
| VCAN36A2-03S | Pins 1 and 2 = lines, pin 3 = common (GND); bidirectional symmetrical diodes, same as `D_TVS_Dual_AAC`. | SOT-23 hand-solder: pins 1/2 on one side at 0.95 pitch, pin 3 opposite, pads 1.9 x 0.8. | pass |
| THVD1410DR | 1 RO, 2 /RE, 3 DE, 4 DI, 5 GND, 6 A, 7 B, 8 VCC: matches TI datasheet. | Same SOIC-8 footprint as U4. | pass |
| SM712 | Pins 1, 2 = lines, pin 3 = common. Semtech datasheet: "pins 1 and 2 ... connected to the differential data line pairs ... Pin 3 is connected to ground" (12 V working voltage pin 1/2 to 3, 7 V pin 3 to 1/2). | SOT-23 hand-solder, same as D1. Symbol pin 3 type changed from `input` to `passive` (a TVS terminal drives nothing; `input` would give a false ERC warning). Semtech reference land ("Land Pattern - SOT-23"): pads 1.00 x 1.40, rows 2.20 apart, pitch 0.95. Ours is the standard SOT-23 hand-solder land, pads 0.8 x 1.9, rows 3.0 apart: narrower but longer; 0.8 mm still exceeds the 0.3-0.5 mm lead width. | pass |
| MSTBA 2,5/3-G-5,08 | 3 pins in order 1-2-3. | Pitch 5.08, drill 1.4, pads 2.08 x 3.6, pin 1 square. Phoenix 1757255 data sheet: pitch 5.08 mm, hole diameter 1.4 mm, pin 1 x 1 mm, solder pin length 3.23 mm. | pass |
| PEC11R-4220K-S0024 | A, B, C (common), S1, S2 (switch), MP (mounting): match the Bourns pin labels. | Drawn from Bourns PC-board layout: A/C/B at 2.5 mm pitch on y = +7.5, S1/S2 at +/-2.5 on y = -7.0, pin pads 2.0 with 1.1 drill; mounting slots 2.6 x 3.4 pad, 1.9 x 2.7 oval drill at x = +/-6.6. Pin A square. | pass (first copper check: print 1:1 in task 1.9) |
| Connectors, switch, test point, headers | Generic KiCad symbols; pin numbers 1..n. | KiCad footprints for the standard 2.54 mm and 6 mm parts; the exact parts are chosen in task 1.7 and checked there. | pass for the generic package; recheck against the chosen part in 1.7 |
| R, C, LED 0805 | 2 pins (LED: 1 = K, 2 = A). | 0805 hand-solder variants (pads 1.20 x 1.40 at +/-1.0 for R). | pass |

## Load tests done

- **Every footprint parses in KiCad**: all 18 footprints exported to SVG through KiCad without errors.
- **Every symbol pin matches a pad**: one of each part was placed in a scratch copy of the project,
  the board was built from the schematic, and all 179 pads received a net (a pad without a matching
  symbol pin would get none).
- **3D models load from the project folder**: the scratch board was rendered in 3D; all 17 KiCad models
  appear. The PEC11R model was added afterwards and its file path resolves; its position was not rendered.
- **Fresh clone**: the scratch copy was a plain copy of `hardware/` in another folder, with no global
  library involved; all symbols, footprints and models resolved through `${KIPRJMOD}`.

## Changes to library parts (task 1.3)

Project rule: every footprint pad has its own visible symbol pin, with no hidden or stacked pins, so the schematic matches the board 1:1.

| Part | Before | After | Why |
|---|---|---|---|
| J1 USB4085-GF-A symbol | A9, B4, B9 hidden and stacked on A4 (VBUS); A12, B1, B12 hidden and stacked on A1 (GND); one SH pin | 16 contact pins, each visible at its own spot; 4 SHIELD pins S1-S4; body widened to the left | One wire per pad; nothing connects "invisibly" |
| J1 footprint | 4 shell pads all numbered `SH` | numbered `S1` to `S4` | One pad number per symbol pin |
| U2 symbol | 3 pins (tab shared pin 2) | pin 4 `TAB` (passive) added on the bottom edge | The tab pad gets its own pin and wire |
| U2 footprint | `SOT-223-3_TabPin2`, tab pad numbered `2` | `SOT-223-3_TabPin4`, tab pad numbered `4` | Same reason; renamed so the name says which pin the tab is |

Checked after the change: ERC, a netlist export (all 20 J1 pads and all 4 U2 pads on their nets) and a test "Update PCB from Schematic" (52 of 52 pads bound).

## Additions (task 1.3a)

- `NCP360SN` symbol added with the KiCad MCP `add_symbol` tool; `SOT-23-5_HandSoldering.kicad_mod` and
  `SOT-23-5.step` copied from KiCad 10.0.8, 3D path rewritten to `${KIPRJMOD}/lib/3d/SOT-23-5.step`.
- Checked: ERC (0 violations), netlist export (U6 pins 1-5 on VBUS_FUSED, GND, GND, unconnected, +5V),
  and "Update PCB from Schematic" on a scratch copy of `hardware/` (18 footprints added, 59 pads bound,
  none skipped).

## Changes to library parts (task 1.4)

Same rule as in task 1.3: every pad its own visible symbol pin.

| Part | Before | After | Why |
|---|---|---|---|
| U1 `STM32G474RET6` symbol | VSS pins 15, 31, 47, 63 all at (0, −48.26); 31, 47, 63 hidden and `passive`; VSSA 27 at x = 2.54 | VSS 15, 31, 47, 63 at x = −5.08, −2.54, 0, 2.54 and VSSA 27 at x = 5.08 on the bottom edge, all visible, all `power_in` | One wire per VSS pad; the four VSS pins no longer join invisibly inside the symbol |
| J5 `Conn_ARM_JTAG_SWD_20` symbol | GND pins 4, 6, 8, 10, 12, 14, 16, 18, 20 all at (−2.54, −20.32), eight of them hidden; signal pins typed from the probe's side (TRST, TDI, SWDIO, SWCLK `output`, ...) | The nine GND pins spread along the bottom edge at 2.54 mm pitch (x = −10.16 to 10.16), all visible; every pin except 1 and 2 (`power_in`) is `passive` | Pins 10 and 14 must stay open (SWIM on the ST-LINK/V2-ISOL, component-selection.md 3.3), which is impossible while they are stacked on GND. A connector drives nothing itself, so `passive` is its correct type; the old `output` on pin 3 (tied to GND) would have given a false ERC error |
| U1 `STM32G474RET6` symbol, pin names | Pins 5, 6, 7, 61 named PF0, PF1, PG10, PB8 | Named PF0-OSC_IN, PF1-OSC_OUT, PG10-NRST, PB8-BOOT0 (DS12288 pinout table) | The sheet shows the crystal, reset and boot role of these pins |
| J5 `Conn_ARM_JTAG_SWD_20` symbol, names and positions | Pins 10 and 14 named GND; pin 19 at y −10.16, pin 17 at y −12.7 | Pins 10 and 14 named SWIM; pin 19 at y −7.62, pin 17 at y −10.16 (pin marker moved with it); the leftover marker under pin 10 removed | Pins 10 and 14 are open on our board, so a "GND" name looked like a forgotten ground. Moving 17 and 19 up keeps their names clear of the bottom-row pin names |
| SW1 `SW_Push` symbol and `SW_PUSH_6mm` footprint | Symbol: 2 pins. Footprint: 4 pads numbered 1, 1, 2, 2 | Symbol: 4 pins, 1-2 on the left contact, 3-4 on the right, with a line showing each internal link. Footprint: pads (0, 0) = 1, (6.5, 0) = 2, (0, 4.5) = 3, (6.5, 4.5) = 4 | Two pads with the same number are joined invisibly, which the no-hidden-pins rule forbids. The pads that shared a number are the legs the switch joins inside, so 1-2 and 3-4 stay pairs |

Checked: ERC on the MCU sheet (0 errors), netlist export (U1 pins 15, 27,
31, 47, 63 on GND; J5 pins 3, 4, 5, 6, 8, 12, 16, 18, 20 on GND; 10, 11, 14, 17, 19 unconnected;
SW1 1, 2 on GND and 3, 4 on NRST), and
"Update PCB from Schematic" on a scratch copy of `hardware/` (38 footprints, 180 pads, every pad on a
net, nothing skipped).

## Open items

- PEC11R 3D model: open the footprint `RotaryEncoder_Bourns_Vertical_PEC11R-4xxxK-Sxxxx` in the footprint
  editor and press Alt+3. The pins must drop into the pads and the shaft must stand on the origin. If not,
  set offset/rotation in the footprint's 3D settings. The model shaft is 30 mm; the real one is 20 mm.
- Bourns states "Hand soldering: not recommended" for the PEC11R. It is a through-hole part; solder it
  quickly with a fine tip and leave a few seconds between pins so heat does not reach the plastic body.
- Hand checks H1-H3 (polyfuse, SM712, MSTBA) are done: see their rows in "Datasheet checks".
