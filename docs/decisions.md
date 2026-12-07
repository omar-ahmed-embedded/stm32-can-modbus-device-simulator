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
| D-33 | CAN transceiver TI TCAN3413DR, supplied from the 3.3 V rail (VIO also 3.3 V); replaces the 5 V TCAN1042HGVDR. REQ-32 changed accordingly. | Task 1.1 review: a 5 V transceiver fed from VBUS sees 4.40 V − 0.19 V (fuse) = 4.21 V on a low-power USB port, below its 4.5 V minimum. The 3.3 V rail stays in 3.0–3.6 V for any legal VBUS. The TCAN341x meets the ISO 11898-2 dominant levels (1.5–3 V into 60 Ω) like a 5 V part, has the same SOIC-8 pinout and draws less (55 mA max dominant). Decided by Claude on Omar's instruction. | Keep TCAN1042 and require a high-power USB port (still only 60 mV margin before cable drop); a boost converter for a clean 5 V (extra parts and switching noise next to the CAN lines). |
| D-34 | CAN ESD diode Vishay VCAN36A2-03SHE3A18 (36 V standoff, 10 pF max); replaces PESD2CANFD24U-TR | Task 1.1 review: a 24 V supply miswired onto CAN_H/CAN_L sits at 24–28 V, where a 24 V TVS conducts and burns out. 36 V standoff survives it; breakdown 39 V min stays under the transceiver's ±58 V rating. Same SOT-23 pinout. Decided by Claude on Omar's instruction. | PESD2CANFD24U, ESDCAN24-2BLY (24 V standoff); Nexperia PESD2CANFD36 SOT-23 parts (0 stock); Littelfuse AQ36CANA (23 pF, 59 in stock). |
