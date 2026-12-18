# Design decisions

One entry per decision. Fixed decisions are not reopened without asking Omar.
New entries are appended with the task that made them.

| ID | Decision | Reason (one line) | Rejected alternative |
|---|---|---|---|
| D-01 | MCU is the STM32G474RET6 (LQFP64) | It has three FDCAN controllers with CAN-FD, plenty of USARTs with hardware RS-485 driver-enable, and 128 KB RAM in a package that can be hand-soldered and probed. | STM32F4 (classic bxCAN only, no CAN-FD); STM32G0B1 (CAN-FD too, but a Cortex-M0+ at 64 MHz without FPU, against a Cortex-M4F at 170 MHz). |
| D-02 | External crystal (HSE) is mandatory | Every CAN node must agree on bit timing; the allowed clock error is small (well under 1 % in practice, tighter for the CAN-FD data phase), and the internal HSI16 is only trimmed to roughly ±1 % (check the exact figure in the G474 datasheet). | Running FDCAN from HSI. |
| D-03 | Power from USB-C 5 V only | One cable for power, debug shell and flashing keeps the bench simple; the board's load fits a 500 mA USB budget. | 24 V industrial input (needs a buck converter and protection, deferred). |
| D-04 | No galvanic isolation in rev A | Isolated transceivers and an isolated supply add cost and layout risk to a first board; bench testing shares ground with the PC anyway. | Isolated CAN / RS-485 transceivers (candidate for rev B). |
| D-05 | Pluggable 3-pin screw terminals for both buses (CAN_H/CAN_L/GND, A/B/GND) | Field devices use screw terminals; pluggable blocks let the board be unplugged without unscrewing wires. Separate GND gives the receiver a common-mode reference. | DB9 for CAN (not used on real field devices this project imitates); 2-pin terminals without GND. |
| D-06 | Three device profiles: pump motor drive (sprinkler room), battery management system (BMS), room climate sensor. Variables, scales and ranges fixed in task 3.1 | Three is enough to show a data model that is generic, not hard-coded to one device, without tripling the test effort. | One profile (does not prove the model is generic). |
| D-07 | KiCad for hardware | Free, open file format that diffs as text, and widely used, so the design can be shared and reviewed. | Altium / EasyEDA (licence or lock-in). |
| D-08 | STM32CubeIDE + standalone CubeMX for firmware | ST's own toolchain: pin and clock configuration in the `.ioc` file, HAL code generation, and a working ST-LINK debugger out of the box. | Plain Makefile/CMake + OpenOCD (more to set up and explain at the start). |
| D-09 | C11, no C++ | The common language for embedded jobs, and it keeps every line easy to explain in an interview. | C++ (classes and templates add things to explain without helping this design). |
| D-10 | FreeRTOS native API (not CMSIS-RTOS v2 wrapper) | The native calls (`xQueueSend`, `xTaskNotify`) are what interviewers and most codebases use; the wrapper adds a layer that hides them. | CMSIS-RTOS v2 API that CubeMX generates by default. |
| D-11 | HAL for peripheral access, with register bits named in comments for FDCAN and USART DE/RTO | HAL saves time on init code; the comments keep the register-level picture explainable. | Pure LL / register access (slower to write); bare HAL without comments (register knowledge lost). |
| D-12 | Board first, no Nucleo prototype phase | Omar's decision: build the real board directly. Consequence: bring-up must be careful and step-by-step. | Prototype on a NUCLEO-G474RE while the PCB is made. |

## Repository decisions (task 0.1)

| ID | Decision | Reason (one line) | Rejected alternative |
|---|---|---|---|
| D-13 | Python tools run from a project `.venv` managed by uv, dependencies pinned in `tools/requirements.txt` | Nothing global changes on the PC, and a fresh clone can rebuild the notes; the HIL tests will use the same venv. | Global python.org install with `pip install`. |
| D-14 | Fab outputs are tracked only under `hardware/fab/<rev>/`; Gerber/drill/position files elsewhere are ignored | The files actually sent to the fab are a record of what was built; stray exports are noise. | Ignoring all fab outputs, or tracking all of them. |
| D-15 | CubeMX `Drivers/` (HAL + CMSIS) and `.mxproject` are tracked | The repo then builds the same way whatever CubeMX/firmware-package version is installed later. Cost: a few MB. `.mxproject` to be revisited if its diffs get noisy. | Regenerating `Drivers/` from CubeMX on every clone. |
| D-16 | Tests split into `tests/unit/` (host, CMake + Unity) and `tests/hil/` (pytest against the board) | Two different tool chains and run conditions; keeping them apart keeps each build simple. | One mixed `tests/` folder. |

