## hrs spent: 1.5
# date: 26/12
### Journa1:
in this block,i started working on the main controller pcb . I selected the ESP32-S3-WROOM-1 as the main microcontroller and started setting up the usb c power input, including the cc resistors, input protection and sd protection circuit.i also worked on the 3.3v power regulation using the ap63203 buck converter to provide a stable supply to the controller.along with this, i added the esp32 reset and boot circuits, decoupling capacitors and native usb programming connections through gpio19,20.
<img width="1146" height="473" alt="image" src="https://github.com/user-attachments/assets/ad42aa8c-42e9-4837-9026-975acb89affe" />
<img width="561" height="358" alt="image" src="https://github.com/user-attachments/assets/faf5dcc8-24cb-4a1a-b561-66397621cc02" />
## hrs spent: 1
# date: 26/12
### Journa2:
In this block, I worked on adding the user interface components to the StarCommand central controller PCB. I integrated the OLED display using the I2C interface and added a rotary encoder for navigating through the different menus and adjusting settings like brightness and lighting modes. I also added dedicated buttons for switching modes, going back and pairing the ornaments. Along with these, I worked on the buzzer circuit for audio feedback and added status LEDs to indicate power, wireless communication, pairing and errors. I also planned the gpio assignments for all these components while making sure they didn't conflict with the connections from the previous phase. Finally, I updated the schematic and PCB layout and checked the component footprints, connections and overall circuit organization.
<img width="1032" height="735" alt="image" src="https://github.com/user-attachments/assets/cfc9e30d-07a5-4f07-ab93-b8fd2fab4f05" />
<img width="500" height="362" alt="image" src="https://github.com/user-attachments/assets/88398aee-0dd5-470f-861e-c0586e5b226b" />
## hrs spent: 2
# date: 26/12
### Journa3:
In this block, I worked on planning the wireless ornament node PCB for StarCommand, which will be used to control all 12 RGB LEDs in each ornament. I selected the ESP32-C3-MINI-1 as the main controller and planned to use ESP-NOW for wireless communication with the central ESP32-S3 controller. I also worked on the RGB LED data interface, including a level shifter to convert the 3.3V signal from the ESP32-C3 to the 5V signal required by the WS2812B LEDs. Along with this, I planned the rechargeable Li-ion battery system with USB-C charging, battery protection, 3.3V regulation for the microcontroller and a separate 5V boost supply for the LEDs. I also considered battery voltage monitoring, programming connections, reset and boot circuits, and the GPIO assignments. The main focus of this block was to plan a compact and reusable ornament node PCB that can be replicated six times and communicate wirelessly with the central controller.
<img width="827" height="428" alt="image" src="https://github.com/user-attachments/assets/89a7532a-945f-4e88-8e63-88d651863331" />
<img width="621" height="412" alt="image" src="https://github.com/user-attachments/assets/4979f14e-bf63-4cbf-8567-c3cfb72e6f3a" />
<img width="1148" height="255" alt="image" src="https://github.com/user-attachments/assets/a963fd33-22e4-477d-8cb8-9660d6a3e77b" />
## hrs spent: 1.25
# date: 26/12
### Journa4:
In this block, I worked on completing the RGB lighting and LED driver design for the StarCommand ornament nodes. I planned the arrangement of 12 WS2812B addressable RGB LEDs on each node and connected them in a daisy-chain configuration so that all the LEDs can be controlled through a single data signal from the ESP32-C3. I also worked on the 3.3V to 5V level-shifting circuit using a 74AHCT-family buffer to make sure the LED data signal is compatible with the WS2812B LEDs. Along with this, I focused on the 5V LED power distribution, including current requirements, bulk capacitance, decoupling capacitors and suitable power trace widths. I also considered voltage drops, brightness limitations and the overall power requirements of the 12 LEDs. Finally, I planned the PCB placement and routing to keep the data connections reliable and the power delivery stable. This block mainly focused on making the RGB lighting system reliable and ensuring that each ornament can properly control all 12 LEDs without putting unnecessary load on the microcontroller or power supply.
<img width="1066" height="552" alt="image" src="https://github.com/user-attachments/assets/5cecba24-96b1-4860-ae2a-65b2bd1f9aa6" />
## hrs spent: 1
# date: 26/12
### Journa5:
In this block, I worked on integrating all the circuits developed in the previous phases and completing the PCB layouts for StarCommand. I brought together the different sections of the central controller, including the ESP32-S3, USB-C power supply, OLED display, rotary encoder, buttons, buzzer and status LEDs. I also integrated the ornament node circuits, including the ESP32-C3, 12 WS2812B LEDs, battery charging, protection and power management circuits. 
<img width="746" height="737" alt="image" src="https://github.com/user-attachments/assets/3659d053-9ae0-4938-be18-8fe8206d88c2" />
<img width="1070" height="696" alt="image" src="https://github.com/user-attachments/assets/20362124-4c30-4c9f-bea1-8bf10a3203e9" />
