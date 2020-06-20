# Testing

Prior to integrate the panadapter with the radio, besides the obvious [testing](https://rf3.org:8443/q/pat-991a/testing.jpg), I wanted to compare how did the new board performed against the initial Revision I board.

And here are the results!

[![Testing the panadapter](https://rf3.org:8443/q/pat-991a/panadapter-debug-mode.jpg)](https://rf3.org:8443/q/pat-991a/panadapter-debug-mode.jpg)

*The Revision N in Debug Mode*

## Power

First of all, current draw. In Revision I, I got a current draw of approx. 10 mA at the 13.8 V line - That was a more complex power design, with three cascaded linear Voltage Regulators (13.8 -> 9; 9 -> 5; 5 -> 3.3).

Revision N & later features a simpler configuration (thanks to powering the SDR from the radio's 5V line) and I assume the current draw to be even lower. Unfortunately, my ammeter is no longer working :-P

[![Revision I Voltage & Current test](https://rf3.org:8443/q/pat-991a/03-current-draw-thumb.jpg)](https://rf3.org:8443/q/pat-991a/rev-i-tests/03-current-draw.jpg)

*Revision I Board Current Test*

## Signal Comparison between Rev. I and Rev. N

[Revision I](https://github.com/rfrht/FT991A-PAT/tree/1229923e65076e3270b55f3ed081959d502874ed) board used G4HUP's LPF design, rolling down around 80-90 MHz. This design was used up to [Revision K](https://github.com/rfrht/FT991A-PAT/tree/f8704b47d58688ad61490a2bbd6183fa44a0cda4).

This is the gain figure from Revision I board, using [J310](https://www.digikey.com/product-detail/en/MMBFJ310/MMBFJ310CT-ND/2053134/?itemSeq=294282414) in tandem with [BFS17](https://www.digikey.com/product-detail/en/0/BFS17PE6327HTSA1CT-ND) and G4HUP's LPF:

[![Revision I Gain](https://rf3.org:8443/q/pat-991a/gain-rev-i.png)](https://rf3.org:8443/q/pat-991a/gain-rev-i.png)

*Revision I gain figures. Frequency of interest in the blue vertical line.*

### Band-Pass Filter

From versions L onwards, I moved to a selectable (`off` by default) touted 3 MHz-wide centered in 69.450 MHz band-pass filter. However, while the [filter design looked good in theory](https://rf3.org:8443/q/pat-991a/cheb-69450.png), well, it was not so cool on the board. Actually, it was a heck of a signal blocker:

[![69.450 MHz 3 MHZ wide BPF](https://rf3.org:8443/q/pat-991a/69.450-mhz-bpf.png)](https://rf3.org:8443/q/pat-991a/69.450-mhz-bpf.png)

*69.450 MHz 3 MHZ wide BPF* 

No signal came out of it. Darn.

### Silver Lining

#### BFS17 Gain

This new panadaptar presents hella lotta moar gain than Revision I. From a whooping -11.3 dB gain (well, loss :-P) and around 500 ohms of impedance, this new revision actually presents actual **gain**:
a
[![Revision N Gain Figures - BFS17](https://rf3.org:8443/q/pat-991a/gain-rev-n-bfs17.png)](https://rf3.org:8443/q/pat-991a/gain-rev-n-bfs17.png)

*Revision N Gain Figures using BFS17 LNA - Frequency of interest in the blue vertical line.*

W00t: 0.7 dB of gain and a way sweeter around 40 ohms of impedance - WAY better!

#### 2SC5086 Gain

Remember, BFS17 was the low noise amplifier in use in the original design by OE2DOR. However, I tried my luck (and my eyes, because it is TINY) with a [2SC5086](https://www.digikey.com/products/en/discrete-semiconductor-products/transistors-bipolar-bjt-rf/283?k=2SC5086&k=&pkeyword=2SC5086&sv=0&pv7=2&pv1989=0&sf=0&quantity=&ColumnSort=0&page=1&stock=1&pageSize=25) LNA instead of BFS17.

So here is the result:

[![2SC5086 circuit gain figures](https://rf3.org:8443/q/pat-991a/gain-rev-n-2sc5086.png)](https://rf3.org:8443/q/pat-991a/gain-rev-n-2sc5086.png)

*Revision N and 2SC5086 LNA - Frequency of interest in the blue vertical line.*

We moved the needle from 0.7 to 0.8 dB - 13% more gain (in dB), yay! Impedance at 39 ohms.

#### Passthrough

This board revision also sports a *passthrough* mode, moving the signal straight from the tap to the SDR, bypassing amplifiers and stuff. Notice that this mode taps the signal, weakening your radio reception.

[![Panadapter Insertion Loss](https://rf3.org:8443/q/pat-991a/panadapter-insertion-loss.png)](https://rf3.org:8443/q/pat-991a/panadapter-insertion-loss.png)

*Passthrough Insertion Loss Figures. Frequency of Interest in the blue vertical line.*

At 69.450 MHz I got around 40 ohms of impedance and -2.5 dB gain (well, loss :-P)

## What does that means in the end?

In revision I, I had to make good use of the SDR's internal amplifier, and I found around 9 dB of gain to be the sweet spot. With Rev. N, I just use 1 dB of gain from the SDR, leaving plenty of room (and less noise) to work weaker signals.

From -2.5 dB in Passthrough mode to 0.8 dB with amplifier, we have 3.3 dB of net gain provided by the amplifiers.

![SDR Gain Configuration](https://rf3.org:8443/q/pat-991a/sdr-gain-configuration.png)

*SDR Gain Configuration*

## [06 - Main Unit USB Controller Replacement](https://github.com/rfrht/FT991A-PAT/wiki/usb-controller-replacement)