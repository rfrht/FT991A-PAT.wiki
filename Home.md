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

## Advantages
* By having a embedded SDR in the radio, there are no modifications on the radio's chassis or external hanging wires, or even having to connect a SDR and fiddle with extensions or long lossy transmission lines
* This design isolates the IF port if the SDR is not explicitly activated
* There are provisions to isolate the IF tap and ground the SDR when the radio is transmitting
* This design powers off the amplifier and the SDR when the USB port is not connected, keeping disturbance at a minimum
* SDRs has no filtering, since it is manufactured to accept the whole spectrum, and suffers chronically with strong signal images. By
* You do not need to use external clumsy antenna switches to your SDR
* You have access to both HF and VHF/UHF bands just by selecting the band of interest in the radio

## Installation
![Install site](https://rf01.co:8443/q/pat-991a/03-install-site.jpg)
Figure NN - Panadapter install site

#![]()
Figure NN - 

#![]()
Figure NN - 


![RX9 tap point](https://rf01.co:8443/q/pat-991a/rx9-tap.png)
Figure NN - RX9 signal tap location

![FT-991 tap point](https://raw.githubusercontent.com/rfrht/FT991A-PAT/master/Design/ft-991-tap-point.png)
Figure NN - FT-991 (non-A) IF tap point

![FT-991A tap point](https://rf01.co:8443/q/pat-991a/ft-991a-tap-point.png)
Figure NN - FT-991A  IF tap point


## Configuration

