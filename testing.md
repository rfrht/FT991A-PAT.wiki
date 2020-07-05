# Testing

Prior to integrate the panadapter with the radio, besides the obvious [testing](https://rf3.org:8443/q/pat-991a/testing.jpg), I wanted to compare how did the new board performed against the initial Revision I board.

And here are the results!

## Equipments
Besides the obligatory multimeter, it helps *a lot* to have an VNA and knowing how to run it in S21 mode - This is how you can measure the gain and ensure that you have a working board.

## Power
Revision N & later features a simpler configuration: The MC78L09A provides max. 100 mA when regulating from 13.8V to 9V - And the NCP553 provides max. 80 mA current to the 3V lines. Expect the 13.8V current draw to be less than 20 mA.

[![Revision I Voltage & Current test](https://rf3.org:8443/q/pat-991a/03-current-draw-thumb.jpg)](https://rf3.org:8443/q/pat-991a/rev-i-tests/03-current-draw.jpg)

*Revision I Board Current Draw Test*

# RF Performance
The panadapter Lite board provides around 1.3 dB gain around 69.450 MHz - which is a significant gain above the previous versions.

[![FT-991A Panadapter RF Gain](https://user-images.githubusercontent.com/3044503/85223596-70fa2a80-b39a-11ea-8495-4aaf66739f54.png)](https://user-images.githubusercontent.com/3044503/85223596-70fa2a80-b39a-11ea-8495-4aaf66739f54.png)

*FT-991A Panadapter RF Gain - Revision O, Light version*

The below chart depicts the isolation level between the SDR output and the IF Tap point when the `TX9` signal goes high. This chart was obtained while enabling `TX9` signal during the VNA sweep.

[![FT-991A Panadapter RF Isolation. Revision O, Light Version](https://user-images.githubusercontent.com/3044503/85223600-72c3ee00-b39a-11ea-8519-c22674ebebef.png)](https://user-images.githubusercontent.com/3044503/85223600-72c3ee00-b39a-11ea-8519-c22674ebebef.png)

*FT-991A Panadapter RF Isolation. Revision O, Light Version*

## Previous versions gain figures

[Revision I](https://github.com/rfrht/FT991A-PAT/tree/1229923e65076e3270b55f3ed081959d502874ed) board used G4HUP's LPF design, rolling down around 80-90 MHz. This design was used up to [Revision K](https://github.com/rfrht/FT991A-PAT/tree/f8704b47d58688ad61490a2bbd6183fa44a0cda4).

This is the gain figure from Revision I board, using [J310](https://www.digikey.com/product-detail/en/MMBFJ310/MMBFJ310CT-ND/2053134/?itemSeq=294282414) in tandem with [BFS17](https://www.digikey.com/product-detail/en/0/BFS17PE6327HTSA1CT-ND) and G4HUP's LPF:

[![Revision I Gain](https://rf3.org:8443/q/pat-991a/gain-rev-i.png)](https://rf3.org:8443/q/pat-991a/gain-rev-i.png)

*Revision I gain figures. Frequency of interest in the blue vertical line.*

#### BFS17 Gain

Starting Revision N, I have removed the original G4HUP LPF. That caused to move the needle from a -11.3 dB gain (well, loss :-P), to some actual gain:

[![Revision N Gain Figures - BFS17](https://rf3.org:8443/q/pat-991a/gain-rev-n-bfs17.png)](https://rf3.org:8443/q/pat-991a/gain-rev-n-bfs17.png)

*Revision N Gain Figures using BFS17 LNA - Frequency of interest in the blue vertical line.*

W00t: 0.7 dB of gain - A lot of improvement when comparing with the previous design!

#### 2SC5086 Gain

Remember, BFS17 was the low noise amplifier in use in the original design by OE2DOR. However, I tried my luck (and my eyes, because it is TINY) with a [2SC5086](https://www.digikey.com/products/en/discrete-semiconductor-products/transistors-bipolar-bjt-rf/283?k=2SC5086&k=&pkeyword=2SC5086&sv=0&pv7=2&pv1989=0&sf=0&quantity=&ColumnSort=0&page=1&stock=1&pageSize=25) LNA instead of BFS17.

So here is the result:

[![2SC5086 circuit gain figures](https://rf3.org:8443/q/pat-991a/gain-rev-n-2sc5086.png)](https://rf3.org:8443/q/pat-991a/gain-rev-n-2sc5086.png)

*Revision N and 2SC5086 LNA - Frequency of interest in the blue vertical line.*

We moved the needle from 0.7 to 0.8 dB - 13% more gain (in dB), yay! 

### Passthrough

Revision O **Full** Board also sports a *passthrough* mode, moving the signal straight from the tap to the SDR, bypassing amplifiers and stuff. Notice that this mode taps (splits) the signal, weakening your radio reception. -3dB loss, right off the bat. The below chart depicts the panadapter board insertion loss - from the IF tap port to the SDR port, in Passhtrough mode.

[![Panadapter Insertion Loss](https://rf3.org:8443/q/pat-991a/panadapter-insertion-loss.png)](https://rf3.org:8443/q/pat-991a/panadapter-insertion-loss.png)

*Passthrough Insertion Loss Figures. Frequency of Interest in the blue vertical line.*

At 69.450 MHz I got around -2.5 dB gain (well, loss :-P)

## What does that means in the end?

In revision I, I had to make a lot of use of the SDR's internal amplifier, and I found around 9 dB of gain to be the sweet spot. With Rev. O, I just use 1 dB of gain from the SDR, leaving plenty of room (and less noise) to work weaker signals.

From -2.5 dB in Passthrough mode to 0.8 dB with amplifier, we have 3.3 dB of net gain provided by the amplifiers.

![SDR Gain Configuration](https://rf3.org:8443/q/pat-991a/sdr-gain-configuration.png)

*SDR Gain Configuration*

## Band-Pass Filter
In Revision O Full Version, [Karl-Arne](https://www.qrz.com/db/SM0AOM) [helped me design](https://forums.qrz.com/index.php?threads/filter-design-help.671664/page-2) a tentatively 3 MHz wide 69.450 MHz BPF - after a [botched](https://github.com/rfrht/FT991A-PAT/wiki/testing/26bec48227a0cf7ab6ffdc0ff33cf839735a2ec3#band-pass-filter) first attempt building this filter.

Considering the intricacies of such filter, to my surprise we got a near-hit in the filter!

While originally we [projected the filter center frequency around 69.5 MHz](https://user-images.githubusercontent.com/3044503/85908507-af08ab80-b7eb-11ea-8404-67eba5e752c5.png), I got a fully working BPF centered at 67 MHz and around 2 MHz wide - only a 2.5 MHz miss! <grins>

[![Panadapter Revision O Full Version Band-Pass Filter - With amplifier](https://user-images.githubusercontent.com/3044503/85224027-c08e2580-b39d-11ea-91a8-aa051b744e31.png)](https://user-images.githubusercontent.com/3044503/85224027-c08e2580-b39d-11ea-91a8-aa051b744e31.png)

*Revision O Full Version Band-Pass Filter - With amplifier*

The linearity improves a lot if you disable the amplifier and put the board in Bypass mode:

[![Panadapter Revision O Full Version Band-Pass Filter - With amplifier](https://user-images.githubusercontent.com/3044503/85224028-c1bf5280-b39d-11ea-8fa9-9a3cd1ac49c6.png)](https://user-images.githubusercontent.com/3044503/85224028-c1bf5280-b39d-11ea-8fa9-9a3cd1ac49c6.png)

*Revision O Full Version Band-Pass Filter - Without amplifier*

By playing with component values in LTSpice, I found that changing the 62 pF caps to 56 pF might do the trick - at least in LTSpice I got the [BPF skewed towards higher frequencies](https://user-images.githubusercontent.com/3044503/85908693-7cab7e00-b7ec-11ea-8107-274c6a912918.png). Will test it in the coming months.

Tips hat to Karl-Arne - **Thank you**.

## Troubleshooting
If your board does not work right off the bat, do not panic. It happens - yes!

In my case, it was because of forgetting entirely to solder the other side of a component, wrong orientation, shorts, insufficient soldering.

How to track the problem?

Start with the basics - Power. Ensure that you have 3V in the NCP553 regulator - if you got voltage, that automatically implies that you have 13.8V and 9V a-ok. From Revision P Onwards there are test points for 3V and 9V lines.

Still on basic trobleshooting, check the `sw` test pad - that's the the RF switch control. You should have no voltage in that line during RX mode. Conversely, it is expected to have around 3V in that test pad when 9V is applied in the `TX9` test pad.

Next step, use your VNA as a signal generator (it generates a signal when sweeping for VSWR) at, say 30 MHz, for example (this is the max. frequency that some antenna testers can do and older 'scopes can view too).

[![Testing the panadapter](/rfrht/FT991A-PAT/blob/PAT-Light/Design/dut.jpg)](https://raw.githubusercontent.com/rfrht/FT991A-PAT/PAT-Light/Design/dut.jpg)

*The Revision O - Lite in Debug Mode. Click to enlarge*

If you have it - use the [probe tip ground spring](https://electronics.stackexchange.com/questions/491355/oscilloscope-probe-points), in order to provide a way cleaner output to your Oscilloscope. Use the ground plane holes to anchor the coil. Use the scale around 200 mV in your scope.

The 1 nF caps are your friends - They are large, easy to identify, access and are only involved in RF stages. Inject the signal in the `IF_IN` port and follow it in the first 1 nF cap, before the RF switch - you should have a strong signal here. That's your reality check. If it is not, you have a problem with your UMCC connector or the signal generator.

So, sanity check done - got the signal, start following it. Start with the 1nF right after the IF port. Then, the 1 nF after the RF switch.

To test the J310, remove the 1K resistor near the NCP553 regulator - And then test the left side of the 1 nF between the 2SC5086 and the J310. If you have signal at the left side of the cap, it's your 2SC5086 soldering. Happened to me, twice.

After you got this working, then try the upper side of the 1 nF next to the 100R - that's the final DC isolation prior to the SDR out.

## [06 - Main Unit USB Controller Replacement](https://github.com/rfrht/FT991A-PAT/wiki/usb-controller-replacement)