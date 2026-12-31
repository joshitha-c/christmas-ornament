#Smart Christmas Ornament Network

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

# Schematic

# PCB


# 3D View
# cad case

<!-- Add Fusion 360 enclosure images here -->
