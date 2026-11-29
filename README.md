# Rocket Avionics Flight Computer PCB (STM32F407)

![Rev A1 3D render](pcb_angle.png)

A custom 2-layer prototype Printed Circuit Board (PCB) designed in **KiCad** for competitive rocketry avionics and telemetry applications (TEKNOFEST Rocket Competition).

## Status

- Revision A1, design complete (all review items 1–23 in `eksikler.md` are fixed)
- 2026-11-26: the three critical review findings were fixed: the BNO055 SDA/SCL swap, the J3 pin order for the E220, and a separate 5 V rail for the E220. The full review is in `eksikler.md` (Turkish).
- 2026-11-27: two pyro (recovery) channels with arming and continuity sense were added (item 19).
- 2026-11-27: a 16 MiB on-board SPI flash (U6, W25Q128JVSIQ) was added for flight logging (item 20).
- 2026-11-27: battery voltage measurement on PA1 was added (item 21).
- 2026-11-28: power switch connector, PTC fuse, USB-C (USB FS on PA11/PA12), power and status LEDs and a buzzer were added (item 22).
- 2026-11-28: J1–J4 changed to Molex KK-254 friction-lock headers; assembly notes for staking C1/C2 and covering U4 were added (item 23).
- ERC: 0 errors, 0 warnings (KiCad 10.0.8, after the fixes)
- DRC (including schematic parity check): 0 errors, 0 unconnected items, 1 warning (KiCad 10.0.8, after the fixes). The warning is `lib_footprint_mismatch` on J11: its silkscreen was trimmed on purpose so it stops at the board edge. Since 2026-11-27 no check is set to ignore: the checks KiCad ignores by default (footprint filters and type, missing courtyard, track not centred on via, four-way junction, single global label, simulation model) are set to warning, and they also report 0.  There are no custom DRC rules: the J11 pad-to-hole exception written for the earlier GCT USB4105 land pattern was removed, because the HRO footprint passes without it.
- Gerber and drill files match the current board (rev A1, 2026-11-28): 2 layers, 1.6 mm, ENIG, 312 plated + 6 non-plated holes (see `Avionics_Flight_Computer_gerber.zip`)
- Not yet fabricated or tested. The bring-up and acceptance test procedure is in [`TEST_PROSEDURU.md`](TEST_PROSEDURU.md) (Turkish).

## Overview

This board serves as the central flight computer and sensor hub, integrating onboard inertial and barometric sensors with dedicated hardware communication interfaces for external GPS, high-g accelerometer, and long-range wireless telemetry modules.

## Board at a Glance

| Item | Value |
|---|---|
| Size | 109.5 x 72.5 mm |
| Layers | 2 (F.Cu / B.Cu), solid GND copper pour on both sides |
| Thickness | 1.6 mm |
| Mounting | 4 x M3 holes (3.2 mm, non-plated), 4.0 mm in from each board edge, on a 101.5 x 64.5 mm rectangle (centre to centre) |
| Design tool | KiCad 10.0 |

## Hardware Architecture & Key Components

- **Microcontroller:** STMicroelectronics **STM32F407VGTx** (ARM Cortex-M4, LQFP-100) with 8 MHz crystal, decoupling capacitors and VCAP network. BOOT0 is pulled to GND by R6 (10 kOhm), so the board boots from flash; a jumper on J6 pulls it to 3.3 V for the system bootloader.
- **Power Management:** power enters through J4 (VIN_RAW).
  - **J10 (JST-XH, PWR SW):** connector for an external power switch in series with the input (VIN_RAW → VIN_SW). Without a switch, fit a wire link.
  - **F1 (MF-MSMF250/16X-2, 1812):** 2.5 A resettable PTC fuse (VIN_SW → VIN_PROT)
  - **D2 (SS34):** reverse-polarity protection (VIN_PROT → VBAT)
  - **D3 (SMBJ15A):** TVS diode for voltage spikes
  - **C2 (100 uF / 63 V, Rubycon 63YXF100MEFC10X12.5):** input capacitor
  - **LM2596S-5 (U1):** step-down regulator, with L1 (33 uH), Schottky catch diode D1 and output capacitor C1 (220 uF), providing a **5 V** rail that feeds the E220 module on J3 and the LDO.
  - **AP7361C-33E (U5):** 1 A LDO in SOT-223 that makes the **3.3 V** logic rail from 5 V, with C16 (10 uF) at its input and C17 (10 uF) at its output. Order AP7361C-33E-13: the -33ER variant has a different pin order.
  - **Battery voltage sense:** VBAT (after D2) goes through a 100k/22k divider (R19/R20) to PA1 (ADC), with C25 (100 nF) filtering the ADC input. The ratio is 22/122 = 0.180, so 15 V reads as 2.70 V. Firmware: VBAT = V_ADC x 5.545.
  - **C18 (100 uF tantalum):** bulk capacitor next to J3 for the E220's transmit current peaks.
  - **Input voltage range: 7-12.6 V (2S-3S LiPo), absolute maximum 15 V.** D3 (SMBJ15A) is a unidirectional TVS with a 15 V standoff voltage, so a 4S LiPo (16.8 V) would make it conduct. A 4S build needs D3 changed to SMBJ18A (C2 is already rated 35 V). The schematic carries the same note next to the input stage.