## Requirements decisions (task 0.2)

| ID | Decision | Reason (one line) | Rejected alternative |
|---|---|---|---|
| D-17 | Bus parameters a master may expect differently (Modbus address, baud rate, parity) are settings, not constants | A simulator adapts to the system under test, not the other way round. | Fixed address / baud / parity. |
| D-18 | Modbus baud 9600-115200, default 115200; parity even / odd / none+2 stop, default even; 8N1 as SHOULD | 115200 is the common top rate on PC dongles; even parity is the spec default; 8N1 is what many real masters use. | Spec default 19200 as factory baud. |
| D-19 | Modbus slave address 1-247, default 1 | Full legal slave range; 1 is the usual factory default. | Fixed address. |
| D-20 | CAN nominal rate 500 kbit/s only in rev A; CAN-FD 500 kbit/s / 2 Mbit/s | One rate keeps rev A focused; other rates only change bit timing and can be added later. | Selectable 125 / 250 / 500 / 1000 kbit/s. |
| D-21 | 11-bit CAN identifiers only | Keeps DBC and filters simple; 29-bit mostly matters for J1939, which is out of scope. | 29-bit support. |
| D-22 | Modbus function codes 03, 04, 06, 08 (sub-function 00), 16; each can be disabled in settings | Covers what masters use plus a ping; disabling lets the board imitate a device with a smaller function set. | Fixed function set. |
| D-23 | Settings persist across reset; active faults are cleared at reset | A board that comes back up still faulty is confusing on a bench; a clean reset is a safe default. | Persisting faults. |
| D-24 | Plan order: design the PCB, order it, design the firmware while it is made, bring it up, then write and test each firmware feature on the board before starting the next | Omar's decision: small steps, each one proven on real hardware before building on it. | Separate test-equipment ordering step up front; writing all firmware first and testing at the end. |
| D-25 | Test partners: a CANable 2.0-based USB-CAN FD adapter as the second CAN node, an isolated FTDI USB-RS485 adapter as the Modbus master; ordered together with the PCB (task 2.1) | Cheap (roughly 10-45 EUR each), open or well-documented, work with python-can / pymodbus for the HIL tests; isolation on RS-485 protects the PC. | PEAK PCAN-USB FD (excellent but several hundred EUR); a second home-made board as partner (more work, and a bug could be on either side). |
| D-26 | Components come from DigiKey, one order; Reichelt only for parts DigiKey does not stock | DigiKey has the far larger catalogue (specialised ICs like CAN-FD and RS-485 transceivers, STM32 variants), so it is the one most likely to supply the whole BOM; one order means one shipping cost and one delivery. Reichelt is a German fallback for what is missing. | Reichelt as primary (smaller range of specialised ICs); LCSC with fab assembly (Omar prefers the European distributors). |
| D-27 | Whole board hand-soldered by Omar: 0805 passives, leaded IC packages only (finest: LQFP 0.5 mm pitch), no leadless packages, no 0402 | Parts come from DigiKey/Reichelt rather than a fab assembly service, and hand assembly keeps the board repairable and reworkable during bring-up. | Fab assembly (needs parts shipped to or sourced by the fab); QFN parts (need hot air, joints cannot be inspected by eye). |

## Component decisions (task 1.1)

