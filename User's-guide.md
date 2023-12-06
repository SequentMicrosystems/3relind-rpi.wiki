## General Description

![](https://github.com/SequentMicrosystems/3relind-rpi/blob/main/res/3-rel1.jpg)

The 3-RELAYS card is an expansion card for Raspberry Pi. The card is compatible with all Raspberry Pi
versions from Zero to 4. It can switch high power loads up to 40A and 240V. Daisy-chainable to 32 levels,
it offers a compact and inexpensive solution for adding up to 96 high load relays to your Raspberry Pi
project.
The card needs 12V power to operate and it provides the 5V required by Raspberry Pi. Two RS485
connectors allow the card to be daisy-chained up to 32 cards. The power and RS485 ports use pluggable
connectors. Status LEDs show when relays are on or off. Another LED blinks when power is applied to
the board.
A pushbutton permits the user to issue a command to Raspberry Pi or to shut it down (a script is
required for the desired application).
The 3-Relay card can be controlled from any standard PLC, without a Raspberry Pi, using the standard
MODBUS protocol.


## Features

* Three Heavy Duty RELAYS with status LEDs and NO contacts
* Pluggable Connectors, 26-16 AWG wires for 12V power and RS485
* Daisy-changeable to 32 cards through RS485 port
* Each relay can switch up to 40A and 240V
* Heavy duty, 40A/750V terminal block for output contacts
* RS485/MODBUS Port with TVS protection and dual connectors
* Reverse polarity power supply protection
* General purpose pushbutton
* LED indicators on each relay
* All mounting hardware included: stand-offs, screws and nuts
* DIN-Rail ready
* On-board resettable fuse
* Software self-test
* Command Line, Node-RED and Python Drivers

Due to the large size of the relays, only one card can be stacked on top of the Raspberry Pi. The 3-
RELAYS card use only the I2C port on the GPIO interface, leaving all the remaining 24 GPIO pins available
for the user.
Up to 32 3-RELAYS cards can be daisy-chained on the RS485 port.


## What's in Your Kit

1. 3-RELAYS Card for Raspberry Pi

![3rel_top](https://user-images.githubusercontent.com/16224602/202043809-975293e1-6fa8-4113-b1ab-9404857e0209.jpg)

2. Mounting hardware

![brass_mount](https://github.com/SequentMicrosystems/3relind-rpi/assets/63238534/15c62691-caa4-4f70-a41c-056a732a317c)

3. Mating connector plugs for power and RS485.

![3rel_plugs](https://github.com/SequentMicrosystems/3relind-rpi/assets/63238534/6984f63f-30f6-4141-a3ea-fa4236567597)

## Quick Start-up Guide

1. Plug your 3-RELAYS card on top of your Raspberry Pi and power up the system.
2. Enable I2C communication on Raspberry Pi using raspi-config.
3. Install the 3-RELAYS software from github.com:
  * ```~$ git clone https://github.com/SequentMicrosystems/3relind-rpi.git```
  * ```~$ cd /home/pi/3relind-rpi```
  * ```~/3relind-rpi$ sudo make install```
4. ```~/3relind-rpi$ 3relind```
The program will respond with a list of available commands.


## Warning

Using Raspberry Pi to switch high voltage loads can be hazardous to your health! Embark on such a
project only if you are sure you know what you are doing. The terminal block contacts are covered on
the top by a plastic guard, but are exposed on the bottom. Never attempt to handle a hot card. Switch
off all power before touching.


## Board Layout

![3rel_layout](https://github.com/SequentMicrosystems/3relind-rpi/assets/63238534/c7197c0b-0905-4e40-b231-67133e8d8ad2)

Your 3-RELAYS card comes with appropriate mounting hardware. Up to 32 3-RELAYS cards can be daisychained
to one Raspberry Pi or PLC using the RS485 port. Three LEDs indicate the status of their
respective relay. An LED is lit when the corresponding relay is energized. The General Purpose
Pushbutton GPB is connected to pin 37 of the Raspberry Pi GPIO connector (GPIO26). In order to use the
pushbutton you need to write a shell script to accomplish the desired function.
The relays have NO contacts brought out to the terminal block.


## Dip Switch Settings

A DIP switch is installed on the back of the card.

![3rel_dip_switch](https://github.com/SequentMicrosystems/3relind-rpi/assets/63238534/3bf2024a-dc44-4671-8945-3cb95814c77a)

The five left-most positions labeled 0-1-2-3-4 are used for selecting the position of the card in the RS485
daisy-chain. The next two positions (Tx and Rx) route the RS485 port to the Raspberry Pi or to the local
processor. In the ON position (up), the RS485 is controlled by the Raspberry Pi. Leave the switches off if
you want to control the card from a PLC using the MODBUS standard.
The right-most position installs a 120 ohms terminator resistor on the RS485 port. Turn this switch ON
(up) on the last card in the RS485 chain.


## Three-phase 25kW Heater Wiring

![3rel_heat](https://github.com/SequentMicrosystems/3relind-rpi/assets/63238534/c71b4c60-7366-45e8-8286-9a374d652cdb)

A single 3-RELAYS card can be used to control a three-phase 25KW heater, either from a Raspberry Pi or
from a PLC using the MODBUS protocol.


## Three-Phase 25kW Motor Wiring

![3rel_motor](https://github.com/SequentMicrosystems/3relind-rpi/assets/63238534/02ac6f2e-d751-4b88-8441-d2f921f718fc)

Usually a high power motor has two separate circuits: the main power and the soft start. The soft start
circuit is required to prevent the initial in-rush of current. This can be accomplished with two 3-RELAYS
cards, as shown in the following diagram:


## RS485 Daisy-Chain Wiring

![image](https://github.com/SequentMicrosystems/3relind-rpi/assets/63238534/f5b00194-de32-4ff0-a038-44f2fcbf6ba9)

Up to 32 3-RELAYS cards can be daisy-chained on the RS485 port and can control close to 1MW of
power. This is enough to power 1,000 residential homes in America, probably more in the rest of the
world.


## Power Requirements

The 3-RELAYS card requires an external +12V/1A power supply. An on-board 12V to 5V controller
provides up to 2A of power for the Raspberry Pi. No other power supply is needed.
The relay coils are powered at +12V
Raspberry Pi current consumption: 250 mA @ +5V (could be as high as 2A)
3-RELAYS Card current consumption: 10 mA @ +12V (all relays OFF)
250 mA @ +12V (all relays ON)
The connector which powers the 3-RELAYS card can supply up to 4A and is protected by a 1.1A
resettable fuse. If multiple cards are daisy-chained and powered by the same 12V supply, make sure the
power supply can provide enough current for all the cards.


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/3relind-rpi/assets/63238534/e45e509a-7a5f-4264-98b5-a11b5dbf64bb)

The 3-RELAYS card is compatible with any card manufactured by Sequent Microsystems and can be
mounted on top of any other card. If multiple cards are stacked, the 3-RELAY card has to be the last one
on the stack.


## Software Setup

The 3-Relay board occupies the I2C addresses 0x60
1. Have your Raspberry Pi ready with the latest OS.
2. Enable I2C communication:
```bash
~$ sudo raspi-config
```
  
![Enable_I2C_1](https://user-images.githubusercontent.com/16224602/202049261-d6db4076-4b30-4e27-a605-128bb7a7690d.jpg)

* Select Interface Options

![Enable_I2C_2](https://user-images.githubusercontent.com/16224602/202049334-0aea2842-d289-4f45-8695-87be3d4eed38.jpg)

* Select I2C

![Enable_I2C_3](https://user-images.githubusercontent.com/16224602/202049426-2bdd4e19-1fe0-4a84-a074-da0f5300d874.jpg)

* Select Yes

3. Install the 3relind software from github.com:
```bash
~$ git clone https://github.com/SequentMicrosystems/3relind-rpi.git
~$ cd /home/pi/3relind-rpi
~/3relind-rpi$ sudo make install
~/3relind-rpi$ 3relind
```
The program will respond with a list of available commands.
Type ```3relind -h``` for online help.

After installing the software, you can update it to the latest version with the commands:
```bash
~$ cd /home/pi/3relind-rpi
~/3relind-rpi$ git pull
~/3relind-rpi$ sudo make install
```
