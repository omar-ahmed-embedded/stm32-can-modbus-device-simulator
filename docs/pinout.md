# Pinout, rev A (STM32G474RET6, LQFP64)

Which pin does what, the net name it gets on the schematic, and why it sits there.
The pin configuration itself is `firmware/firmware.ioc`; this file explains it. If the two ever
disagree, the `.ioc` is wrong or this file is out of date: fix one, then the other.

Alternate-function (AF) numbers come from the STM32CubeMX 6.18.1 pin database
(`STM32G474R(B-C-E)Tx.xml`, `GPIO-STM32G47x_gpio_v1_0_Modes.xml`), which is the data CubeMX
itself uses. Cross-check: DS12288 (STM32G474xB/xC/xE datasheet), LQFP64 pin table and the
alternate-function tables.

## 1. Pin table

Net names are the names used on the schematic (tasks 1.3 to 1.5) and in the CubeMX labels.
"Reset state" is what the pin does from power-up until firmware configures it (section 4).

| Pin | Port | Function | AF | Net name | Reset state | Reason |
|---|---|---|---|---|---|---|
| 5 | PF0-OSC_IN | HSE crystal in | — | HSE_IN | oscillator off | Only HSE pins (D-02, D-28) |
| 6 | PF1-OSC_OUT | HSE crystal out | — | HSE_OUT | oscillator off | Only HSE pins |
| 7 | PG10-NRST | Reset input | — | NRST | reset pin | Default NRST mode; reset button and SWD pin 15 |
| 8 | PC0 | GPIO output | — | LED_HEARTBEAT | analog (LED off) | Four free pins in a row for the LEDs |
| 9 | PC1 | GPIO output | — | LED_CAN | analog (LED off) | |
| 10 | PC2 | GPIO output | — | LED_MODBUS | analog (LED off) | |
| 11 | PC3 | GPIO output | — | LED_FAULT | analog (LED off) | |
| 13 | PA1 | USART2_DE | AF7 | RS485_DE | analog (floating) | USART2's only DE pin. Hardware DE (REQ-54) |
| 14 | PA2 | USART2_TX | AF7 | RS485_TX | analog | |
| 17 | PA3 | USART2_RX | AF7 | RS485_RX | analog | Internal pull-up enabled by firmware (section 3.2) |
| 18 | PA4 | GPIO output | — | OLED_CS | analog | Starts high (display deselected) once configured |
| 19 | PA5 | SPI1_SCK | AF5 | OLED_SCK | analog | SPI1, transmit-only master |
| 20 | PA6 | GPIO output | — | OLED_DC | analog | SPI1_MISO pin, free because the display never answers |
| 21 | PA7 | SPI1_MOSI | AF5 | OLED_MOSI | analog | |
| 22 | PC4 | GPIO output | — | OLED_RES | analog | Starts low (display held in reset) once configured |
| 24 | PB0 | GPIO output | — | DBG0 | analog | Timing marker to a test point (section 3.5) |
| 25 | PB1 | GPIO output | — | DBG1 | analog | Timing marker to a test point |
| 34 | PB12 | FDCAN2_RX | AF9 | CAN_RX | analog | FDCAN2, see section 2 |
| 35 | PB13 | FDCAN2_TX | AF9 | CAN_TX | analog | FDCAN2 |
| 36 | PB14 | GPIO output | — | CAN_STB | analog | Starts high (transceiver in standby) once configured |
| 38 | PC6 | TIM3_CH1 | AF2 | ENC_A | analog | Encoder mode needs CH1 and CH2 of one timer. External 10 kΩ pull-up + RC filter (section 3.5) |
| 39 | PC7 | TIM3_CH2 | AF2 | ENC_B | analog | External 10 kΩ pull-up + RC filter |
| 40 | PC8 | GPIO input, EXTI8 | — | ENC_SW | analog | Interrupt on both edges (press and release). External 10 kΩ pull-up + RC filter |
| 42 | PA8 | RCC_MCO | AF0 | MCO | analog | Clock out for REQ-24 / REQ-16; set to HSE (8 MHz) |
| 45 | PA11 | USB_DM | — | USB_DM | analog | USB has no other pins |
| 46 | PA12 | USB_DP | — | USB_DP | analog | USB has no other pins |
| 49 | PA13 | SWDIO | AF0 | SWDIO | SWDIO, pull-up | Debug, 20-pin header pin 7 (D-29) |
| 50 | PA14 | SWCLK | AF0 | SWCLK | SWCLK, pull-down | Debug, 20-pin header pin 9 |
| 56 | PB3 | SWO | AF0 | SWO | JTDO/SWO | Trace output, 20-pin header pin 13 |
| 61 | PB8-BOOT0 | BOOT0 input only | — | BOOT0 | sampled at reset | Nothing else on this pin (D-35); 10 kΩ pull-down + jumper to 3.3 V in task 1.4 |

