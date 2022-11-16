## Three 40A/240V Relays RS485 Daisy-chainable HAT for Raspberry Pi
![](https://github.com/SequentMicrosystems/3relind-rpi/blob/main/res/3-rel1.jpg)

This card enables the Raspberry Pi to control heady duty, three phase industrial loads. Plugged into a Raspberry Pi, the card can be controlled from the I2C port using the Command Line, Python or Node-RED drivers. Stand-alone, the card can be installed on a DIN-Rail and controlled though the RS485/MODBUS port from any standard PLC.

Status LEDs show when relays are on or off. A power LED shows when power is applied. A push-button switch permits shutting down the Raspberry Pi without the use of a keyboard and monitor.

### COMPATIBILITY
The card is compatible with all Raspberry Pi versions from Zero to 4. This feature leaves the remaining 24 GPIOs available for the user.

### POWER REQUIREMENTS
The 3-RELAY card needs 12V to operate and has to be powered from it's own 2 pin pluggable connector. The relay coils are also powered from the 12V.  The card draws 10mA with all relays off. Each relay needs 80 mA to turn operate. An internal 12V to 5V power supply converter provides 5V and up to 2A for Raspberry Pi.

### STACKING MULTIPLE CARDS
Due to the large size of the 40A relays, the 3-RELAY cards cannot be stacked on top of each other. However, up to 32 cards can be daisy-chained using the RS485 port.

When multiple cards are used, a DIP switch located on the back of the board can be used to select the RS485 local address.

RS485 Daisy Chaining up to 32 cards


The five positions on the left select the daisy-chain position. The next two switches, when ON, connect the card directly to the serial port of the Raspberry Pi. The last switch is the RS485 terminator. Turn it on on the last card in the daisy-chain.

### REVERSE POWER SUPPLY PROTECTION
The board is protected to accidental reverse power supply with a 5.6A, 21 mOhm MOSFET which breaks the ground line if reverse power is applied. 

### RESET PUSH-BUTTON
Shutting down the Raspberry Pi by turning off the power can result in SD Card failure. To prevent this, a shutdown command needs to be used before power cut-off. But this requires a monitor, keyboard and mouse connected to the Pi. 

A momentary on push button installed at the edge of the board (upper left corner in the picture below) provides a convenient way to shut down the Raspberry Pi. The button is routed to pin 37 (GPIO 26) of Raspberry Pi. You need to write a script which monitors this pin, and if pressed for more than a desired time, issue the shut-down command.

The push-button can be used for other tasks as well, like turning on one or more relays.

### CARD LAYOUT
 3-RELAY Card Layout

![3rel_layout](https://user-images.githubusercontent.com/16224602/202045786-3063ffb8-8549-4cae-bbbc-0c9766f12b56.jpg)


### ELECTRICAL SPECIFICATIONS
 * Power Supply: 12V/8A pluggable connector with reverse polarity protection
 * Contact configuration: SPST-NO
 * Contact rating: 40A/277 VAC inductive load, 40A/VAC resistive load,  40A/30DC
 * On/off time: 20ms max each
 * Maximum operating frequency:
 * Electrical endurance: 600 cycles/hour, full load
 * Mechanical endurance: 18,000 cycles/hour, no load
 * Electrical life: 50,000 operations minim at 40A 277VAC
 * Mechanical life: 10,000,000 operations minim, no load

### MECHANICAL SPECIFICATIONS
3-RELAY Mechanical Specifications

![3rel_mechanical](https://user-images.githubusercontent.com/16224602/202047528-ec32ee8b-4be8-4c26-85f1-8ac21e0b7e50.jpg)