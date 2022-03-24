# SUR40 Pinouts

This page aims to document as many of the pinouts in the SUR40 unit as possible. 

## General VIP overview

Here's a general overview of the VIP Board with its different (so far identified) interfaces and components documented.

![Image showing a general overview of the Visual Input Processor board with all so far identified interfaces and components](https://github.com/hutchx86/sur40-kb/blob/066ac66d9e029af2a21fac46009a2e12cc4bbf7e/pictures/pinouts/VIP_general_overview.jpg)

## Visual Input Processor Board pinouts

### FPGA SPI Flash pinout:

This flash chip holds the FPGA Bitstream, as well as calibration data for touch input. It is a 16-pin package. 
This particular one is 64Mbit/8MB.

![Image showing the pinouts needed to dump/erase/flash the integrated SPI flash chip that holds the FPGA bitstream as well as calibration data.](https://github.com/hutchx86/sur40-kb/blob/103cae3abb0491c95d3c403635210f13bbd031f4/pictures/pinouts/VIP_SPI_header_pinout.jpg)

### VIP_Board connection to the internal PC:

This internal cable connects the Visual Input Processor Board to the internal computer in the SUR40 unit. 
I've tested connecting the VIP to an external PC by hooking up the USB Data lines as well as one of the ground lines (tested with 4 Orange).
I'm not sure why there are two GND lines, one might change it's state on certain conditions, which I have not tested yet. I tested all the pinouts with the VIP powered off, except for 10 White which seems to be the power on sense line. 

![Image showing the pinouts that connect the Visual Input Processor Board to the internal computer.](https://github.com/hutchx86/sur40-kb/blob/93741891d1c042a63a3f4c645e23776cc695fc43/pictures/pinouts/VIP_PC_pinout.jpg)

### Wiring the SUR40 up to an external PC

To connect the unit's Visual Input Processor to an external computer, simply connect the USB Data lines, as well as a ground line to a sacrificial USB cable. Generally, USB cables use the following color coding: 

* Red for VCC 
* White for D-
* Green for D+ 
* Black for GND 

I've seen some cheap cables that had the colours on the data lines reversed. This will not damage your device, it simply just won't work. 
Follow this schema to connect the VIP Board to any external PC:

* VIP 2 Brown connected to USB cable White 
* VIP 3 Red connected to USB cable Green 
* VIP 4 Orange connected to USB cable Black 

Before following this, ensure that the cables are following the same colour code as the ones in the picture, otherwise go by pin number. Always double check your wiring to prevent damage. 

Do !!!NOT!!! connect the USB cable red wire anywhere, best just clip it and insulate it. Please only do this if you know what you're doing and insolate each line afterwards.

Then Proceed to connect an HDMI cable to the Internal PC HDMI Port and lead it out of the chassis, together with the USB cable you connected.
I strongly recommend firmly attaching both cables to the chassis by either gluing them in with electrical tape or any other method, to prevent damage to any internal ports should one of the cables get accidentally pulled. Keep in mind that the SUR40 will NOT be able to output audio this way, as the VIP board expects a Digital SPDIF audio signal on the HDMI CEC pin, which is not according to the HDMI standard.

Once you connect the VIP Board to an external PC this way, you won't be able to "properly" shut it down anymore, as the VIP Board can't sense the internal PC anymore. You'll have to disconnect it from mains power, as powering it off by holding the main power button causes it to not power on again unless power cycled. A minor inconvenience in order to be able to replace the ancient internal PC, if you ask me. 


Notes for later: HDMI Pin 13 (CEC) is used to get audio INTO the VIP board for the speakers, HDMI pin 14 (NC) is used to get audio FROM the VIP board INTO an SPDIF device!