| ID | Decision | Reason (one line) | Rejected alternative |
|---|---|---|---|
| D-28 | 8 MHz HSE crystal (Jauch J49SMH, CL 12 pF) | Allows both 170 MHz and the 160 MHz / 80 MHz FDCAN clock plan; gm_crit 0.15 mA/V, below the G474's Gm_crit_max of 1.5 mA/V (the AN2867 rule when the datasheet gives Gm_crit_max). | 40 MHz crystal used directly for FDCAN: gm_crit grows with the square of the frequency, (40/8)^2 = 25 times, so the same crystal parameters would give about 3.7 mA/V, above the limit. |
| D-29 | Debug probe ST-LINK/V2-ISOL; board has a shrouded 2x10 2.54 mm ARM JTAG/SWD header | Omar's decision; isolated probe protects the PC; the 20-pin header matches its cable. | 6-pin header for a Nucleo's ST-LINK; 10-pin 1.27 mm Cortex header. |
| D-30 | OLED: Omar's own Joy-IT COM-OLED2.42 (2.42", 128x64, SSD1309 controller), driven over SPI | Omar already owns it; SPI is faster than I2C for full-screen updates. | I2C module. |
| D-31 | CAN transceiver TCAN1042HGVDR (alt. MCP2562FD, same pinout) and CAN ESD PESD2CANFD24U-TR (both replaced by D-33 and D-34); RS-485 THVD1410DR (alt. THVD1450DR); LDO TLV1117LV33DCYR (AP7361C-33E-13 preferred but out of stock) | Meet REQ-32/55/15 on datasheet values and are in DigiKey stock on 2026-12-06. | MCP2562FD as main part (88 in stock); NUP2105L, SN65HVD72/75, THVD1450 (out of stock); AMS1117 (dropout). |
| D-32 | STM32G474RET6 bought from Bürklin (article 51S2440), the only part not from DigiKey | Omar's decision: DigiKey has 0 in stock with a 52-week lead time (2026-12-06). First choice was Farnell; changed to Bürklin the same day (Omar). Same part, so D-01 stands and nothing on the board changes. Cost: a second order and a second shipping charge. | Waiting for DigiKey; desoldering the chip from a NUCLEO-G474RE; reopening D-01 for another MCU. |
| D-33 | CAN transceiver TI TCAN3413DR, supplied from the 3.3 V rail (VIO also 3.3 V); replaces the 5 V TCAN1042HGVDR. REQ-32 changed accordingly. | Task 1.1 review: a 5 V transceiver fed from VBUS sees 4.40 V − 0.19 V (fuse) = 4.21 V on a low-power USB port, below its 4.5 V minimum. The 3.3 V rail stays in 3.0–3.6 V for any legal VBUS. The TCAN341x meets the ISO 11898-2 dominant levels (1.5–3 V into 60 Ω) like a 5 V part, has the same SOIC-8 pinout and draws less (55 mA max dominant). Decided on Omar's instruction. | Keep TCAN1042 and require a high-power USB port (still only 60 mV margin before cable drop); a boost converter for a clean 5 V (extra parts and switching noise next to the CAN lines). |
| D-34 | CAN ESD diode Vishay VCAN36A2-03SHE3A18 (36 V standoff, 10 pF max); replaces PESD2CANFD24U-TR | Task 1.1 review: a 24 V supply miswired onto CAN_H/CAN_L sits at 24–28 V, where a 24 V TVS conducts and burns out. 36 V standoff survives it; breakdown 39 V min stays under the transceiver's ±58 V rating. Same SOT-23 pinout. Decided on Omar's instruction. | PESD2CANFD24U, ESDCAN24-2BLY (24 V standoff); Nexperia PESD2CANFD36 SOT-23 parts (0 stock); Littelfuse AQ36CANA (23 pF, 59 in stock). |

## Pin-planning decisions (task 1.2)

