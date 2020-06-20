# Project Overview
This a high-impedance IF signal amplifier for use with a Panadapter with a few provisions for extra noise control.

The signal is tapped right after the HF/VHF-UHF RF switch, and feeds the signal to a RTL-SDR USB dongle, lodged inside the radio. This USB SDR is connected to the Radio's USB hub. The radio then exports the SDR seamlessly through the USB port along the CAT and Audio interfaces, so the PC will see three different devices: The CAT port, the Audio controller and the SDR. 

No extra external wires, ports or drilling holes in the radio.

There's a RF switch that either connects the IF tap to the amplifier, or grounds the amplifier. The default state is to ground the amplifier.

Generally, you will want to stick to the Lite version and steer clear from the Rev O-Full.

**Revision O Full extras**

Revision O-Full also sports an selectable 3 MHz Band-pass Filter centered in 67 MHz, in order to mitigate signal images and interferences in the Panadapter. The BPF is enable by driving a 3V signal to the `BPF` pad in the board.

There is also a "Bypass" switch, that will cause the IF signal to bypass the amplifier and go straight to the SDR. Notice that it imposes a signal penalty to the Scope Unit and general radio sensitivity - generally you will not want to play with it, unless you really know what you are doing. Enable the "Bypass" mode by driving a 3V signal do the `BYP` pad in the board.

Finally, you can also inhibit the IF tap - By driving 3V to the `DIS` line, the RF switch grounds the SDR and **also grounds the IF line**. This is due to the RF switch design - which grounds the line that is not selected. Another feature that you might not want to use, but... Well, it is there, documented. FWIW it imposes a -9dB loss to the IF line.

![Panadapter Block Diagram](https://rf3.org:8443/q/pat-991a/00-rev-m-block-diagram.png)

*Panadapter Block Diagram and radio connections*

## [02 - Technical Details](https://github.com/rfrht/FT991A-PAT/wiki/technical-description)