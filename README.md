\# InkTime — Open Source Smartwatch



InkTime is a low-power, open-source smartwatch based on the Nordic nRF52840 SoC and a 1.54" e-paper display. The device is designed to operate for several weeks on a single charge while remaining practical for everyday use—eliminating the need for frequent charging or power-hungry always-on displays.

\---



\## Block Diagram



&#x20;                         ┌───────────────────────────────┐

&#x20;                         │        nRF52840 (U1)          │

&#x20;                         │       BLE/ANT MCU             │

&#x20;                         │                               │

&#x20;                         │  USB D+/D-    SPI    I2C      │

&#x20;                         │     │          │      │        │

&#x20;                         └─────┼──────────┼──────┼────────┘

&#x20;                               │          │      │

&#x20;                               │          │      │

&#x20;                               │          │      │

&#x20;                               │          │      ├───────────────► BMA423 (IC3)

&#x20;                               │          │      │                 Accelerometer

&#x20;                               │          │      │

&#x20;                               │          │      ├───────────────► MAX17048 (U\_Gauge)

&#x20;                               │          │      │                 Fuel Gauge

&#x20;                               │          │      │

&#x20;                               │          │      └───────────────► DRV2605 (IC4)

&#x20;                               │          │                        Haptic Driver

&#x20;                               │          │

&#x20;                               │          └──────────────────────► E-Ink Display (EPD)

&#x20;                               │                                 (Waveshare 1.54")

&#x20;                               │

&#x20;                               ├───────────────────────────────► Buttons

&#x20;                               │                                (SW\_UP / SW\_ENT / SW\_DN)

&#x20;                               │

&#x20;                               ├───────────────────────────────► RF Matching Network

&#x20;                               │                                 │

&#x20;                               │                                 └──► ANT1 (2.4 GHz)

&#x20;                               │

&#x20;                               └───────────────────────────────► SWD Debug (TC2030)



Power Section

─────────────



&#x20;USB-C (J4)

&#x20;    │

&#x20;    ▼

&#x20;ESD Protection

&#x20;    │

&#x20;    ▼

&#x20;BQ25180 (IC1)

&#x20;LiPo Charger

&#x20;    │

&#x20;    ▼

&#x20;LiPo Battery

&#x20;(3.7V / 250mAh)

&#x20;    │

&#x20;    ▼

&#x20;RT6160A (IC2)

&#x20;Buck-Boost Converter

&#x20;    │

&#x20;    ▼

&#x20;3.3V Rail ───────────────────────────────────────────────► All system components---



\## Bill of Materials



| Ref | Component | Value / Part | Package | Datasheet | JLC Parts |

|-----|-----------|--------------|---------|-----------|-----------|

