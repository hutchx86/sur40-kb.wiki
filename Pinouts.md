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