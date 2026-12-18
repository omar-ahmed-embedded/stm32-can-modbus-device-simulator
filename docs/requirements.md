# Requirements, rev A

What the rev A board and firmware must do. Every later task checks its work against this file.

## 1. Conventions

**IDs.** `REQ-xx`. An ID never changes and is never reused, even if its requirement is deleted
(the row stays, marked *deleted*). IDs are grouped in blocks so related requirements stay together:

| Block | Area |
|---|---|
| 01-09 | General |
| 10-19 | Power and board |
| 20-39 | CAN / CAN-FD |
| 40-59 | Modbus RTU / RS-485 |
| 60-69 | Device profiles |
| 70-79 | Fault injection |
| 80-89 | User interface and settings |
| 90-99 | Firmware quality |

**Priority.** MUST: rev A fails without it. SHOULD: wanted, rev A may ship without it if time runs
out. MAY: nice to have.

**Verify.** T = Test (measure or run something), A = Analysis (calculation or review on paper),
I = Inspection (look at board, schematic or code), D = Demonstration (show it working, no numbers).
The task that does the verification is named in brackets (task numbers from the project plan: PCB first, then firmware written and tested feature by feature).

**Guiding rule.** A simulator adapts to the system under test, not the other way round. Every bus
parameter a real master or tool might expect differently (Modbus address, baud rate, parity) is a
setting, not a constant.

## 2. General

| ID | Requirement | Prio | Verify | Notes |
|---|---|---|---|---|
| REQ-01 | The board simulates one industrial field device at a time, chosen from three profiles (REQ-60), on CAN / CAN-FD and Modbus RTU at the same time. | MUST | D (12.1) | Both buses serve the same data model. |
| REQ-02 | Faults can be injected on command, from the local UI and from the USB shell (REQ-70). | MUST | D (10.3, 10.5) | |
| REQ-03 | All requirements marked T are covered by a host unit test or a HIL test, or by a recorded measurement in `docs/captures/`. | MUST | I (12.2) | |

## 3. Power and board

| ID | Requirement | Prio | Verify | Notes |
|---|---|---|---|---|
| REQ-10 | The board is powered only from a USB-C receptacle at 5 V, with 5.1 kΩ Rd pull-downs on CC1 and CC2. | MUST | I (1.3) | Gives "Default USB Power" from any Type-C source. |
| REQ-11 | Total current drawn from VBUS is ≤ 300 mA in the worst case: CAN dominant at high bus load, RS-485 transmitting into 54 Ω, OLED fully lit, all LEDs on. | MUST | A (1.1, 1.3), T (4.1) | Worst case 275 mA in 1.1 (component-selection.md section 7), 8 % under the limit; the OLED figure (90 mA) needs measuring. USB 2.0 limit 500 mA. |
| REQ-12 | Capacitance placed directly on VBUS is ≤ 10 µF. | MUST | I (1.3, 1.6) | USB 2.0 inrush rule. Checked in 1.3a: C5 + C1 + C2 = 8.04 µF with +20 % tolerance (calc-power.md 5). |
| REQ-13 | VBUS has a resettable overcurrent fuse (polyfuse) and ESD protection; USB D+/D- have ESD protection. | MUST | I (1.3, 1.6) | |
| REQ-14 | The 3.3 V rail comes from a regulator whose dissipation at worst-case load stays inside its package rating with margin. | MUST | A (1.3) | 1.1 worst case: 0.54 W, 34 °C rise in SOT-223 with the OLED on 3.3 V; 0.36 W with the OLED on 5 V (component-selection.md 2.4). Checked in 1.3: calc-power.md 4.4, TJ 74 °C at 40 °C ambient (78 °C with a 5.5 V USB-C source). |
| REQ-15 | The 3.3 V rail stays within 3.3 V ± 3 % at worst-case load. | MUST | T (4.1) | Tolerance is our own choice; checked against the TLV1117LV datasheet in 1.1, refined in 1.3 (calc-power.md 4.3: 3.210 to 3.390 V). |
| REQ-16 | Test points exist for GND, 5 V, 3.3 V, CAN TX/RX, RS-485 TX/RX/DE, and MCO (clock out). | MUST | I (1.5, 1.6) | Needed for board-first bring-up (D-12). |
| REQ-17 | A power LED shows the 3.3 V rail is up. | SHOULD | I (1.3) | |
| REQ-18 | Both bus connectors are pluggable 3-pin screw terminals: CAN_H / CAN_L / GND and A / B / GND. | MUST | I (1.5) | D-05. |
| REQ-19 | Every bus line at a connector has ESD/transient protection. | MUST | I (1.5, 1.6) | |