Used: 30 of the 52 I/O pins (28 signal pins plus NRST and BOOT0). Power pins (VBAT, VDD,
VSS, VDDA, VSSA, VREF+) are wired in task 1.4.

### Unused I/O pins

PC13, PC14, PC15, PA0, PC5, PB2, PB10, PB11, PB15, PC9, PA9, PA10, PA15, PC10, PC11, PC12, PD2,
PB4, PB5, PB6, PB7, PB9: 22 pins. Leave them unconnected on the schematic (KiCad no-connect flag).
Firmware sets them to analog mode (lowest power, no floating-input current), which CubeMX does
with Project Manager > Code Generator > "Set all free pins as analog" (task 3.5).

Keep for later if a pin is needed after all: PB15, PC9, PA0, PC5, PB2. Avoid PB4 and PB6 (section 3.4), PB9 (section 2) and PC13 to PC15
(weak pins, see the "I/O port characteristics" notes in DS12288).

## 2. CAN on FDCAN2, and why PB8 carries nothing but BOOT0 (D-35)

In the LQFP64 package FDCAN1 can only use:

| FDCAN1 option | RX | TX | Problem |
|---|---|---|---|
| A | PA11 (AF9) | PA12 (AF9) | Taken by USB (no alternative USB pins) |
| B | PB8 (AF9) | PB9 (AF9) | PB8 is BOOT0 |

With factory option bytes (`nSWBOOT0 = 1`) the PB8 pin is read as BOOT0 at reset, and BOOT0 = 1
starts ST's system bootloader instead of the application (RM0440, "Boot configuration"). The CAN
transceiver's RXD output idles high, so FDCAN1_RX on PB8 would make every reset boot the wrong
program. Programming `nSWBOOT0 = 0` would hide the problem, but then booting depends on an option
byte that a fresh, erased or mis-programmed chip does not have.

**Rule (Omar):** PB8 carries no signal that can be high at reset. It is used only as BOOT0, pulled
low. CAN goes to FDCAN2:

| Controller | RX options | TX options | Verdict |
|---|---|---|---|
| FDCAN1 | PA11, PB8 | PA12, PB9 | Blocked (above) |
| FDCAN2 | **PB12**, PB5 | **PB13**, PB6 | **PB12 / PB13 chosen.** PB6 avoided (section 3.4) |
| FDCAN3 | PA8, PB3 | PA15, PB4 | Both RX pins are taken: PA8 is MCO, PB3 is SWO. (Of the TX pins, PA15 is free and PB4 is avoided, section 3.4) |

All three controllers have the same CAN-FD features, so no requirement changes. PB9 stays unused
as well, so FDCAN1 cannot be half-enabled by mistake.

*Verify (task 9.1, RM0440 FDCAN chapter and the G4 HAL source):* the FDCAN clock-divider register
`FDCAN_CKDIV` is shared by the three controllers. The HAL may write it only while initialising
FDCAN1. Its reset value is "divide by 1", which is the value we want, so FDCAN2 used alone should
be unaffected.

**Bonus from keeping BOOT0 clean:** with a jumper from BOOT0 to 3.3 V, reset starts ST's bootloader,
which on the STM32G47x supports USB DFU on PA11/PA12, clocked from HSI48 + CRS (ST AN2606 Rev 71,
Table 118).
That gives a way to reflash the board over USB if the SWD path ever fails.

## 3. Notes per function

### 3.1 Clock: HSE, MCO

- HSE 8 MHz crystal on PF0/PF1 (component-selection.md 3.2). Load capacitors in task 1.4.
- MCO on PA8 outputs the HSE directly (8 MHz) in the current `.ioc`. A frequency counter or
  scope on this pin checks the crystal (REQ-24). The other MCO pin option, PG10, is NRST: not
  usable.
