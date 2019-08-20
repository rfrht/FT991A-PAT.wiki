# Project Overview
This a high-impedance IF signal amplifier for use with a Panadapter, containing a optional and selectable narrow bandpass filter in order to suppress unneeded signals and with a few provisions for extra noise control.

The signal is tapped right after the HF/VHF-UHF RF switch, and feeds the signal to a RTL-SDR USB dongle, lodged inside the radio. This USB SDR is connected to the Radio's USB hub. The radio then exports the SDR seamlessly through the USB port along the CAT and Audio interfaces, so the PC will see three different devices: The CAT port, the Audio controller and the SDR. 

No extra external wires, ports or drilling holes in the radio.

There's a RF switch that either connects the IF tap to the amplifier, or grounds the amplifier. The default state is to ground the amplifier.

In order to control any potential radio disturbance, the board is only powered when the USB port is connected to a PC. Otherwise, the board quiesce.

![Panadapter Block Diagram](https://rf01.co:8443/q/pat-991a/00-rev-m-block-diagram.png)

*Panadapter Block Diagram and radio connections*

## [02 - Technical Details](https://github.com/rfrht/FT991A-PAT/wiki/technical-description)