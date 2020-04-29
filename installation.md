# Install

First, prepare the tap of signals of interest coming from the radio. We will tap, namely:

- IF signal
- USB data
- RX9
- 5V
- 13.8V

## Preparing Voltage and RX9 terminals.
As these signals does not require any special filtering, use a Female Jumper Cable terminal.


### 13.8 V
![FT-991/A 13.8V tap point](https://rf3.org:8443/q/pat-991a/16-13.8v.jpg)

*FT-991/A 13.8V tap point*

### 5 V
![FT-991/A 5V connector](https://rf3.org:8443/q/pat-991a/aa-5v-tap-point-board.jpg)

*FT-991/A 5V connector - Third lead from bottom to top*

![FT-991/A 5V tap point](https://rf3.org:8443/q/pat-991a/5v-tap-point-schema.jpg)

*FT-991/A 5V tap point - Use the solder pad Test Point*


### RX9

**BIG FAT WARNING**

The RX9 is only used up to Revision N! If you are building Revision O, **be sure to check for [this post](https://forums.qrz.com/index.php?threads/hard-hack-embedding-a-sdr-in-ft-991a-need-rf-designers-review.650840/page-3)**! From Rev. O onwards we will be using **TX9** instead, which is tapped from a different point!

![FT-991/A RX9 tap point ](https://rf3.org:8443/q/pat-991a/15-rx9-tap.jpg)

*RX9 signal tap location*

### FT-991 IF
If using a FT-991 (non-A), you will also need to tap the signal using solder. Do it properly. Use a coax cable, be sure to ground it and tap the signal as per below schematic:

![FT-991 tap point](https://raw.githubusercontent.com/rfrht/FT991A-PAT/master/Design/ft-991-tap-point.png)

*FT-991 (non-A) IF tap point schematic*

![FT-991 (non-A) IF tap point picture](https://rf3.org:8443/q/pat-991a/ft-991-if-tap-point.jpg)

*FT-991 (Non-A) IF tap point picture - In this sample, [N5NXZ](https://www.qrz.com/db/N5NXZ) chosen to tap from the first RF switch. Notice that due to picture angle, it might suggest that he tapped the edge pin - it is not, it is the middle pin.*

### FT-991A IF
If you own a A model, then just plug a U.FL coax cable to the Scope unit port (`J26`):

![FT-991A tap point](https://rf3.org:8443/q/pat-991a/15-if-tap.jpg)

*FT-991A IF tap point*

### SDR
The RTL-SDR will not fit inside the radio as is, with its aluminum cover, USB and SMA connector. You will need to strip it out entirely and get to the bare board.

* Solder a rather long (~15 cm) coax cable terminated with a U.FL connector where it had a SMA connector.

![RTL-SDR comparison](https://rf3.org:8443/q/pat-991a/aa-sdr.jpg)

*RTL-SDR Comparison. Yup, the coax soldering is horrid. Fortunately, Yvo reworked and did a decent and good one.* 

* Take a decently shielded USB cable and use it to solder its four leads to the GPIO ports. Solder the braid to some GND pad in the board. Notice the color sequence and the GPIO numbers!

![RTL-SDR comparison](https://rf3.org:8443/q/pat-991a/sdr-gpio.jpg)

*GPIO soldering* 

* Take another string of the USB cable and solder the connector where it used to have a USB connector. Solder only the white (USBDP), green (USBDM) and the shield. Leave black and red unused. Leave the gun. Take the cannoli.

* Solder a male Jumper Cable Connector to the +5V lead.

* Solder a thick cable to some large ground pad in the SDR (hint: The holes where the USB connector were soldered).

Use some Kapton tape to isolate your SDR (it would be a nice touch to leave the borders exposed, because they are ground planes) and wrap your dongle with copper tape. You should have something like this:

![RTL-SDR ready for storage](https://rf3.org:8443/q/pat-991a/sdr-connections.jpg)

*RTL-SDR with the needed connections*

### Connecting
Now it is only (grins) matter of connecting everything together.

Mount back the SCP Unit. Do *not* connect the IF in back to the J26.

Connect Main Unit's IF tap to the panadapter `IF IN` connector.
Connect the SCP unit `IF` signal to the `SCP OUT` connector on the Panadapter.
Connect the 13.8V line to the female connector.

The SDR rest nicely near the front panel.

Put the SDR at the desired position. Connect to the nearby 5V line.
Unscrew a bit the nearby Main Unit screw and screw the GND cable to this screw, in order to secure a good ground connection.
Route the IF signal coax following the ATU unit to the panadapter board.
Route the GPIO cable and connect the respective GPIO cables to the `RX_EN`, `BPF` and `BYPASS` pads 

---
![Install site](https://rf3.org:8443/q/pat-991a/panadapter-installed.jpg)

*Panadapter install site*

### It's DONE!
Check and re-check every connection. If you have any questions, file a Github issue or contact me (I'm good on QRZ.com).

At this point, you have completed the journey and (*should have*) a working Panadapter in your radio! \o/

I'm positive that you did the obvious tests, dry runs and is now ready to turn on the radio, no magic smoke will come out of it and this is what will happen when you plug the USB port to your computer:

![Radio USB bus Enumeration](https://rf3.org:8443/q/pat-991a/usb-bus.png)

*USB Enumeration of the Radio containing the Panadapter*

In order to see this tree, open the `Device Manager`, select `View` and select `Devices by connection`.
Navigate the device tree to find the devices.

## [08 - Software Configuration](https://github.com/rfrht/FT991A-PAT/wiki/software-configuration)