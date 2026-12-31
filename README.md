# Smart Christmas Ornament Network

this is a smart wireless Christmas ornament system designed to control and synchronize multiple RGB ornaments using a central controller. It consists of one main controller and six wireless ornament nodes, with each ornament containing 12 individually addressable RGB LEDs. The project uses ESP32 microcontrollers and ESP-NOW communication to control lighting patterns across all the ornaments. It combines wireless communication, rechargeable battery management, RGB lighting, and user controls into a single integrated system with custom designed PCBs and Fusion 360 enclosures.

## Features

- ESP32-S3 based central controller for managing all six ornaments
- ESP32-C3 based wireless ornament nodes
- ESP-NOW wireless communication between the controller and ornaments
- 6 identical wireless ornament nodes
- 12 WS2812B addressable RGB LEDs on each ornament
- 72 individually addressable RGB LEDs across the complete system
- 3.3V to 5V logic level shifting for RGB LED data
- 1.3-inch SSD1306 OLED display for showing system information
- rotary encoder for menu navigation and settings adjustment
- dedicated buttons for mode selection, back and pairing
- buzzer for audio feedback
- status LEDs for power, wireless communication, pairing and errors
- rechargeable single-cell lithium-ion battery system for each ornament
- USB-C battery charging
- battery protection against overcharging, over-discharging and overcurrent
- 3.3V voltage regulation for the ESP32-C3
- 5V boost converter for powering the RGB LEDs
- battery voltage monitoring and low battery indication
- custom designed central controller and ornament node PCBs
- custom Fusion 360 designed enclosures for the controller and ornaments

## PCB Setup

- collect all components according to the BOM.
- solder the components onto the central controller and ornament node PCBs, starting with small SMD components and then larger components and connectors.
- check solder joints and use a multimeter to check for short circuits.
- power the central controller using a current limited power supply and verify the 3.3V voltage rail.
- verify the ESP32-S3 programming, reset and boot connections.
- test the OLED display, rotary encoder, buttons, buzzer and status LEDs.
- verify the USB-C power input and protection circuit.
- power an ornament node using a current limited power supply and verify the 3.3V and 5V voltage rails.
- verify the ESP32-C3 programming and wireless communication connections.
- test the USB-C battery charging circuit, battery protection and power management system before connecting the battery.
- verify the 5V boost converter and RGB LED power distribution.
- check the level shifter and test the data connection between the ESP32-C3 and WS2812B LEDs.
- test all 12 RGB LEDs on an ornament node and verify their individual addressing.
- upload the firmware to the ESP32-S3 and ESP32-C3 using the selected development environment.
- configure ESP-NOW communication and test pairing between the central controller and all six ornament nodes.
- test synchronized lighting patterns and different RGB effects across all ornaments.
- test the oled display, rotary encoder and buttons for controlling the lighting modes and settings.
- test battery voltage monitoring, charging status and low battery indication.
- verify battery operating time and power consumption under different LED brightness levels.
- assemble the central controller, ornament nodes and batteries inside their custom designed enclosures.
- perform final wireless, electrical, thermal and mechanical testing before normal operation.
# Bill of Materials
# StarCommand bill of materials

1 controller and 6 ornaments.

