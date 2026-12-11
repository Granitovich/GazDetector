# Gas Detector PCB (`GazDetector`)
<img width="1043" height="899" alt="New Revision3D" src="https://github.com/user-attachments/assets/2bc96526-6957-44d1-b0c3-ff47f940e42b" />

A hardware platform designed for testing, characterizing, and operating resistive gas sensors (specifically supporting thermal cycling heaters such as the **AGS-16M**). Built around the **STM32G031F8P6TR** microcontroller, the board features PWM heater control, low-side heater current sensing via **INA199A2**, automated load-resistor switching via a **CD74HC4067M96** analog multiplexer, ambient temperature/humidity compensation with an **AHT20** sensor, and PC telemetry over **USB-UART (CH340N)**.

---

## Key Features

* **USB Type-C Power (`5V VBUS`):** `USB4105-GF-A` (`J1`) receptacle with `5.1 kOhm` CC1/CC2 pull-down resistors (`R17`, `R18`) for native Type-C power negotiation, regulated down to `+3.3V` via an `AMS1117-3.3` (`U2`) LDO.
* **PWM Heater Control & Current Sensing:** Low-side N-channel MOSFET `IRLML6244` (`Q1`) switching the heater (`Heater-` $\rightarrow$ `Q1` $\rightarrow$ `30 mOhm` shunt `R30` $\rightarrow$ `GND`), driven through a `220 Ohm` gate resistor (`R24`) and `10 kOhm` pull-down (`R25`). Includes a differential RC filter (`R31 = 10 Ohm`, `R32 = 10 Ohm`, `C9 = 47 uF`, $f_c \approx 169\,\text{Hz}$) feeding the `INA199A2DCKT` (`U6`) current-sense amplifier (`HEATER_CURRENT`).
* **Adaptive Sensor Measurement Stage:** 16-channel analog multiplexer `CD74HC4067M96` (`U3`) switching a logarithmic resistor array (`R1–R16`, spanning `100 Ohm` to `100 kOhm`) paired with a `20 kOhm` / `30 kOhm` voltage divider (`R20`, `R21`, `C5 = 100 nF`) to scale the `5V` sense signal (`ACH_IN`) safely into the `3.3V` ADC range.
* **Environmental Compensation:** On-board `AHT20` (`U5`) digital temperature and humidity sensor connected via `I2C` (`SENSOR_SCL`, `SENSOR_SDA`) with `4.7 kOhm` pull-up resistors (`R26`, `R27`).
* **PC Connectivity & Flashing:** Integrated `CH340N` (`U4`) USB-to-UART bridge for real-time telemetry, PC plotting, and UART bootloader updates, plus a dedicated 4-pin `SWD` header (`J6`) for debugging and initial firmware flashing.
* **Status Indication & Reset:** User status LEDs (`LED1–LED3`) with `330 Ohm` current-limiting resistors (`R19`, `R28`, `R29`, `LED_G`, `LED_R`) and a hardware reset button (`S1`, `NRESET`).

---

## Hardware Architecture & Key Components

| Subsystem | Designator | Component / Value | Description |
| :--- | :--- | :--- | :--- |
| **MCU** | `U1` | `STM32G031F8P6TR` (TSSOP-20) | Main controller handling PWM generation, 12-bit ADC sampling, I2C, UART, MUX addressing, and LED control |
| **USB-C & Power** | `J1`, `U2`, `R17–R18`, `C3–C4` | `USB4105-GF-A`, `AMS1117-3.3`, `5.1 kOhm`, `22 uF` | `5V` `VBUS` input, CC sink configuration, and `+3.3V` logic power regulation |
| **USB-UART Bridge** | `U4` | `CH340N` (SOIC-8) | Crystal-less USB-to-serial converter (`USB+/-` to `UART_TX` / `UART_RX`) |
| **Heater Switch** | `Q1`, `R24`, `R25` | `IRLML6244` (SOT-23), `220 Ohm`, `10 kOhm` | Low-side N-MOSFET for PWM thermal cycling of the sensor heater (`MOSFET_PWM`) |
| **Current Sense** | `U6`, `R30–R32`, `C6–C7`, `C9` | `INA199A2DCKT`, `30 mOhm` shunt, `2x10 Ohm`, `47 uF` | Differential input filter ($f_c \approx 169\,\text{Hz}$) and $50\,\text{V/V}$ current amplification (`HEATER_CURRENT`) |
| **MUX & Divider** | `U3`, `R1–R16`, `R20–R21`, `C5` | `CD74HC4067M96`, `20 kOhm` / `30 kOhm`, `100 nF` | Dynamic load-resistor selection and `5V`-to-`3V` ADC input scaling (`ACH_IN`) |
| **Climate Sensor** | `U5`, `R26–R27` | `AHT20`, `4.7 kOhm` | I2C temperature and relative humidity measurement for drift compensation |
| **Headers & UI** | `J2–J5`, `J6`, `S1`, `LED1–LED3` | `Heater+/-`, `Sense+/-`, `SWD`, `330 Ohm` | Gas sensor connections, SWD debug port, reset switch, and status indicators |

---

## `STM32G031F8P6TR` (`U1`) Pinout Overview

