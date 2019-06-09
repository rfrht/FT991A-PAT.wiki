# WORK IN PROGRESS.

# Introduction
This Wiki aims to document the PY2RAF's implementation of G4HUP's (SK, RIP) Panadapter board, a bit enhanced by OE2DOR.

## Project Description
This a high-impedance IF signal amplifier, containing a 7-pole, low-pass Chebyshev filter, with a [-3 dB drop at 92 MHz](https://raw.githubusercontent.com/rfrht/FT991A-PAT/master/Design/FT991A-PAT-Frequencyresponce.png).
This feeds the 69.450 MHz Intermediate Frequency (IF) signal tapped after the HF/VHF-UHF RF switch, prior to the Roofing filters to a RTL-SDR USB dongle, which is connected to the Radio's USB hub. The radio will then export the SDR seamlessly through the USB port and the PC will see three different devices: The CAT port, the Audio controller and the SDR. With no external wires or drilling holes in the radio.

The board has provisions to only tap the signal with both a user control (a GPIO signal from the SDR) and when the radio is not transmitting, using the RX9 signal from the Radio.

There's a RF switch that either connects the IF tap to the amplifier, or grounds the amplifier. The default state is to ground the amplifier.

In order to control any potential radio disturbance, the board is only powered when the USB port is connected to a PC. Otherwise, the board quiesce.

## Rationale
The objective of this project is to convert the FT-991A to a real SDR, providing [I/Q output](http://www.ni.com/tutorial/4805/en/), centred in the radio's IF frequency, take advantage of the radio's pre-filtering, amplifiers, attenuators, Band-pass and Low pass filters. 

![Radio Block Diagram](https://rf01.co:8443/q/pat-991a/radio-summary.png)
Figure 1 - Radio Block Diagram and Tap point.

The board receives the IF signal from the radio. At the default state, the initial RF switch keeps the signal isolated, not tapping the signal. Upon receiving both RX9 **and** the GPIO_29 signal from the SDR, the switch flips to open and then conducts the signal forward.

In the next step, another RF switch will route the FI signal either through a 69.450 MHz 3-pole Chebyshev Band-Pass filter, 3 MHz wide, which will filter out any strong signals off the SDR receiving band (and causing image issues); or, pass the signal through and sending it to the next step. This is controlled by the SDR's GPIO_30 and the default state is to pass through.

Moving further, the signal will be routed to either straight to the SDR Out port, or enter the G4HUP's IF low-pass filter and amplifier. This RF switch is commanded by the SDR's GPIO_31 line and the default state is to pass through the LPF/Amplifier.

![Panadapter Block Diagram](https://rf01.co:8443/q/pat-991a/00-rev-m-block-diagram.png)
Figure 2 - Panadapter Block Diagram and radio connections


## Advantages
* By having a embedded SDR in the radio, there are no modifications on the radio's chassis or external hanging wires, or even having to connect a SDR and fiddle with extensions or long lossy transmission lines
* This design isolates the IF port if the SDR is not explicitly activated
* There are provisions to isolate the IF tap and ground the SDR when the radio is transmitting
* This design powers off the amplifier and the SDR when the USB port is not connected, keeping disturbance at a minimum
* SDRs has no filtering, since it is manufactured to accept the whole spectrum, and suffers chronically with strong signal images. By
* You do not need to use external clumsy antenna switches to your SDR
* You have access to both HF and VHF/UHF bands just by selecting the band of interest in the radio
* Takes full advantage of the [FT-991/A input band filter](/rfrht/FT991A-PAT/wiki/FT-991---FT-991A-HF-VHF-UHF-RX-Filters)

## Building the board
In order to assemble the board, you will need *good* soldering skills, since this is a [small](https://rf01.co:8443/q/pat-991a/02-pat-scale.jpg), 100% SMD board and some footprints are really challenging, such as the PE4259 RF switch, the AND gate or even the tiny 0805-sized inductors.

Use this [circuit board gerber file](https://github.com/rfrht/FT991A-PAT/raw/master/Design/board-gerbers.zip) and order from your favourite PCB fab. I would recommend JLCPCB, all it takes is upload the gerber ZIP file (DO NOT uncompress it) and pay it. And it is cheap.

The Bill of Materials is also available, in a format that contains Digikey's part number - Just upload the [BOM .CSV file](https://raw.githubusercontent.com/rfrht/FT991A-PAT/master/Design/bom-ft991a-panadapter.csv) to [Digi-key's shopping cart](https://www.digikey.com/ordering/ShoppingCart). It will load automagically in your shopping cart.

Revision K currently costs $2 for PCB and $17.27 for parts (before shipping & tax).

## Installation

The following signals are tapped from the radio:

- IF signal
- RX9
- 13.8V
- USB data

![FT-991 tap point](https://raw.githubusercontent.com/rfrht/FT991A-PAT/master/Design/ft-991-tap-point.png)
Figure NN - FT-991 (non-A) IF tap point schematic

![FT-991A tap point schematic](https://rf01.co:8443/q/pat-991a/ft-991a-tap-point.png)
Figure NN - FT-991A IF tap point (schematic)

![FT-991A tap point](https://rf01.co:8443/q/pat-991a/15-if-tap.jpg)
Figure NN - FT-991A IF tap point (see marking J26)

![FT-991A 13.8V tap point](https://rf01.co:8443/q/pat-991a/16-13.8v.jpg)
Figure NN - FT-991A 13.8V tap point

![RX9 tap point Schematic](https://rf01.co:8443/q/pat-991a/rx9-tap.png)

Figure NN - RX9 signal tap location (Schematic)

![RX9 tap point ](https://rf01.co:8443/q/pat-991a/14-rx9-tap.jpg)
Figure NN - RX9 signal tap location

![USB Controller pinout](https://rf01.co:8443/q/pat-991a/13-usb-controller.jpg)
Figure NN - USB Controller pins of interest


![Install site](https://rf01.co:8443/q/pat-991a/03-install-site.jpg)
Figure NN - Panadapter install site

## Configuration
I am using HDSDR with OmniRig control. A few configurations has to be done:

* OmniRig
* Miscellaneous config
* latency
* SSB offset

![SSB offset](https://rf01.co:8443/q/pat-991a/17-offsets.png)

Figure NN - HDSDR SSB Offsets

## [Directly tuning the IF frequency](https://github.com/rfrht/FT991A-PAT/wiki/Directly-Tune-FT-991-A-IF-Frequency)