- **Onboard Sensors (I2C1 bus with 4.7 kOhm pull-ups):**
  - **BNO055:** 9-axis absolute orientation IMU (LGA-28), COM3 tied to GND (I2C address 0x28)
  - **MS5611-01BA:** barometric pressure and altitude sensor (LGA-8), CSB tied to GND (I2C address 0x77)
- **On-board logging memory:** **W25Q128JVSIQ (U6)**, 16 MiB SPI NOR flash in SOIC-8 (208 mil) on SPI1, shared with J1. Its chip select is PE2 (FLASH_CS); R17 (10 kOhm) keeps CS high during reset, R18 (10 kOhm) pulls WP and HOLD up (standard SPI mode only), and C24 (100 nF) decouples VCC.
- **External Module Interfaces:**
  - **SPI1 Header (J1):** external high-g accelerometer (**H3LIS331DL**) (SPI1 is shared with the on-board flash U6)
  - **UART2 Header (J2):** **NEO-8M** GPS module
  - **UART3 Header (J3):** **E220-400T30D** LoRa wireless telemetry transceiver. The 7-pin header follows the module's own pin order (M0, M1, RXD, TXD, AUX, VCC, GND). VCC is on 5 V, and M0/M1/AUX are wired to MCU pins.
- **Recovery (pyro) outputs:** two low-side channels for parachute igniters.
  - **J7 (ARM):** an external arming switch between VBAT (after D2) and PYRO_V. With J7 open no igniter can be fired.
  - **Q1 / Q2 (AO3400A):** N-channel MOSFETs switching PYRO1_OUT / PYRO2_OUT to GND, driven from PE7 / PE8 through 100 Ohm gate resistors (R7/R8) with 100 kOhm pull-downs (R9/R10) so the gates stay off during reset.
  - **J8 / J9 (PYRO1 / PYRO2):** igniter connectors between PYRO_V and the MOSFET drain.
  - **Continuity sense:** each OUT node goes through a 100k/10k divider (R11/R13, R12/R14) to PC5 / PB0 (ADC). With the board armed, an intact igniter pulls OUT up to PYRO_V; an open igniter reads near 0 V.
  - **Arm sense:** PYRO_V through a 100k/10k divider (R15/R16) to PB1.
  - Pyro power traces (VBAT, PYRO_V, PYRO1/2_OUT) are 1.0 mm.
- **Programming / Debug:** SWD header (J5). NRST has a 10 kOhm pull-up and a 100 nF capacitor.
- **USB-C (J11, HRO TYPE-C-31-M-12):** USB 2.0 full-speed device on PA11/PA12 (OTG_FS, also usable for the STM32 DFU bootloader). U7 (USBLC6-2SC6) gives ESD protection on D+/D- and VBUS; R21/R22 (5.1 kOhm) pull CC1/CC2 down so a USB-C host supplies 5 V. D4 (PMEG4010CEH) feeds VBUS into the 5 V rail, so the board (without the E220 transmitting at full power) can run from USB on the bench.
- **Indicators:** D5 (green, R23 1 kOhm) shows the 3.3 V rail is up; D6 (yellow, R24 1 kOhm) is a status LED on PD12 (high = on).
- **Buzzer:** BZ1 (TMB12A05, 5 V active) is switched to GND by Q3 (AO3400A) from PD13 through R25 (100 Ohm), with R26 (100 kOhm) gate pull-down and D7 (1N4148W) flyback diode.
- **PCB Layout:** 2-layer stack-up with dual-sided solid GND pours. The VIN / switch-node power path uses 0.6 mm traces, the 5 V power path 1.0 mm (0.8 mm into U5) and the LDO output 0.5-0.8 mm. Signal traces, the LM2596 feedback line and the older parts of the 3.3 V net are 0.2-0.25 mm.

## Connector Pinout