| U1 | Nordic nRF52840 | nRF52840-QIAA | QFN-73 | \[Datasheet](https://infocenter.nordicsemi.com/pdf/nRF52840\_PS\_v1.7.pdf) | \[JLC](https://jlcpcb.com/partdetail/NordicSemiconductor-nRF52840QIAA/C190794) |

| IC1 | TI BQ25180 | LiPo Charger | DSBGA-9 | \[Datasheet](https://www.ti.com/lit/ds/symlink/bq25180.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=BQ25180) |

| IC9 | RT6160A | DC-DC Buck 3.3V | WSON-6 | \[Datasheet](https://www.richtek.com/assets/product\_file/RT6160A/DS6160A-00.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=RT6160A) |

| U3 | MAX17048G+T10 | Fuel Gauge | SOT-23-6 | \[Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX17048-MAX17049.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=MAX17048) |

| IC3 | BMA423 | Accelerometer | LGA-12 | \[Datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bma423-ds000.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=BMA423) |

| IC2 | DRV2605YZFR | Haptic Driver | DSBGA-12 | \[Datasheet](https://www.ti.com/lit/ds/symlink/drv2605.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=DRV2605) |

| D3 | USBLC6-2SC6Y | USB ESD | SOT-363 | \[Datasheet](https://www.st.com/resource/en/datasheet/usblc6-2.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=USBLC6-2SC6Y) |

| J4 | KH-TYPE-C-16P | USB-C Receptacle | SMD | — | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=TYPE-C-16P) |

| J1 | Molex 503480-2400 | 24-pin FPC | SMD | \[Datasheet](https://www.molex.com/en-us/products/part-detail/503480-2400) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=503480-2400) |

| J2 | TC2030-IDC | SWD Connector | THT | \[Datasheet](https://www.tag-connect.com/product/tc2030-idc-nl) | — |

| ANT1 | 2450AT18B100E | 2.4GHz Antenna | SMD | \[Datasheet](https://www.johansontechnology.com/datasheets/2450AT18B100E/2450AT18B100E.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=2450AT18B100E) |

| X1 | 32MHz Crystal | HFXO | SMD | — | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=32MHz+crystal) |

| X2 | 32.768kHz Crystal | LFXO | SMD | — | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=32.768kHz+crystal) |

| SW1-3 | EVP-AKE31A | Tactile Button | SMD | \[Datasheet](https://industrial.panasonic.com/cdbs/www-data/pdf/ATV0000/ATV0000CE5.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=EVP-AKE31A) |

| — | AKYGA LP502030 | 3.7V / 250mAh LiPo | — | \[Datasheet](https://www.tme.eu/Document/b9e12bf26ad0ba929a22ab5d58f022cd/AKY0106.pdf) | External |

| — | Waveshare WSH-12561 | 1.54" EPD Display | FPC-24 | \[Datasheet](https://www.tme.eu/Document/0ca57a8ffbcd57b5bca53252eb9d6ec3/WSH-12561.pdf) | External |

| — | DFRobot FIT0774 | Vibration Motor | Coin 10×2.7mm | \[Product page](https://www.tme.eu/ro/details/df-fit0774/motoare-dc/dfrobot/fit0774/) | External |

| Q3 | DMG2305UX | P-MOSFET | SOT-523 | \[Datasheet](https://www.diodes.com/assets/Datasheets/DMG2305UX.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=DMG2305UX) |

| Q4 | SI1308EDL | N-MOSFET | SC-70 | \[Datasheet](https://www.vishay.com/docs/73217/si1308edl.pdf) | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=SI1308EDL) |

| L5 | 68µH Inductor | EPD Boost | 0402 | — | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=68uH+0402) |

| L1 | 3.9nH Inductor | RF Matching | 0402 | — | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=3.9nH+0402) |

| L2 | 15nH Inductor | RF Matching | 0402 | — | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=15nH+0402) |

| L7 | 4.7µH Inductor | DC-DC Switching | 0402 | — | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=4.7uH+0402) |

| R9 | 10kΩ | TS/MR Pull-down | 0201 | — | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=10k+0201) |

| Various C | 100nF / 1µF / 10µF / 22µF | Decoupling | 0201 / 0402 | — | \[JLC](https://jlcpcb.com/parts/componentSearch?searchTxt=100nF+0201) |



\---



\## Hardware Description



\### Power Path



Power is supplied through the USB-C connector (J4). The BQ25180 (IC1) manages VBUS input and handles safe charging of the LiPo battery, supporting up to 1A charge current with configurable parameters via I²C.



The system is powered from the battery through the RT6160A (IC9), a high-efficiency buck-boost converter that regulates the input voltage (3.0–4.2V) to a stable 3.3V rail used across the entire board.



Battery monitoring is handled by the MAX17048 (U3), which communicates over I²C and provides accurate state-of-charge data to the MCU, eliminating the need for ADC-based measurements.



To reduce overall device thickness, the LiPo battery (AKYGA LP502030) is directly soldered to dedicated test pads instead of using a JST connector, saving approximately 2 mm in height.



\### Microcontroller



The nRF52840 (U1) serves as the central processing unit of the system. It features a 64 MHz Cortex-M4F core, integrated Bluetooth 5.0, and native USB support.



The design uses the QFN-73 package, which includes an exposed thermal pad connected to the ground plane through multiple vias for improved heat dissipation. The MCU operates from the 3.3V rail and is supported by 13 decoupling capacitors placed as close as possible to the power pins to ensure stable operation.



\### Display Interface



The 1.54" e-paper display (Waveshare WSH-12561) is connected via a 24-pin FPC connector (J1) located at the edge of the PCB. Communication is implemented using a 4-wire SPI interface along with additional control signals (DC, RST, BUSY).



One of the key advantages of the e-paper display is its extremely low power consumption, as it only draws current during refresh cycles and retains the image without continuous power.



Since the display requires higher voltages than the system rail, a dedicated boost circuit is used. This circuit (based on an N-MOSFET, inductor, and diode) generates the required voltages for proper panel operation. Additionally, a P-MOSFET is used as a high-side switch, allowing the MCU to completely disable display power when not in use.



\### Inertial Measurement Unit



The BMA423 (IC3) provides motion sensing capabilities, including step counting, activity detection, and wrist-raise recognition.



It communicates with the MCU via the I²C bus and includes an interrupt output connected to a GPIO pin, enabling it to wake the system from low-power states without continuous polling.



\### Haptic Feedback



Haptic feedback is implemented using the DRV2605 (IC2), which supports both ERM and LRA actuators. The device communicates over I²C and includes a built-in library of predefined vibration patterns.



This allows the MCU to trigger complex haptic effects with minimal processing overhead. The system uses a compact 10 mm coin-type vibration motor mounted within the enclosure.



\### Bluetooth and RF Design



Wireless communication is handled by the integrated 2.4 GHz radio within the nRF52840. The RF output is connected to a chip antenna through a π-type matching network composed of inductors and capacitors for impedance tuning.



The antenna is positioned at the edge of the PCB and requires a dedicated keepout area where no copper or signal traces are present. Ground planes on both PCB layers are interconnected using via stitching around the RF section to minimize interference and maintain signal integrity.



\### USB and ESD Protection



To protect the system from electrostatic discharge, a USBLC6-2SC6Y (D3) TVS diode array is placed between the USB-C connector and the MCU.



This component clamps voltage spikes before they reach sensitive circuitry. The USB-C interface also includes CC pull-down resistors (5.1kΩ) to correctly identify the device as a power sink capable of drawing up to 500 mA.



\### Debug Interface



Programming and debugging are performed via a TC2030-IDC (J2) Tag-Connect footprint. This interface exposes SWDIO, SWDCLK, SWO, and RESET signals, allowing connection to external debuggers such as J-Link without requiring a permanent connector.



Additional test pads are distributed across the PCB to provide access to key signals and power rails during development and testing.



\---



\## nRF52840 Pin Mapping



| Pin | Signal | Connected To | Notes |

|-----|--------|-------------|-------|

| P0.06 | SDA | BMA423, MAX17048, DRV2605, BQ25180 | Shared I²C data |

| P0.08 | SCL | BMA423, MAX17048, DRV2605, BQ25180 | Shared I²C clock |

| P0.11 | MOSI | EPD Display (J1) | SPI data to display |

| P0.12 | MISO | EPD Display (J1) | SPI data from display |

| P0.13 | SCK | EPD Display (J1) | SPI clock |

| P0.14 | CS\_EPD | EPD Display (J1) | SPI chip select |

| P0.15 | DC\_EPD | EPD Display (J1) | Data/Command select |

| P0.16 | RST\_EPD | EPD Display (J1) | Display reset |

| P0.17 | BUSY\_EPD | EPD Display (J1) | Display busy indicator |

| P0.02 | SW\_UP | SW1 (Up button) | Active low, internal pull-up |

| P0.03 | SW\_ENT | SW2 (Enter button) | Active low, internal pull-up |

| P0.04 | SW\_DN | SW3 (Down button) | Active low, internal pull-up |

| P0.29 | INT\_IMU | BMA423 (IC3) | Interrupt from IMU |

| P0.30 | EN\_EPD | Q3 gate | EPD power switch enable |

| P0.31 | EN\_HAP | DRV2605 IN/TRIG | Haptic trigger signal |

| P0.20 | D+ | USBLC6 → USB-C | USB data positive |

| P0.22 | D− | USBLC6 → USB-C | USB data negative |

| SWDIO | SWDIO | TC2030-IDC (J2) | SWD debug interface |

| SWDCLK | SWDCLK | TC2030-IDC (J2) | SWD debug clock |

| P0.18 | RESET | TC2030-IDC (J2) | Hardware reset |

| XC1/XC2 | HFXO | X1 (32MHz) | High-frequency crystal oscillator |

| XL1/XL2 | LFXO | X2 (32.768kHz) | Low-frequency crystal for RTC |



\---



\## Power Consumption (estimated)



| Mode | Current draw |

|------|-------------|

| Deep sleep (display static, BLE off) | \~10–15 µA |

| Active (BLE advertising, IMU polling) | \~3–5 mA |

| Display refresh (EPD update) | \~20–30 mA for \~2s |

| USB charging | up to 250mA (BQ25180 configured) |



With a 250 mAh battery and an average current consumption of approximately 0.5 mA—primarily in deep sleep with occasional display updates and BLE activity—the expected runtime is around 3 to 4 weeks between charges.

\---