## 4. CAN / CAN-FD

| ID | Requirement | Prio | Verify | Notes |
|---|---|---|---|---|
| REQ-20 | Classic CAN (ISO 11898-1) at a nominal bit rate of 500 kbit/s. | MUST | T (9.2) | Bit time 2 µs. Only rate in rev A. |
| REQ-21 | Nominal sample point 87.5 % (± 2.5 %). | MUST | A (9.2), T (9.2) | CiA recommendation. |
| REQ-22 | CAN-FD (ISO 11898-1:2015, "ISO CAN FD", not the older non-ISO variant) with 500 kbit/s arbitration and 2 Mbit/s data phase, using bit-rate switching (BRS). | MUST | T (9.8) | |
| REQ-23 | Data-phase sample point 75 % (allowed 70-80 %), transmitter delay compensation enabled. | MUST | A (9.8), T (9.8) | CiA 601-3. |
| REQ-24 | The CAN clock comes from the external crystal (HSE); the bit-timing tolerance analysis shows the oscillator error is inside the ISO 11898-1 limit. | MUST | A (9.2) | Limit for classic 500 kbit/s with the chosen timing: 0.49 %. Crystal (J49SMH): tolerance 30 + stability 30 + first-year aging 5 = 65 ppm = 0.0065 % (component-selection.md 3.2). |
| REQ-25 | Only 11-bit (standard) identifiers are sent and accepted. | MUST | T (9.2, 12.1) | 29-bit out of scope. |
| REQ-26 | Every frame sent matches the DBC file in `can/` (ID, DLC, byte layout, scaling, period). | MUST | T (9.6, 12.1) | DBC written in task 3.2. |
| REQ-27 | Periodic frames are sent within ± 10 % of their nominal period when no fault is active and the bus is not saturated. | MUST | T (11.2, 12.1) | Tolerance is our own choice. |
| REQ-28 | Command frames received from the bus can write model variables, as defined in the CAN map. | MUST | T (9.6, 12.1) | |
| REQ-29 | Transmit and receive error counters (TEC, REC) and the error state (active / passive / bus-off) are readable from the shell and shown on the UI. | MUST | D (9.4) | |
| REQ-30 | After bus-off the node recovers automatically following the ISO 11898-1 recovery sequence (128 × 11 recessive bits), and logs the event. | MUST | T (9.4) | |
| REQ-31 | A 120 Ω CAN termination can be switched in or out with a jumper. | MUST | I (1.5) | |
| REQ-32 | The CAN-FD transceiver is rated for at least 2 Mbit/s, runs inside its recommended supply range for any VBUS from 4.40 to 5.25 V, and has 3.3 V logic I/O. | MUST | I (1.1) | Changed in 1.1 (D-33): was "supplied at 5 V"; a 5 V part fed from VBUS falls below its minimum on a low-power USB port. Now TCAN3413 on 3.3 V. |

## 5. Modbus RTU / RS-485

