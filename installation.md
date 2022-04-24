# Install

First, prepare the tap of signals of interest coming from the radio. We will tap, namely:

- IF signal
- USB data
- TX9
- 5V
- 13.8V

## Preparing Voltage and TX9 terminals.
As these signals does not require any special filtering, use a Female Jumper Cable terminal.


### 13.8 V
Use **this exact side of the component** to tap the 13.8V power - it is at the load side of the fuse. If something goes wrong with your board, it will blow the fuse, instead of blowing your radio 13.8V line. And we don't want it.

![FT-991/A 13.8V tap point](https://rf3.org:8443/q/pat-991a/16-13.8v.jpg)

*FT-991/A 13.8V tap point*

### 5 V
Use the test point right after the connector - it is a small solder blob next to the connector.

The 5V line is indicated in the picture for reference only: **Do not tap from the connector! Use the test point depicted in the next picture!**

![FT-991/A 5V connector](https://rf3.org:8443/q/pat-991a/aa-5v-tap-point-board.jpg)

*FT-991/A 5V connector - Third lead from bottom to top*

Solder your 5V line to the test point

![FT-991/A 5V tap point](https://rf3.org:8443/q/pat-991a/5v-tap-point-schema.jpg)

*FT-991/A 5V tap point - Use the solder pad Test Point*


### TX9
The TX9 signal causes the panadapter board to disconnect from the IF line during transmissions, in order to avoid (or mitigate) possibly strong signals in the SDR with potential damage.

The signal is tapped from the Main Unit, and it causes the RF Switch to flip open, essentially disconnecting the SDR from the IF line during transmissions.

This signal is tapped close to the 13.8V tap point and close/underneath a internal coaxial cable. Thanks to [Ian M7WMT](https://www.qrz.com/db/M7WMT) for [pointing it](https://github.com/rfrht/FT991A-PAT/issues/16).

[![FT-991/A TX9 tap point ](https://user-images.githubusercontent.com/3044503/113495252-a6ee4280-94c6-11eb-875c-8ce383a69b07.png)](https://user-images.githubusercontent.com/3044503/113495252-a6ee4280-94c6-11eb-875c-8ce383a69b07.png)

*TX9 signal tap location - click to enlarge*

### FT-991 IF
If you have a FT-991 **(non-A)**, you will also need to tap the signal using solder. Do it properly. Use a coax cable, be sure to ground it and tap the signal as per below schematic:

![FT-991 tap point](https://raw.githubusercontent.com/rfrht/FT991A-PAT/master/Design/ft-991-tap-point.png)

*FT-991 (non-A) IF tap point schematic*

![FT-991 (non-A) IF tap point picture](https://rf3.org:8443/q/pat-991a/ft-991-if-tap-point.jpg)

*FT-991 (Non-A) IF tap point picture - In this sample, [N5NXZ](https://www.qrz.com/db/N5NXZ) chosen to tap from the first RF switch. Notice that due to picture angle, it might suggest that he tapped the edge pin - it is not, it is the middle pin.*

[Andreas DM7AK](https://www.qrz.com/db/N5NXZ) chosen the second RF switch to tap the signal and was kind enough to provide pictures as well. Here's how he did it:

![FT991_final](https://user-images.githubusercontent.com/3044503/165001077-28d74290-ad79-44f2-a98b-783c81cff083.jpg)

*FT-991 (Non-A) tap from the second RF switch. Image credits: Andreas, DM7AK*

![FT991_if-tap](https://user-images.githubusercontent.com/3044503/165001082-4e84f30d-e0d3-4e3f-869e-c2a7191efad0.jpg)

*RF switch tap point location. Image credits: Andreas, DM7AK*

### FT-991A IF
If you own a **991A** model, then just plug a U.FL coax cable to the Scope unit port (`J26`):

![FT-991A tap point](https://rf3.org:8443/q/pat-991a/15-if-tap.jpg)

*FT-991A IF tap point*

### SDR
The RTL-SDR will not fit inside the radio as is with its aluminum cover, USB and SMA connector. You will need to strip it out entirely and get to the bare board.

* Solder a rather long (~15 cm) [coax cable terminated with a U.FL connector](https://www.digikey.com/product-detail/en/molex/0731160075/WM9564-ND/3880891) where it had a SMA connector.

![RTL-SDR comparison](https://rf3.org:8443/q/pat-991a/aa-sdr.jpg)

*RTL-SDR Comparison. Yup, the coax soldering is horrid. Fortunately, Yvo reworked and did a decent and good one.* 

* Take a decently shielded USB cable and use it to solder its four leads to the GPIO ports. Solder the braid to some GND pad in the board. Notice the color sequence and the GPIO numbers!

![RTL-SDR comparison](https://rf3.org:8443/q/pat-991a/sdr-gpio.jpg)

*GPIO soldering (only in Full version, ==>> not needed in Lite version <<==)*

* Take another string of the USB cable and solder the connector where it used to have a USB connector. Solder only the white (USBDP), green (USBDM) and the shield. Leave black and red unused. Leave the gun. Take the cannoli.

* Solder a male Jumper Cable Connector to the +5V lead.

* Solder a thick cable to some large ground pad in the SDR (hint: The holes where the USB connector were soldered).

* Use [Kapton tape](https://www.digikey.com/en/products/detail/3m-tc/1-2-5-1205/2649768) to isolate your SDR, while leaving the **edges exposed**, since they are ground connections:

![IMG_0186](https://user-images.githubusercontent.com/3044503/96862491-ec004a00-143b-11eb-942e-75239709762b.jpg)

![IMG_0193](https://user-images.githubusercontent.com/3044503/96862498-ee62a400-143b-11eb-8c3e-7cfae7486e23.jpg)

* Wrap your dongle with copper tape. You should have something like this:

![RTL-SDR ready for lodging](https://rf3.org:8443/q/pat-991a/sdr-connections.jpg)

*RTL-SDR with the needed connections*

### Connecting
* Now it is only (grins) matter of connecting everything together.
* Mount back the SCP Unit. Do *not* connect the IF in back to the J26.
* Connect Main Unit's IF tap to the panadapter `IF IN` connector.
* Connect the SCP unit `IF` signal to the `SCP OUT` connector on the Panadapter.
* Connect the 13.8V line to the female connector.

The SDR rest nicely near the front panel, over the flat cables.

* Put the SDR at the desired position. Connect to the nearby 5V line.
* Unscrew a bit the nearby Main Unit screw and screw the GND cable to this screw, in order to secure a good ground connection.
* Route the IF signal coax following the ATU unit to the panadapter board.

## IMPORTANT
**Do not** route the power, USB etc. cables *close to the Main Unit board*. **Avoid it**, as it can induce noise to the receive stage of the radio. Try to move the cables over the shield cans, as aerial as possible. **Do not let them lie close to the board**, the radio might pickup noise!!!!

### Some Full Version Remarks (doesn't apply to the Lite Version)
* Route the GPIO cable and solder the respective GPIO cables to the `BYP`, `BPF` and `DIS` pads. Remember to take note of which color/wire comes from its respective pad in the RTL-SDR, so you can manipulate it via the [RTL-SDR GPIO Control](https://github.com/rfrht/FT991A-PAT/wiki/appendix-rtl-sdr-gpio).
* If you want your Panadapter board **disabled by default**, wire the `DIS` line to the SDR's GPIO pin 30 (`GPIO 4`). Reason: This pin is high by default, essentially disabling the panadapter by default. In order to enable the panadapter board, you will have to deliberately turn this pin **off/low**. For more information, refer to [RTL-SDR GPIO Control](https://github.com/rfrht/FT991A-PAT/wiki/appendix-rtl-sdr-gpio) guide.
* You are not required to wire them all - None of them are required for board basic functionality. If you are not using the Amp Bypass, the BPF or the selectable Disable, spare yourself the hassle and stick to the Lite Edition.
* If you went the Full Version route (and I'd love to hear your impressions), ensure to add a small patch of electrical tape, kapton, whatever isolation material covering the single RF switch at the top of the board. The radio bottom cover has an electrically conductive cushion that **will** touch the board and could short the RF switch leads - and that's no good. Refer to the below picture - I covered mine with electrical tape and done deal.

---
[![Install site](https://user-images.githubusercontent.com/3044503/89113450-ab4df180-d447-11ea-9ea5-c64708dd0e3f.JPG)](https://user-images.githubusercontent.com/3044503/89113450-ab4df180-d447-11ea-9ea5-c64708dd0e3f.JPG)

*Panadapter and SDR Installed in FT-991A*

### It's DONE!
Check and re-check every connection. If you have any questions, file a Github issue or contact me (I'm good on QRZ.com).

At this point, you have completed the journey and (*should have*) a working Panadapter in your radio! \o/

I'm positive that you did the obvious tests, dry runs and is now ready to turn on the radio, no magic smoke will come out of it and this is what will happen when you plug the USB port to your computer:

![Radio USB bus Enumeration](https://rf3.org:8443/q/pat-991a/usb-bus.png)

*USB Enumeration of the Radio containing the Panadapter*

In order to see this tree, open the `Device Manager`, select `View` and select `Devices by connection`.
Navigate the device tree to find the devices.

## [08 - Software Configuration](https://github.com/rfrht/FT991A-PAT/wiki/software-configuration)