| Connector | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 5 | Pin 6 | Pin 7 | Pin 8 |
|---|---|---|---|---|---|---|---|---|
| **J1** (SPI1) | 3.3V | GND | SPI1_SCK | SPI1_MOSI | SPI1_MISO | SPI1_CS | not connected | not connected |
| **J2** (UART2) | 3.3V | GND | UART2_RX | UART2_TX | | | | |
| **J3** (UART3 / E220) | E220_M0 | E220_M1 | UART3_TX | UART3_RX | E220_AUX | 5V | GND | |
| **J4** (power in) | VIN_RAW (to J10 / F1 / D2) | GND | | | | | | |
| **J5** (SWD) | 3.3V | SWDIO | SWCLK | GND | NRST | SWO | | |
| **J6** (BOOT0 jumper) | BOOT0 | 3.3V | | | | | | |
| **J7** (ARM switch) | VBAT | PYRO_V | | | | | | |
| **J8** (PYRO1) | PYRO_V | PYRO1_OUT | | | | | | |
| **J9** (PYRO2) | PYRO_V | PYRO2_OUT | | | | | | |
| **J10** (power switch) | VIN_RAW | VIN_SW | | | | | | |
| **J11** (USB-C) | standard USB-C receptacle: VBUS, D+/D-, CC1/CC2, GND (SBU not connected) | | | | | | | |

The top silkscreen prints a short name next to every connector pin (for example 3V3, GND, RX, TX, M0, AUX, DIO, CLK). Pin 1 is the square pad, and the footprint outline has a corner mark beside it. J6 open boots from flash (R6 pulls BOOT0 down); a jumper on J6 starts the STM32 system bootloader.

J1–J4 are Molex KK-254 vertical headers with a friction ramp (22-27-2081 / 2041 / 2071 / 2021). Their mates are the 22-01-30N7 housings (N = pin count) with 08-50-0114 crimp terminals; the lock holds the plug under vibration. J5 (SWD) and J6 (BOOT0) stay plain 2.54 mm pin headers, for bench use only: unplug them before flight.

**Assembly notes for flight:** stake the radial electrolytics C1 and C2 to the board with RTV silicone or epoxy. Cover the barometer U4 (MS5611) with a piece of opaque open-cell foam to shield it from light and airflow. The 8 MHz crystal is already an SMD part (ABM8), so it needs no staking.

UART directions are named from the STM32 side (UART2_TX is the MCU transmit line). J3 matches the E220-400T30D pin order, so J3.3 (UART3_TX) goes to the module's RXD and J3.4 (UART3_RX) comes from its TXD.

## MCU Pin Assignments

| Function | MCU pin |
|---|---|
| I2C1 SCL / SDA | PB6 / PB7 |
| SPI1 CS / SCK / MISO / MOSI | PA4 / PA5 / PA6 / PA7 |
| Flash (U6) CS | PE2 |
| UART2 TX / RX | PA2 / PA3 |
| UART3 TX / RX | PB10 / PB11 |
| E220 M0 / M1 (outputs) | PC10 / PC12 |
| E220 AUX (input, EXTI9) | PD9 |
| SWDIO / SWCLK / SWO | PA13 / PA14 / PB3 |
| PYRO1 / PYRO2 fire (outputs) | PE7 / PE8 |
| PYRO1 / PYRO2 continuity sense (ADC) | PC5 (ADC12_IN15) / PB0 (ADC12_IN8) |
| ARM sense (ADC) | PB1 (ADC12_IN9) |
| Battery voltage sense (ADC) | PA1 (ADC123_IN1) |
| USB FS D- / D+ | PA11 / PA12 |
| Status LED D6 (output) | PD12 |
| Buzzer (output) | PD13 |

Firmware should drive M0/M1 to the wanted E220 mode right after reset: both low is normal mode, and both high is configuration (sleep) mode. AUX low means the module is busy. Keep PE7/PE8 low from reset; fire a pyro channel only when ARM sense shows PYRO_V present and the continuity reading is in range.

## Renders

Rendered from the current Rev A1 board (2026-11-28).

| Top | Bottom |
|---|---|
| ![Top](pcb_top.png) | ![Bottom](pcb_bottom.png) |

## Repository Contents