| ID | Requirement | Prio | Verify | Notes |
|---|---|---|---|---|
| REQ-40 | The board is a Modbus RTU slave over 2-wire RS-485 (half duplex). | MUST | T (8.5, 12.1) | |
| REQ-41 | Baud rate is a setting: 9600, 19200, 38400, 57600, 115200. Default 115200. | MUST | T (8.2, 12.1) | Omar's choice of default. |
| REQ-42 | Parity is a setting: even (1 stop bit), odd (1 stop bit), none (2 stop bits). Default even. | MUST | T (8.2, 12.1) | Always 11 bits per character, per the serial-line spec. |
| REQ-43 | Parity "none with 1 stop bit" (8N1, 10 bits per character) is also offered. | SHOULD | T (12.1) | Not spec compliant, but many real masters use it. |
| REQ-44 | Slave address is a setting, 1-247. Default 1. | MUST | T (8.5, 12.1) | 0 = broadcast, 248-255 reserved. |
| REQ-45 | Requests to another address are ignored (no reply, no state change). | MUST | T (8.3, 12.1) | |
| REQ-46 | Broadcast (address 0) write requests (FC 06, 16) are executed and never answered. Broadcast read requests are ignored. | MUST | T (8.3, 12.1) | |
| REQ-47 | Supported function codes: 03 Read Holding Registers, 04 Read Input Registers, 06 Write Single Register, 08 Diagnostics (sub-function 00, Return Query Data), 16 Write Multiple Registers. | MUST | T (8.3, 12.1) | |
| REQ-48 | Each supported function code can be disabled in the settings. A disabled code is answered like an unsupported one (exception 01). Default: all enabled. | SHOULD | T (8.3, 12.1) | Lets the board imitate a device with a smaller function set. |
| REQ-49 | Request limits: FC 03 / 04 read 1-125 registers, FC 16 writes 1-123 registers. Outside that, exception 03. | MUST | T (8.3) | Modbus Application Protocol spec. |
| REQ-50 | Exception responses: 01 Illegal Function (unsupported or disabled code, unsupported FC 08 sub-function), 02 Illegal Data Address, 03 Illegal Data Value. | MUST | T (8.3, 12.1) | |
| REQ-51 | A frame with a wrong CRC, a parity error, or a gap > t1.5 between characters is discarded without reply. | MUST | T (8.3, 8.2) | Serial-line spec. |
| REQ-52 | End of frame is detected after t3.5 of silence: 3.5 character times up to 19200 baud, fixed 1.75 ms above 19200. | MUST | A (8.2), T (8.2) | Hardware receiver timeout, values in the table below. |
| REQ-53 | The reply starts ≤ 5 ms after the end of the request's t3.5 silence (except when the "late reply" fault is active). | MUST | T (8.5, 11.2) | Logic-analyzer capture. |
| REQ-54 | The transceiver driver is enabled by the USART hardware DE signal, and is released within 1 character time after the last stop bit. | MUST | T (8.2) | So the master's next request is not blocked. |
| REQ-55 | With the bus idle, open or shorted, the receiver outputs a defined idle (logic 1) level, by a true fail-safe transceiver or by bias resistors. | MUST | A (1.5), T (4.3) | |
| REQ-56 | A 120 Ω RS-485 termination can be switched in or out with a jumper. | MUST | I (1.5) | |
| REQ-57 | The RS-485 transceiver runs from 3.3 V. | MUST | I (1.1) | |

t3.5 values for REQ-52 (loaded into the USART receiver-timeout register, counted in bit times, rounded up):

| Baud | Character time (11 bits) | t1.5 | t3.5 | t3.5 in bit times |
|---|---|---|---|---|
| 9600 | 1.146 ms | 1.72 ms | 4.01 ms | 39 |
| 19200 | 0.573 ms | 0.86 ms | 2.01 ms | 39 |
| 38400 | 0.286 ms | 0.75 ms | 1.75 ms | 68 |
| 57600 | 0.191 ms | 0.75 ms | 1.75 ms | 101 |
| 115200 | 0.095 ms | 0.75 ms | 1.75 ms | 202 |

## 6. Device profiles

| ID | Requirement | Prio | Verify | Notes |
|---|---|---|---|---|
| REQ-60 | Three profiles: (a) pump motor drive in a sprinkler room, (b) battery management system (BMS), (c) room climate sensor. | MUST | D (12.1) | D-06. |
| REQ-61 | Every variable has a name, unit, integer scaling, min, max and default, as listed in `docs/profiles.md`. | MUST | I (3.1) | |
| REQ-62 | Variables change over time according to their behaviour (ramp, noise, state machine) defined in `docs/profiles.md`. | MUST | T (7.1) | Host unit test. |
| REQ-63 | The active profile can be changed from the UI and the shell without a reset. Both buses switch to the new profile's register map and CAN map. | MUST | T (12.1) | |
| REQ-64 | Every variable is readable over Modbus and CAN as defined in the register map and DBC. | MUST | T (12.1) | Maps in task 3.2. |
| REQ-65 | The BMS profile sends all 16 cell voltages in one CAN-FD frame (32 bytes). | MUST | T (9.8) | |

## 7. Fault injection

| ID | Requirement | Prio | Verify | Notes |
|---|---|---|---|---|
| REQ-70 | Every fault in `docs/faults.md` can be switched on and off from the UI and from the shell. | MUST | D (10.3, 10.5) | Catalogue written in task 3.3. |
| REQ-71 | Modbus faults: no response, bad CRC, late reply, exception response, wrong slave ID, truncated frame. | MUST | T (10.3, 12.1) | |
| REQ-72 | CAN faults: missing heartbeat, stale data, out-of-range value, wrong DLC, bus flood, forced bus-off. | MUST | T (10.5, 12.1) | |
| REQ-73 | A fault takes effect from the next frame after it is switched on, and stops from the next frame after it is switched off. | MUST | T (12.1) | |
| REQ-74 | Several faults can be active at the same time. | SHOULD | T (10.1) | |
| REQ-75 | While any fault is active, the fault LED is on and the OLED shows which ones. | MUST | D (7.7) | |
| REQ-76 | Active faults are cleared at every reset and power-up. | MUST | T (5.8, 12.1) | A board that comes back up still faulty is confusing. |