* **Heater Control & Sensing:** `MOSFET_PWM` (`PB9`), `HEATER_CURRENT` (`PB0/PB1/PB2/PA8`), `ACH_IN` (`PB7/PB8`).
* **Analog Multiplexer (`CD74HC4067M96`):** `MUX_S0` (`PA0`), `MUX_S1` (`PA1`), `MUX_S2` (`PA5`), `MUX_S3` (`PB3/PB4/PB5/PB6`), `MUX_EN` (`PA4`).
* **Communication, Debug & UI:** `UART_TX` (`PA2`), `UART_RX` (`PA3`), `SENSOR_SCL` (`PA11`), `SENSOR_SDA` (`PA12`), `LED_R` (`PA6`), `LED_G` (`PA7`), `SW_DIO` (`PA13`), `SW_CLK` (`PA14-BOOT0`), `NRST` (`NRST`).

---

## System Block Diagram

```text
                       +----------------------------+
                       |    USB Type-C Connector    |
                       |       (J1, USB4105)        |
                       +--------------+-------------+
                                      |
                     +----------------+----------------+
                     | VBUS (5V)                       | USB+/- (D+/D-)
                     v                                 v
        +-------------------------+       +-------------------------+
        |   Power: AMS1117-3.3    |       |     USB Bridge: U4      |
        |          (U2)           |       |         CH340N          |
        +------------+------------+       +------------+------------+
                     | +3.3V                           | UART_TX / UART_RX
                     +----------------+                v
                                      |    +------------------------+
                                      +--->|                        |
                                           |      CPU: U1           |
     +------------------------------------>|     STM32G031          |
     |              NRESET (Button S1)     |                        |<---+ SW_CLK / SW_DIO
     |                                     +----+---+---+---+---+---+    | (SWD Header J6)
     |                                          |   |   |   |   |        |
     |   MOSFET_PWM                             |   |   |   |   +--------+
     +------------------------------------------+   |   |   |
     |                                              |   |   +-----------------------+
     |   MUX_S0..S3, MUX_EN                         |   |                           | LED_G, LED_R
     +----------------------------------------------+   | I2C (SCL/SDA)             v
     |                                                  v                 +-------------------+
     |   ACH_IN, HEATER_CURRENT                +------------------+       |  LED Indicators   |
     +-----------------------------------------| Sensor: U5 AHT20 |       |   (LED1..LED3)    |
     |                                         +------------------+       +-------------------+
     |
     v
+-------------------------+        +--------------------------+        +--------------------------+
|       MUX: U3           |        |  Mosfet & Current Sense  |        |     ACH Gas Sensor       |
|       CD74HC4067        |        |   Q1 (IRLML6244) + U6    |        |    (J2, J3, J4, J5)      |
+------------+------------+        +------------+-------------+        +------------+-------------+
             |                                  |                                   |
             v                                  v                                   v
+-------------------------+        +--------------------------+        +--------------------------+
|   Resistor Array R1..R16|        |      Heater+ / Heater-   |        |      Sense+ / Sense-     |
|   + 20k/30k Divider     |        |   (PWM + 30 mOhm Shunt)  |        |   (Gas-Sensitive Layer)  |
+-------------------------+        +--------------------------+        +--------------------------+
```

---

## Operating Principle (Hardware + Firmware)

1. **Power-Up & Regulation:** Connecting a USB Type-C cable supplies `5V` (`VBUS`) via `5.1 kOhm` CC pull-downs (`R17`, `R18`). `AMS1117-3.3` generates `+3.3V` for the MCU, `CH340N`, and `AHT20`, while the heater and `CD74HC4067` operate from `5V` (`VBUS`).
2. **Thermal Cycling & Current Monitoring:** The MCU drives `Q1` (`IRLML6244`) with a PWM signal (`MOSFET_PWM`) to regulate heater power (e.g., high/low heating phases for sensors like `AGS-16M`). Voltage across the `30 mOhm` shunt (`R30`) passes through the `169 Hz` differential RC filter (`R31`, `R32`, `C9`) into `INA199A2` (`U6`), allowing the MCU to monitor heater current (`HEATER_CURRENT`) and detect open/short faults.
3. **Auto-Ranging Sensor Readout:** Because gas-sensitive layer resistance spans multiple decades, the firmware switches channels on `CD74HC4067M96` (`MUX_S0–S3`, `MUX_EN`) to match the active load resistor (`R1–R16`) to the sensor's impedance. The resulting voltage is scaled down by `R20/R21` (`20 kOhm` / `30 kOhm`) and sampled by the MCU ADC (`ACH_IN`) alongside ambient temperature/humidity readings from `AHT20`.
4. **PC Telemetry & Firmware Updates:** Processed sensor resistance, heater current, temperature, and humidity values are streamed via `UART` through `CH340N` to a PC for real-time logging and graphing. Firmware updates can be flashed via the `SWD` header (`J6`) or over USB using the STM32 UART System Bootloader.

---

## Manufacturing & Assembly Notes

* **PCB Stackup & Finish:** 2-layer FR-4 (`1.6 mm` thickness), HASL Lead-Free or ENIG surface finish.
* **Silkscreen Guidelines:** Minimum character height `0.76–1.0 mm` (`30–40 mil`) and minimum line width `0.15 mm` to ensure legibility during fabrication (e.g., NextPCB / JLCPCB).
* **BOM & Assembly:** All passive resistors and decoupling capacitors are standardized to `0805` footprints for straightforward hand soldering or automated SMT assembly.