- `Avionics_Flight_Computer_PCB.kicad_pro` - KiCad project file
- `Avionics_Flight_Computer_PCB.kicad_sch` - complete circuit schematic
- `Avionics_Flight_Computer_PCB.kicad_pcb` - 2-layer PCB layout
- `Avionics_Flight_Computer_PCB.pdf` - schematic in PDF form
- `Avionics_Flight_Computer_gerber.zip` - Gerber and drill files for fabrication
- `fabrication/` - BOM (`Avionics_Flight_Computer_BOM.csv`, grouped, with MPN and LCSC part numbers), JLCPCB assembly BOM (`Avionics_Flight_Computer_BOM_JLCPCB.csv`: Comment, Designator, Footprint, LCSC Part #) and pick-and-place file (`Avionics_Flight_Computer_CPL.csv`, JLCPCB format: Designator, Mid X, Mid Y, Layer, Rotation; all parts on top). The JLCPCB BOM and CPL list only the SMD parts (71 parts). The 13 through-hole parts (BZ1, C1, C2, J1–J10) are soldered by hand and are listed with their LCSC numbers in `Avionics_Flight_Computer_BOM_THT_hand_solder.csv`. The grouped BOM still lists every part. Check part rotations in the JLCPCB placement preview before ordering.
- `pcb_top.png`, `pcb_bottom.png`, `pcb_angle.png` - 3D renders
- `Connector_AFC.pretty/`, `fp-lib-table` - project footprint library (Molex KK-254 headers for J1–J4)
- `firmware/board_pins.h`, `firmware/board_pins.c` - STM32CubeF4 HAL pin setup for this board: pyro gates low first, E220 M0/M1 outputs (normal mode), AUX on EXTI9 with `e220_set_mode()` / `e220_is_busy()`, SPI CS lines high, LED/buzzer off, I2C1/SPI1/USART2/USART3/USB alternate functions and ADC inputs. Call `board_pins_init()` right after `HAL_Init()` and the clock setup.
- `eksikler.md` - design review findings and their fix status (Turkish)
- `TEST_PROSEDURU.md` - step-by-step bring-up and acceptance test procedure with a per-board result table (Turkish)

## Known Limitations (ideas for the next revision)

1. Decoupling capacitors C9 and C10 sit about 8 mm from the sensor supply pins, and C14 and C15 are not directly next to the MCU supply pins. Placement was limited by routing density.
2. The BNO055 runs from its internal oscillator. XIN32/XOUT32 are left open, so there is no external 32.768 kHz crystal to improve heading accuracy.
3. J1 shares SPI1 with the on-board flash U6 (CS on PE2) and still has a single chip-select line (PA4), so only one external SPI device fits on J1. Keep both CS lines high except for the device being addressed.
4. When a 2S pack is nearly empty (below about 6.5 V), the LM2596 drops out and the 5 V rail sags. The E220 keeps running down to 3.0 V, but its transmit power falls.
5. The input capacitor C2 is 100 uF. The LM2596 datasheet's typical application uses a larger value, so it can be increased in a later revision.
6. L1 is 33 uH. For the 5 V version at 12.6–15 V input, the LM2596 inductor selection chart (E·T ≈ 20–22 V·µs at about 1 A) suggests 47–68 uH. With 33 uH the ripple is about 0.6 A peak-to-peak, so the peak current is about 1.3 A at a 1 A load. That is well inside the 3 A switch limit and the SRR1260A-330M rating (AEC-Q200, 3 A), and the output ripple on C1 is about 50 mV. Below roughly 0.3 A the regulator runs in discontinuous mode, which the LM2596 handles. A 68 uH part in the same footprint (SRR1260A-680M) is an option if lower ripple is wanted; check its saturation current first. The voltage ratings are written in the schematic: C1 is 220 uF/25 V and C18 is 100 uF/10 V.

### Part Sourcing Notes (LCSC, checked 2026-11-28)

- C4/C5 27 pF uses FH 0805CG270J500NT (C1808, C0G 50 V ±5 %), which replaced the discontinued Samsung CL21C270JBANNNC (C8031).
- BNO055 (U3) is NRND at Bosch; buy enough for the planned builds.
- Replaced for stock: C2 → Rubycon 63YXF100MEFC10X12.5 (C88748, 100 uF/63 V, D10×12.5 mm, P5); R20 → UNI-ROYAL 0805W8F2202T5E (C17560); R23/R24 → UNI-ROYAL 0805W8F1001T5E (C17513); D6 → KENTO KT-0805Y (C2296, brighter than the old APT2012SYCK, check LED polarity in the JLCPCB preview).
- J11 USB-C changed from GCT USB4105-GF-A (C3020560, 0 stock) to Korean Hroparts TYPE-C-31-M-12 (C165948, about 377k in stock, Extended part). The connector was moved 0.365 mm towards the board edge and the USB fan-out next to it was rerouted. Check J11's rotation in the JLCPCB placement preview.
- W25Q128JVSIQ is also available as C113767.