- The `.ioc` carries a **provisional** clock tree so CubeMX has a valid configuration:

```
HSE 8 MHz / PLLM 2 = 4 MHz        PLL input, allowed 2.66 to 16 MHz (DS12288 Table 46)
4 MHz x PLLN 80   = 320 MHz       VCO, allowed 96 to 344 MHz
320 MHz / PLLR 2  = 160 MHz       SYSCLK (also AHB, APB1, APB2)
320 MHz / PLLQ 4  = 80 MHz        FDCAN kernel clock
HSI48             = 48 MHz        USB, trimmed by the CRS from USB start-of-frame packets
```

  The final choice between 160 MHz and 170 MHz is task 3.5's. Pins do not depend on it.

### 3.2 RS-485: USART2

| USART | TX | RX | DE | Verdict |
|---|---|---|---|---|
| USART1 | PA9, PC4, PB6 | PA10, PC5, PB7 | **PA12 only** | DE clashes with USB |
| USART2 | **PA2**, PA14, PB3 | **PA3**, PA15, PB4 | **PA1** | **Chosen**: all three pins free |
| USART3 | PB10, PC10, PB9 | PB11, PC11, PB8 | PB14 | Not used: its only DE pin, PB14, is CAN_STB. One RS-485 port is enough (D-36) |
| UART4 | PC10 | PC11 | PA15 | All free, but not needed: USART2 fits, and UART4's receiver timeout is unconfirmed (below) |

- **DE in hardware.** PA1 is USART2_DE (AF7), so the USART itself raises DE before the start bit
  and drops it after the last stop bit (RM0440 USART chapter, "RS485 driver enable": `USART_CR3.DEM`
  enables it, `DEP` sets polarity, `USART_CR1.DEAT` / `DEDT` set the lead and lag times). CubeMX
  mode: "Hardware Flow Control (RS485)". Satisfies the task 1.2 acceptance item.
- **Receiver timeout.** USART1 to 3 have the receiver timeout (`USART_CR2.RTOEN`, `USART_RTOR.RTO`)
  used for Modbus t3.5 (REQ-52). Whether UART4/5 have it too is not confirmed (*RM0440 USART
  chapter, "USART implementation" table*), which is one more reason to stay on USART2. The
  receiver timeout is not in the `.ioc`: CubeMX has no setting for it, so task 8.1 enables it in code.
- **RX pull-up.** PA3 has its internal pull-up enabled in the `.ioc`. If task 1.5 ties the
  transceiver's /RE to DE, the THVD1410 receiver output goes high-impedance while the board
  transmits. The pull-up then holds RX at idle (1), so the USART does not see false start bits.
- **For task 1.5:** decide /RE: tied to DE (no echo of our own frames) or tied to GND (receiver
  always on, own frames echoed back). No MCU pin is reserved for a separate /RE.

### 3.3 CAN: FDCAN2 and the transceiver standby pin

- CAN_TX (PB13) and CAN_RX (PB12) go to TCAN3413 pins 1 (TXD) and 4 (RXD).
- CAN_STB (PB14) goes to TCAN3413 pin 8 (STB). The transceiver has an internal pull-up on STB
  (component-selection.md 4.1), so while PB14 is still floating after reset the transceiver is in
  standby and does not drive the bus. The `.ioc` initialises PB14 high (standby). Firmware drives
  it low when FDCAN2 is ready (task 9.1).
- **Bit timing in the `.ioc`** (from the 80 MHz FDCAN clock, one time quantum tq = 12.5 ns):
  nominal prescaler 1, seg1 139, seg2 20, so 1 + 139 + 20 = 160 tq = 2 µs = 500 kbit/s with the
  sample point at 140 / 160 = 87.5 %. Data phase prescaler 1, seg1 29, seg2 10, SJW 10, so
  1 + 29 + 10 = 40 tq = 500 ns = 2 Mbit/s with the sample point at 30 / 40 = 75 % (REQ-20, REQ-22).
  Still to do: the nominal sync jump width (SJW) is CubeMX's default of 1 tq and should be about
  20 (= seg2) (task 9.1); the frame format is still classic CAN, so the data-phase values have no
  effect until it is set to FD with bit-rate switching, together with transmitter delay
  compensation (task 9.7). *Sample points: REQ-21 (87.5 % ± 2.5 %) and REQ-23 (75 %, allowed
  70-80 %, from CiA 601-3); cross-check against CiA 601-3 in task 9.1.*

