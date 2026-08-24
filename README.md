# Custom-ESP32
Created a 4 layer, custom ESP32-C3 development board featuring USB-C connection, an onboard 3.3V regulator, and pin headers. To learn how to create this module I followed and learned from Pajopcb's youtube tutorials on the esp32. Link to his youtube channel: [Pajopcb](https://www.youtube.com/@PajoPCB)

In the hardware folder you will find the kicad files for my shcematic, pcb, and gerbers (that I used to order the board). In the docs folder you will find pictures of the board in real life and in the 3D kicad viewer, and a quick access pdf of the schematic used. 

In the future of this project if I were to order the board again and add a slight redesign, I would order longer pin headers (they don't snap into the board properly right now, have to use female to male pins instead), and I would add an led indicator for power being supplied to the board.

## Hardware Specs
* **Microcontroller:** ESP32-C3-WROOM-02
* **USB Interface:** Native USB-C for power
* **Voltage Regulator:** AP2112K-3.3V 
* **RTC:** External 32.768 kHz Crystal

## Getting started with board
1. Plug USB-C into your computer and dev board
2. Board should pop up as a new Serial COM port
3. In Arduino IDE set the board target to "ESP32C3 Dev Module"
4. Enable 'USB CDC On Boot: Enabled' (allows Serial.print() over USB-C port)

![Working Board](docs/manufactured-board.jpeg)

## License
* **Hardware:** CERN Open Hardware License Version 2 - Permissive (CERN-OHL-P)
* **Software:** MIT License

Note: There has been no software added to this project yet, but the manufactured boards will be used for esp32 software projects in the future.