| Name | Quantity | Unit Price (USD) | Total Cost (USD) | Link | Distributor |
|---|---:|---:|---:|---|---|
| ESP32-S3-WROOM-1-N8 module | 1 | 4.4128 | 4.41 | [link](https://www.lcsc.com/product-detail/C2913198.html) | LCSC |
| ESP32-C3-MINI-1-H4X module | 6 | 3.1405 | 18.84 | [link](https://www.lcsc.com/product-detail/C41349510.html) | LCSC |
| AP63203WU-7 3.3V buck converter | 1 | 1.4485 | 1.45 | [link](https://www.lcsc.com/product-detail/C780769.html) | LCSC |
| BQ24074RGTR Li-ion charger | 6 | 2.1823 | 13.09 | [link](https://www.lcsc.com/product-detail/C54313.html) | LCSC |
| TPS63001DRCR 3.3V buck-boost converter | 6 | 1.5946 | 9.57 | [link](https://www.lcsc.com/product-detail/C28060.html) | LCSC |
| TPS61023DRLR 5V boost converter | 6 | 0.3765 | 2.26 | [link](https://www.lcsc.com/product-detail/C919459.html) | LCSC |
| SN74AHCT1G125DBVR level shifter | 6 | 0.1407 | 0.84 | [link](https://www.lcsc.com/product-detail/C7484.html) | LCSC |
| DW01A battery protection IC | 6 | 0.0250 | 0.15 | [link](https://www.lcsc.com/product-detail/C351410.html) | LCSC |
| FS8205A dual MOSFET | 6 | 0.0723 | 0.43 | [link](https://www.lcsc.com/product-detail/C908265.html) | LCSC |
| AO3401A P-MOSFET | 6 | 0.0795 | 0.48 | [link](https://www.lcsc.com/product-detail/C15127.html) | LCSC |
| MMBT3904 transistor | 1 | 0.0102 | 0.01 | [link](https://www.lcsc.com/product-detail/C20526.html) | LCSC |
| USBLC6-2SC6 USB ESD protection | 7 | 0.1681 | 1.18 | [link](https://www.lcsc.com/product-detail/C7519.html) | LCSC |
| 1N4148W diode | 1 | 0.0124 | 0.01 | [link](https://www.lcsc.com/product-detail/C81598.html) | LCSC |
| WS2812B-B/W RGB LED | 72 | 0.0863 | 6.21 | [link](https://www.lcsc.com/product-detail/C114586.html) | LCSC |
| KT-0603YG green LED 0603 | 8 | 0.0108 | 0.09 | [link](https://www.lcsc.com/product-detail/C2289.html) | LCSC |
| KT-0603Y yellow LED 0603 | 1 | 0.0107 | 0.01 | [link](https://www.lcsc.com/product-detail/C2287.html) | LCSC |
| KT-0603R red LED 0603 | 7 | 0.0078 | 0.05 | [link](https://www.lcsc.com/product-detail/C2286.html) | LCSC |
| USB-C 16P HRO TYPE-C-31-M-12 | 7 | 0.1888 | 1.32 | [link](https://www.lcsc.com/product-detail/C165948.html) | LCSC |
| JST SH 4-pin SM04B-SRSS-TB | 7 | 0.2286 | 1.60 | [link](https://www.lcsc.com/product-detail/C160404.html) | LCSC |
| JST PH 4-pin B4B-PH-SM4-TB | 1 | 0.2827 | 0.28 | [link](https://www.lcsc.com/product-detail/C160354.html) | LCSC |
| JST PH 2-pin S2B-PH-SM4-TB | 6 | 0.2055 | 1.23 | [link](https://www.lcsc.com/product-detail/C295747.html) | LCSC |
| EC11E18244AU rotary encoder with switch | 1 | 2.3900 | 2.39 | [link](https://www.lcsc.com/product-detail/C202365.html) | LCSC |
| TS-1187A-B-A-B push button | 17 | 0.0198 | 0.34 | [link](https://www.lcsc.com/product-detail/C318884.html) | LCSC |
| TMB12A03 3V active buzzer | 1 | 0.1968 | 0.20 | [link](https://www.lcsc.com/product-detail/C96222.html) | LCSC |
| BSMD1206-150-16V resettable fuse 1.5A | 7 | 0.0683 | 0.48 | [link](https://www.lcsc.com/product-detail/C883133.html) | LCSC |
| 2.2uH inductor FNR4030S2R2MT | 7 | 0.0791 | 0.55 | [link](https://www.lcsc.com/product-detail/C167869.html) | LCSC |
| 1uH inductor FNR4030S1R0MT | 6 | 0.0791 | 0.47 | [link](https://www.lcsc.com/product-detail/C167865.html) | LCSC |
| NCP18XH103F03RB 10k thermistor 0603 | 6 | 0.0332 | 0.20 | [link](https://www.lcsc.com/product-detail/C13564.html) | LCSC |
| 220uF 10V electrolytic capacitor VE-221M1ATR-0607 | 6 | 0.0680 | 0.41 | [link](https://www.lcsc.com/product-detail/C249495.html) | LCSC |
| 22uF 25V capacitor 0805 | 26 | 0.0425 | 1.11 | [link](https://www.lcsc.com/product-detail/C45783.html) | LCSC |
| 10uF 25V capacitor 0805 | 39 | 0.0194 | 0.76 | [link](https://www.lcsc.com/product-detail/C15850.html) | LCSC |
| 1uF capacitor 0603 | 7 | 0.0088 | 0.06 | [link](https://www.lcsc.com/product-detail/C15849.html) | LCSC |
| 100nF 50V capacitor 0603 | 107 | 0.0040 | 0.43 | [link](https://www.lcsc.com/product-detail/C14663.html) | LCSC |
| 10nF 50V capacitor 0603 | 2 | 0.0045 | 0.01 | [link](https://www.lcsc.com/product-detail/C57112.html) | LCSC |
| 100R resistor 0603 1% | 12 | 0.0014 | 0.02 | [link](https://www.lcsc.com/product-detail/C22775.html) | LCSC |
| 330R resistor 0603 1% | 10 | 0.0014 | 0.01 | [link](https://www.lcsc.com/product-detail/C23138.html) | LCSC |
| 1k resistor 0603 1% | 19 | 0.0015 | 0.03 | [link](https://www.lcsc.com/product-detail/C21190.html) | LCSC |
| 1.8k resistor 0603 1% | 12 | 0.0017 | 0.02 | [link](https://www.lcsc.com/product-detail/C4177.html) | LCSC |
| 4.7k resistor 0603 1% | 2 | 0.0014 | 0.00 | [link](https://www.lcsc.com/product-detail/C23162.html) | LCSC |
| 5.1k resistor 0603 1% | 14 | 0.0014 | 0.02 | [link](https://www.lcsc.com/product-detail/C23186.html) | LCSC |
| 10k resistor 0603 1% | 35 | 0.0014 | 0.05 | [link](https://www.lcsc.com/product-detail/C25804.html) | LCSC |
| 100k resistor 0603 1% | 12 | 0.0015 | 0.02 | [link](https://www.lcsc.com/product-detail/C25803.html) | LCSC |
| 470k resistor 0603 1% | 12 | 0.0016 | 0.02 | [link](https://www.lcsc.com/product-detail/C23178.html) | LCSC |
| 750k resistor 0603 1% | 6 | 0.0020 | 0.01 | [link](https://www.lcsc.com/product-detail/C23240.html) | LCSC |
| 1.3 inch OLED display module I2C 128x64 | 1 | 4.5100 | 4.51 | [link](https://www.amazon.in/Display-Monochrome-Electronics-Projects-Prototyping/dp/B0HDYH3J6H) | Amazon India |
| LP-503562 LiPo battery 3.7V 1200mAh | 6 | 5.8900 | 35.34 | [link](https://www.berrybase.de/en/lp-503562-lithium-polymer-lipo-battery-3.7v-1200mah-with-2-pin-jst-connector) | BerryBase |
| Controller PCB 4-layer 96x99mm green gold plated | 5 | 5.1400 | 25.70 | [link](https://cart.jlcpcb.com/quote) | JLCPCB |
| Ornament PCB 4-layer 88x99mm red gold plated | 10 | 3.7600 | 37.60 | [link](https://cart.jlcpcb.com/quote) | JLCPCB |
| Controller assembly, 2 boards minimum, estimate | 1 | 38.8300 | 38.83 | [link](https://jlcpcb.com/help/article/pcb-assembly-price) | JLCPCB |
| Ornament assembly, 6 boards, estimate | 1 | 47.3500 | 47.35 | [link](https://jlcpcb.com/help/article/pcb-assembly-price) | JLCPCB |
| Part loading fee for 60 part types, estimate | 60 | 1.5300 | 91.80 | [link](https://jlcpcb.com/help/article/pcb-assembly-price) | JLCPCB |
| | | **TOTAL** | **352.25** | | |
# Schematic
<img width="755" height="657" alt="image" src="https://github.com/user-attachments/assets/ac37ff81-264f-4bda-97d7-19c12d9176fd" />
<img width="1070" height="696" alt="image" src="https://github.com/user-attachments/assets/20362124-4c30-4c9f-bea1-8bf10a3203e9" />
# PCB
<img width="473" height="469" alt="image" src="https://github.com/user-attachments/assets/cdac0ed9-d840-494a-af41-f571708680ba" />
<img width="423" height="469" alt="image" src="https://github.com/user-attachments/assets/552d91c8-931f-4503-b814-aeb4cd599007" />

# 3D View
<img width="722" height="735" alt="image" src="https://github.com/user-attachments/assets/83228159-b825-4987-8e08-a51a2cd4518b" />
<img width="786" height="741" alt="image" src="https://github.com/user-attachments/assets/ede598cb-98dd-4f80-98a3-5383f5454e32" />