### 3.4 Pins avoided on purpose: PB4 and PB6 (USB-C dead-battery pull-downs)

The G474 has a USB Type-C power-delivery block (UCPD). Its CC pins are PB6 (CC1) and PB4 (CC2).
After reset, a 5.1 kΩ "dead-battery" pull-down (Rd) can be active on these pins. It is switched on
by a high level on the dead-battery pins UCPD1_DBCC1 (PA9) and UCPD1_DBCC2 (PA10), and switched off
when firmware sets `PWR_CR3.UCPD1_DBDIS` (DS12288 Rev 6, Table 12, note 6). This board leaves PA9 and
PA10 free, so they float and the pull-down state is undefined until firmware disables it. CubeMX
does that in the generated init code (`HAL_PWREx_DisableUCPDDeadBattery()` in `HAL_MspInit`, from
the `.ioc` line `VP_SYS_VS_DBSignals.Mode=DisableDeadBatterySignals`). Avoiding PB4 and PB6 makes
the question harmless. Nothing on this board uses UCPD (USB-C CC is handled by the 5.1 kΩ resistors,
REQ-10), so these two pins are simply left free.

### 3.5 User interface and debug

- **OLED, SPI1 transmit-only master.** SCK PA5, MOSI PA7, plus GPIOs CS (PA4), D/C (PA6),
  RES (PC4). Module pins 7, 8, 15, 4, 16 (component-selection.md 6.1). SPI2 was rejected (its other
  SCK option is PF1, the crystal; its PB13 SCK is CAN_TX). SPI3 would also work (SCK on PC10,
  MOSI on PC12 or PB5, all free). SPI1 was picked because PA5 and PA7 sit next to the other OLED
  pins PA4, PA6 and PC4 (LQFP64 pins 20 to 24), so all five OLED lines leave the chip on one side
  and route as one short group. Speed is not a reason: SPI1 (on APB2) and SPI3 (on APB1) both get
  160 MHz here. Why an SPI at all: the SSD1309 display controller takes commands and pixel data
  over a serial bus, and D-30 chose SPI over I2C because it is faster for full-screen updates.
  Data size is 8 bits, the SSD1309's byte format.
  Prescaler in the `.ioc`: 160 MHz / 16 = 10 Mbit/s, a clock period of 100 ns. *Unsure: the
  related SSD1306 needs a period of at least 100 ns, so 10 Mbit/s may sit exactly at the SSD1309's
  limit. Checked in task 6.3; fallback /32 = 5 Mbit/s (one 1 KiB frame then takes 1.6 ms instead
  of 0.8 ms).*