| ID | Decision | Reason (one line) | Rejected alternative |
|---|---|---|---|
| D-35 | CAN on FDCAN2 (PB12 RX, PB13 TX). PB8 carries no signal that can be high at reset: it is used only as BOOT0, pulled low (Omar's rule). | In LQFP64, FDCAN1 sits either on PA11/PA12 (USB, no alternative pins) or on PB8/PB9, where PB8 is BOOT0: the transceiver's RXD idles high and would boot the system bootloader at every reset. FDCAN2 has the same CAN-FD features. | FDCAN1 on PB8/PB9 with option bit `nSWBOOT0 = 0` (boot then depends on an option byte that a fresh or erased chip lacks); FDCAN3 (PA8/PB3/PB4 clash with MCO, SWO, UCPD pull-down). |
| D-36 | RS-485 on USART2 (PA2 TX, PA3 RX, PA1 hardware DE); OLED on SPI1 (PA5 SCK, PA7 MOSI, GPIO CS/DC/RES on PA4/PA6/PC4); encoder on TIM3 encoder mode (PC6/PC7), push on PC8; LEDs PC0-PC3; MCO on PA8; two debug GPIOs PB0/PB1 | Each is the only free, conflict-free option or the cleanest one: USART1's only DE pin is PA12 (USB); one RS-485 port is enough, so no second USART is reserved (Omar's choice); SPI2 collides with HSE or CAN, SPI3 (PC10/PC12) would work too, but SPI1's PA5/PA7 sit next to the other OLED pins (PA4/PA6/PC4) so the OLED lines route as one group; PB4/PB6 can carry the UCPD dead-battery pull-down after reset (switched on by a high level on PA9/PA10, DS12288 Table 12 note 6). Details in docs/pinout.md. | USART1 or UART4/5 for RS-485; SPI2/SPI3 for the OLED; TIM4 on PB6/PB7 for the encoder. |
| D-37 | TIM3 encoder in "Encoder Mode TI1" (counts channel A edges only): 2 counts per detent, 48 per turn with the PEC11R-4220K-S0024; firmware divides by 2 | Omar's choice. Both modes decode direction in hardware the same way; the only difference is resolution between detents, which a detented menu knob never uses. TI1 is the simpler setting and the CubeMX default. | "Encoder Mode TI1 and TI2" (4 counts per detent, 96 per turn). |

## Library decisions (task 1.2a)

| ID | Decision | Reason (one line) | Rejected alternative |
|---|---|---|---|
| D-38 | One project-local KiCad library (`hardware/lib/`: `simulator.kicad_sym`, `simulator.pretty/`, `3d/`), filled mostly by copying KiCad's official symbols, footprints and STEP models, with 3D paths rewritten to `${KIPRJMOD}/lib/3d/`. Parts KiCad lacks are drawn from the datasheet (TCAN3413DR symbol, PEC11R footprint). Hand-solder footprint variants wherever KiCad has one. | The project opens with all parts and models on any PC or fresh clone, independent of the installed KiCad version; official parts follow the KiCad library conventions and come with matching 3D models. | Referencing KiCad's global libraries (breaks when a library changes or is missing); downloading every part from SnapEDA / Ultra Librarian (mixed quality, login, each checked anyway). |


## Power and USB schematic decisions (task 1.3)

| ID | Decision | Reason (one line) | Rejected alternative |
|---|---|---|---|
| D-39 | Hierarchical schematic: the root sheet holds one block per sub-sheet ("Power & USB" now; MCU and interfaces in tasks 1.4/1.5). Rails cross sheets as power symbols (VBUS, +5V, +3V3, GND); signals cross as hierarchical labels and sheet pins (USB_DP, USB_DM). | The root page reads as a block diagram, and each sheet stays small enough to explain net by net. | One flat A3 sheet; global labels for signals (hide which sheet a signal comes from). |
| D-40 | USBLC6-2SC6 VBUS pin on +5V after the polyfuse; D+/D- pass through its channels and carry the same net name on both sides. | Behind the fuse, a sustained overvoltage makes F1 limit the clamp current and trip, so nothing burns up; in front of it, nothing would limit it. Limit: U3 is ESD protection only. Its 6 V breakdown equals U2's 6 V absolute maximum, so above about 6 V U2 and U3 are not guaranteed to survive. Same names keep the connection independent of the chip's internal I/O1/I/O2 link. | VBUS pin before the fuse (nothing limits a sustained clamp current). |
| D-41 | USB-C shield tied straight to GND; SBU1/SBU2 not connected. | Bench board that already shares ground with the PC (D-04): the low-impedance path is the simplest ESD return; SBU is only for alternate modes. | 1 MΩ ∥ 4.7 nF shield filter (helps against ground loops in installed equipment, not needed here). |
| D-42 | Power-rail test points TP1-TP4 (VBUS, +5V, +3V3, GND) sit on the power sheet; LED1 is the power LED (status LEDs continue from LED2). | Test points next to the rails they measure; TP1 − TP2 reads the fuse drop directly. | All test points on the interface sheet. |