## 8. User interface and settings

| ID | Requirement | Prio | Verify | Notes |
|---|---|---|---|---|
| REQ-80 | A 128 × 64 OLED shows the active profile, live values, bus settings, bus status and active faults. | MUST | D (7.7) | |
| REQ-81 | A rotary encoder with push button navigates the menu: select profile, change settings, view values, toggle faults. | MUST | D (7.7) | |
| REQ-82 | The display reacts to an encoder step or press within 100 ms. | SHOULD | T (11.1) | Our own choice: below what feels laggy. |
| REQ-83 | LEDs: power (REQ-17), heartbeat (firmware alive), CAN activity, Modbus activity, fault. | MUST | D (4.3, 7.7) | |
| REQ-84 | A USB CDC (virtual serial port) shell offers the same functions as the UI: profile, settings, faults, read and write variables, bus status. | MUST | D (5.6) | |
| REQ-85 | Settings persist across reset and power loss: profile, Modbus address, baud rate, parity, enabled function codes. | MUST | T (5.8) | |
| REQ-86 | Stored settings carry a version and a CRC. If they are invalid (blank, corrupted, or power lost during a write), the defaults are loaded. | MUST | T (5.8) | |
| REQ-87 | A "restore defaults" command exists in the UI and the shell. | SHOULD | D (5.8) | |

## 9. Firmware quality

| ID | Requirement | Prio | Verify | Notes |
|---|---|---|---|---|
| REQ-90 | C11, compiled with `-Wall -Wextra` and no warnings in our own code. | MUST | I (3.5, 12.2) | |
| REQ-91 | No dynamic memory allocation after init. FreeRTOS objects are statically allocated. | MUST | I (12.2) | |
| REQ-92 | Pure logic (CRC, frame parsing, data model, fault engine) is in modules with no HAL includes and has host unit tests that pass. | MUST | T (3.2-3.5) | |
| REQ-93 | Every interrupt handler and shared variable has a comment naming which task/ISR touches it and how access is protected. | MUST | I (12.2) | |
| REQ-94 | HAL calls on FDCAN and USART DE / receiver timeout carry a comment naming the register bits they set. | MUST | I (12.2) | |
| REQ-95 | No task stack exceeds 80 % of its size (high-water mark) under worst-case fault load. | MUST | T (11.1) | 20 % margin is our own choice. |
| REQ-96 | A response-time analysis shows all deadlines (Modbus reply, CAN periods) are met under worst-case fault load. | MUST | A (11.2) | |
| REQ-97 | An independent watchdog resets the board if the firmware hangs. | SHOULD | T (11.1) | Added during planning, not in the original plan. |

## 10. Definition of done for rev A

Rev A is done when all of these hold:

1. Every MUST requirement passes, or has a recorded hardware defect with a workaround in the
   rev A errata (task 4.4).
2. The HIL suite (task 12.1) runs green against the board, for all three profiles and every fault.
3. Logic-analyzer captures exist in `docs/captures/` for: Modbus request/reply timing (REQ-52,
   REQ-53, REQ-54), CAN classic and CAN-FD frames (REQ-20, REQ-22), MCO clock (REQ-24), and the
   worst-case current measurement (REQ-11).
4. The README (task 12.3) explains how to build, flash and test.

## 11. Out of scope for rev A

| Item | Why not |
|---|---|
| Galvanic isolation | D-04. Candidate for rev B. |
| 24 V input | D-03. Candidate for rev B. |
| CAN nominal rates other than 500 kbit/s | Omar's choice. Only bit timing changes, so it is an easy firmware addition later. |
| 29-bit CAN identifiers | Not needed without J1939; keeps DBC and filters simple. |
| CANopen, J1939 | Higher-layer protocols, each a project of its own. |
| Modbus ASCII, Modbus TCP, Modbus master mode | Rev A is an RTU slave only. |
| Modbus function codes other than 03, 04, 06, 08/00, 16 | Answered with exception 01. |
| USB Power Delivery negotiation | 500 mA default USB power is enough (REQ-11). |
| Firmware update over CAN or RS-485 (bootloader) | Flashing is over SWD. |
| EMC or safety certification, enclosure | Bench tool, not a product. |
| Any functional-safety or certification claim | This is a simulator. It is not a fire-pump controller, sprinkler-system component, or battery protection device, and must never be used to control or protect real equipment. |