- **Encoder, TIM3 encoder mode.** ENC_A PC6 = TIM3_CH1, ENC_B PC7 = TIM3_CH2 (both AF2). The
  `.ioc` sets "Encoder Mode TI1" (`TIM_ENCODERMODE_TI1`, D-37): the counter moves only on channel A's
  edges, and channel B's level gives the direction. 24 pulses per turn x 2 edges = 48 counts per
  turn, 2 per detent; the firmware divides by 2. ("TI1 and TI2" would count both channels:
  96 counts, 4 per detent. It adds resolution between detents only, which a menu knob doesn't use.)
  Input filter 15 on both channels: an edge counts only after 8 equal samples at fDTS/32,
  8 x 32 / 160 MHz = 1.6 µs, which drops short spikes (RM0440, TIM3 chapter, `TIMx_CCMR1.ICxF`;
  verify the table there). TIM4 on PB6/PB7 rejected (PB6, section 3.4). ENC_SW on PC8, external
  interrupt on both edges; `EXTI9_5_IRQn` is enabled in the NVIC at priority 5.
- **Encoder pull-ups.** The PEC11R's A, B and switch contacts connect the pin to the common
  terminal (GND) when closed and leave it open otherwise. An open input floats at a random level,
  so the counter would see false edges. Each of ENC_A, ENC_B and ENC_SW therefore gets an external
  10 kΩ pull-up to 3.3 V plus an RC filter (task 1.5). Closed contact: 3.3 V / 10 kΩ = 0.33 mA.
  External, not the MCU's internal pull-ups (about 40 kΩ, DS12288), because the filter capacitor
  is charged through the pull-up and a defined value is needed for its time constant. The `.ioc`
  enables no internal pull on these pins. *Filter values (Bourns suggests 10 kΩ + 10 kΩ + 10 nF in
  the PEC11R datasheet; verify there) are chosen in task 1.5.*
- **LEDs** PC0 to PC3, about 1.9 mA each (component-selection.md 6.2). The power LED sits on the
  3.3 V rail, not on a pin (REQ-17).
- **DBG0 / DBG1** (PB0, PB1): spare outputs to test points. Firmware sets one high at the start of
  an interrupt or task and low at the end, and a logic analyser shows the timing. Used by the
  response-time work (REQ-53, REQ-96). Our own addition.
- **SWD + SWO** on PA13, PA14, PB3 to the 20-pin header (component-selection.md 3.3). The CubeMX
  debug mode is "Trace Asynchronous Sw", which keeps PB3 as SWO. PA15 (JTDI) and PB4 (NJTRST) are
  free, because only SWD is used, not JTAG.

## 4. What every used pin does during reset

From power-up until `MX_GPIO_Init()` runs, every pin except the debug pins is in analog mode: no
drive, no pull. The external part on the other end must be safe in that state.

| Net | Pin state during reset | Other side | Safe? |
|---|---|---|---|
| CAN_TX | floating | TCAN3413 TXD, internal pull-up → recessive | Yes: bus not driven |
| CAN_STB | floating | TCAN3413 STB, internal pull-up → standby | Yes |
| CAN_RX | floating input | TCAN3413 RXD output drives it | Yes: MCU only listens |
| RS485_DE | floating | THVD1410 DE: 2 MΩ internal pull-down (SLLSEY3E, pin functions) | Yes. Task 1.5 still adds an external 10 kΩ pull-down, because 2 MΩ is weak against noise and the datasheet recommends 1 to 10 kΩ on enable lines |
| RS485_TX | floating | THVD1410 D | Driver is off while DE is low, so D does not matter |
| RS485_RX | floating input | THVD1410 R output | Yes: MCU only listens |
| OLED_RES / CS / DC | floating | SSD1309 module inputs | Display does nothing until initialised. Module pull-ups not documented |
| LED_* / DBG* | floating | LED via 680 Ω | LED off |
| ENC_A / ENC_B / ENC_SW | floating | Encoder contacts, external 10 kΩ pull-ups | Yes: inputs only, held high by the pull-ups |
| MCO (PA8) | floating | Test point only | Yes |
| HSE_IN / HSE_OUT | oscillator off | 8 MHz crystal | Yes: started by firmware |
| USB_DM / USB_DP | floating, no D+ pull-up | USB-C connector | Yes: the PC sees no device until firmware starts USB |
| SWDIO / SWCLK / SWO | debug functions with their reset pulls (DS12288 Table 12, note 5) | 20-pin debug header | Yes |
| BOOT0 (PB8) | read at reset | 10 kΩ to GND | Boots from flash (D-35) |

With the BOOT0 jumper fitted, ST's bootloader runs instead of our firmware and sets up its own
interfaces (AN2606, STM32G47x section). It may drive PA2 (USART2_TX): harmless, because RS485_DE
stays pulled low and the RS-485 driver stays off. It sets PB14 (its SPI2 MISO) high, which keeps the
CAN transceiver in standby. The other pins it claims (PA3, PA6, PA8, PC4, PC6 to PC9) only listen or
go to parts that are safe either way. *Pin list as read from AN2606 Rev 71; verify there.*

## 5. Checks done in task 1.2

- The `.ioc` was built with STM32CubeMX 6.18.1 in batch mode. Every pin and mode command returned
  OK. It was then loaded and saved again with no change to any pin, which means CubeMX found no
  pin conflict to fix.
- After loading, CubeMX recomputed the clock tree: SYSCLK 160 MHz, FDCAN 80 MHz, USB 48 MHz,
  MCO 8 MHz.
- Still to do by hand: open `firmware/firmware.ioc` in the CubeMX GUI and confirm the pinout view
  shows no red or orange pins and the clock tab no red fields.
