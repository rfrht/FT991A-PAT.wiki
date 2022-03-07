# Video Demo
[Here](https://people.redhat.com/rfreire/panadapter-final-test.mov).

# Software Configuration
In my setup, I use the [HDSDR](https://www.hdsdr.de/) SDR Software, [RTL-SDR ExtIO](https://www.youtube.com/watch?v=fVT5RwDCwLA) and [OmniRig](http://www.dxatlas.com/omnirig/).

The following configurations were made:

## OmniRig setup

Replace the `Port` with your own Radio port. Find out in Windows Device Manager.

![OmniRig setup](https://rf3.org:8443/q/pat-991a/hdsdr-omnirig.png)

*OmniRig setup*

## HDSDR OmniRig
Enable HDSDR to use OmniRig for frequency and mode control via the CAT port

![HDSDR OmniRig settings](https://rf3.org:8443/q/pat-991a/hdsdr-omnirig-settings.png)

*HDSDR OmniRig settings*

## Front-End configuration

![SDR IF Configuration](https://rf3.org:8443/q/pat-991a/hdsdr-front-end.png)

*HDSDR Front-End IF, tuning and offset configuration*

## I/Q reversion

When the signal is converted to the IF, there is a (beautiful article warning) [Spectral Inversion](https://www.dsprelated.com/showarticle/51.php). Configure HDSDR to act properly and get the spectrum in the right direction:

![I/Q re-invert](https://rf3.org:8443/q/pat-991a/hdsdr-i-q.png)

*I/Q re-invertion settings*

## DC Removal

You may notice a strong signal at the center of the tuned frequency - It is a signal artefact in the SDR, which fortunately, can be removed.
In HDSDR, go to `Options` - `Calibration Settings` - and then select the `DC Removal Calibration for RX` tab.

* In `Mode`, select IIR-Highpass (Auto)
* In `Bandwidth [Hz]`, use 1

![HDSDR DC Removal settings](https://rf3.org:8443/q/pat-991a/hdsdr-dc-removal.png)

*HDSDR DC Removal settings*

## Mouse wheel

![HDSDR Mouse Wheel Config](https://rf3.org:8443/q/pat-991a/hdsdr-wheel.png)

*Mouse wheel configuration for proper tuning*

## That's all, folks!


## [09 - Acknowledgments](https://github.com/rfrht/FT991A-PAT/wiki/acknowledgments)