## Overvoltage protection decisions (task 1.3a)

| ID | Decision | Reason (one line) | Rejected alternative |
|---|---|---|---|
| D-43 | Series overvoltage switch onsemi NCP360SNT1G (U6) between F1 and +5V: J1 VBUS → F1 → VBUS_FUSED (C5 1 µF 25 V) → U6 → +5V. EN tied to GND (always on), FLAG not connected. Accepted risks: (1) OVLO min 5.43 V is below the 5.5 V a USB-C source may give, so a rare chip can refuse a legal charger at 5.43–5.5 V (board stays off, harmless, task 4.1 measures the chargers used); (2) a running supply that steps up at about 1 V/µs or faster, from any normal level, can put up to about 0.9 V over 6.0 V on +5V for about 1 µs before U6 opens (1.5 µs max), with U3 clamping from 6.0 V; rises slower than about 0.1 V/µs stay under 6.0 V (worst case: 0.19 Ω switch resistance cold, C1 + C2 about 3 µF after DC bias; calc-power.md 11.6). | Closes the gap from task 1.3 (D-40): F1 reacts only to current, and no TVS fits the 0.5 V window between 5.5 V and U2's 6.0 V limit. OVLO max 5.9 V < 6.0 V; IN rated to 20 V; drop ≤ 0.11 V and 30 mW at 275 mA; TSOP-5 hand-solderable; 41,918 at DigiKey (2026-12-14). Details: calc-power.md section 11. | 5 V TVS diode (clamps near 9 V, burns up on a steady fault); NCP360SNAET1G (OVLO max 6.5 V); UDFN variants (not hand-solderable); FLAG to an LED (FLAG rated 7 V, input up to 20 V); no protection (status quo of 1.3). |

## MCU core schematic decisions (task 1.4)

| ID | Decision | Reason (one line) | Rejected alternative |
|---|---|---|---|
| D-44 | Crystal load capacitors C17 = C18 = 15 pF C0G 50 V, from C = 2 × (CL − Cs) with CL 12 pF and an estimated stray Cs of 5 pF | 14 pF calculated, 15 pF the nearest standard value (CL 12.5 pF); a wrong Cs guess costs about 26 ppm/pF, far inside the CAN budget, and MCO measures the real offset at bring-up. Details: calc-crystal.md | Cs = 10 pF from the DS12288 "rough estimate" (gives 4 pF, below its own 5-20 pF range); 12 pF capacitors (CL 11 pF, further off) |
| D-45 | No series resistor (REXT) between OSC_OUT and the crystal | Worst-case drive level 53 µW is below the crystal's recommended 100 µW; REXT would add to ESR and cut start-up margin | 0 Ω placeholder footprint for a later resistor |
| D-46 | VDDA and VREF+ directly on +3V3 with only the datasheet capacitor pairs (10 nF + 1 µF, 100 nF + 1 µF) | No analog peripheral is used; DS12288 3.11.1 says to tie VDDA to VDD then | 0 Ω link as a placeholder for a ferrite bead; ferrite bead now |
| D-47 | No RTC hardware: no 32.768 kHz crystal (PC14/PC15 unconnected), no backup battery; VBAT on +3V3 with 100 nF | No requirement needs calendar time or time-keeping across power loss; HSE/32 can clock the internal RTC while powered if ever needed | LSE crystal plus coin cell on VBAT |
| D-48 | PA9 and PA10 left unconnected (no 10 kΩ pull-downs) | Their only effect is the UCPD dead-battery pull-downs on PB4/PB6, which are unused, and CubeMX's init code disables them | 10 kΩ pull-downs on PA9/PA10 (task 1.2 review option) |
