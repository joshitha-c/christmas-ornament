## hrs spent: 1.5
# date: 26/12
### Journa1:
in this block,i started working on the main controller pcb . I selected the ESP32-S3-WROOM-1 as the main microcontroller and started setting up the usb c power input, including the cc resistors, input protection and sd protection circuit.i also worked on the 3.3v power regulation using the ap63203 buck converter to provide a stable supply to the controller.along with this, i added the esp32 reset and boot circuits, decoupling capacitors and native usb programming connections through gpio19,20.
<img width="1146" height="473" alt="image" src="https://github.com/user-attachments/assets/ad42aa8c-42e9-4837-9026-975acb89affe" />
<img width="561" height="358" alt="image" src="https://github.com/user-attachments/assets/faf5dcc8-24cb-4a1a-b561-66397621cc02" />
## hrs spent: 1
# date: 26/12
### Journa2:
in this part,i worked on adding the user interface components to the central controller pcb.i integrated the oled display using the i2c interface and added a rotary encoder for navigating through the different menus and adjusting settings like brightness and lighting modes.i also added dedicated buttons for switching modes, going back and pairing the ornaments. Along with these, i worked on the buzzer circuit for audio feedback and added status leds to indicate power, wireless communication, pairing and errors. I also planned the gpio assignments for all these components while making sure they didn't conflict with the connections from the previous phase. 
<img width="1032" height="735" alt="image" src="https://github.com/user-attachments/assets/cfc9e30d-07a5-4f07-ab93-b8fd2fab4f05" />
<img width="500" height="362" alt="image" src="https://github.com/user-attachments/assets/88398aee-0dd5-470f-861e-c0586e5b226b" />
## hrs spent: 2
# date: 26/12
### Journa3:
in this part, I worked on planning the wireless ornament node pcb , which will be used to control all 12 rgb leds in each ornament. i selected the ESP32-C3-MINI-1 as the main controller and planned to use ESP-NOW for wireless communication with the central ESP32-S3 controller.i also worked on the rgb led data interface, including a level shifter to convert the 3.3v signal from the ESP32-C3 to the 5V signal required by the WS2812B leds. Along with this, i planned the rechargeable li-ion battery system with usb c charging, battery protection, 3.3v regulation for the microcontroller and a separate 5v boost supply for the leds.i also considered battery voltage monitoring, programming connections, reset and boot circuits, and the gpio assignments. 
<img width="827" height="428" alt="image" src="https://github.com/user-attachments/assets/89a7532a-945f-4e88-8e63-88d651863331" />
<img width="621" height="412" alt="image" src="https://github.com/user-attachments/assets/4979f14e-bf63-4cbf-8567-c3cfb72e6f3a" />
<img width="1148" height="255" alt="image" src="https://github.com/user-attachments/assets/a963fd33-22e4-477d-8cb8-9660d6a3e77b" />
## hrs spent: 1.25
# date: 26/12
### Journa4:
in this part,i worked on completing the rgb lighting and led driver design for the ornament nodes.i planned the arrangement of 12 ws2812B addressable rgb leds on each node and connected them in a daisy chain configuration so that all the leds can be controlled through a single data signal from the esp32.i also worked on the 3.3v to 5v level shifting circuit using a 74ahct family buffer to make sure the led data signal is compatible with the WS2812B leds. along with this, I focused on the 5v led power distribution, including current requirements, bulk capacitance, decoupling capacitors and suitable power trace widths.i also considered voltage drops, brightness limitations and the overall power requirements of the 12 leds. 
<img width="1066" height="552" alt="image" src="https://github.com/user-attachments/assets/5cecba24-96b1-4860-ae2a-65b2bd1f9aa6" />
## hrs spent: 1
# date: 26/12
### Journa5:
in this part, i worked on integrating all the circuits developed in the previous phases and completing the pcb layouts.i brought together the different sections of the central controller, including the esp32,usb c power supply, oled display, rotary encoder, buttons, buzzer and status leds.i also integrated the ornament node circuits, including the esp32 c3, 12 WS2812B leds, battery charging, protection and power management circuits. 
<img width="746" height="737" alt="image" src="https://github.com/user-attachments/assets/3659d053-9ae0-4938-be18-8fe8206d88c2" />
<img width="1070" height="696" alt="image" src="https://github.com/user-attachments/assets/20362124-4c30-4c9f-bea1-8bf10a3203e9" />
## hrs spent: 1.25
# date: 29/12
### Journal6:
i had assigned the footprints all the parts by assigning it from the lscs.com website i had checked the parts with the footprints and then i had assigned it to them.
<img width="1650" height="883" alt="image" src="https://github.com/user-attachments/assets/aaea225c-c694-4fc7-8bb0-e84f0ec5d804" />
<img width="1647" height="875" alt="image" src="https://github.com/user-attachments/assets/904d35e9-6559-4fe0-bc89-0275dddc527e" />
<img width="1645" height="887" alt="image" src="https://github.com/user-attachments/assets/afea164e-6b0d-405a-94f0-ac55eca36507" />
## hrs spent: 2
# date: 29/12
### Journal7:
i started with the board shapes, since this is a christmas project.the controller is a tree with the ESP32-S3 as its trunk, and the ornament is a bauble with the ESP32-C3 in the cap. that puts both antennas right at a board edge. on the tree, usbc and the power parts sit at the bottom right,the reset, boot and uart parts at the bottom left, and the knob, buttons, status lights and buzzer go up the middle.on the bauble, the 12 leds run around the edge with the battery, charger and converters in groups inside the ring. i left wide, uneven gaps so it looks placed by hand.nothing was routed yet
<img width="903" height="676" alt="image" src="https://github.com/user-attachments/assets/c6953054-6703-4127-9722-d3b19736285a" />
<img width="663" height="642" alt="image" src="https://github.com/user-attachments/assets/f7bf2af6-1ee3-4fc8-a7ee-3760d7e96db5" />
<img width="477" height="472" alt="image" src="https://github.com/user-attachments/assets/84ece1d1-d84d-4b66-bf79-07379b804de6" />
<img width="452" height="500" alt="image" src="https://github.com/user-attachments/assets/6c485cf9-f6e1-4232-aed4-9a3dd027f7e5" />
## hrs spent: 2.5
# date: 31/12
### Journal8:
this part was all about power.both boards have 4 copper layers, with the second one kept as solid ground.on the controller i made wide copper areas from usbc through the fuse to the 3.3v regulator, and gave 3.3v a full layer of its own. the ornament needed more thought because the battery can supply close to 2a, so its power layer is split into four areas battery, system power, 3.3V, and a ring that feeds 5v to the leds.i kept the loops around both converters short, used several vias wherever the current is high, and finished the usb protection and the small local connections.
<img width="477" height="472" alt="image" src="https://github.com/user-attachments/assets/49048a02-0597-45bc-883c-d0c203744094" />
<img width="452" height="500" alt="image" src="https://github.com/user-attachments/assets/62385ed2-9d57-48f0-bc21-b6d7738d2a9c" />
## hrs spent: 2.5
# date: 31/12
### Journal9:
last came the signal tracks: the screen, knob, buttons and lights on the controller, and the led chain, usb, uart and battery sensing on the ornament. i first had the led data line running under the usb connector on the top side, so i moved it to the back to be safe.i also moved the two ornament screw holes, because they were hidden behind the battery.then i filled the ground copper and added the christmas artwork snowflakes, a stitched border, gold stars made from bare gold plated copper, and a merry christmas message on the back.the final check showed 0 errors and 0 missing connections on both boards. 2o warnings per board remain, only because the usb c outline touches the board edge, which is where that connector sits.
<img width="473" height="469" alt="image" src="https://github.com/user-attachments/assets/cdac0ed9-d840-494a-af41-f571708680ba" />
<img width="423" height="469" alt="image" src="https://github.com/user-attachments/assets/552d91c8-931f-4503-b814-aeb4cd599007" />
<img width="722" height="735" alt="image" src="https://github.com/user-attachments/assets/83228159-b825-4987-8e08-a51a2cd4518b" />
<img width="786" height="741" alt="image" src="https://github.com/user-attachments/assets/ede598cb-98dd-4f80-98a3-5383f5454e32" />
