# Advantages
* By having a SDR embedded in the radio, there are no modifications on the radio's chassis or external hanging wires, or even having to connect a SDR and fiddle with extensions, induction issues or long lossy transmission lines
* This design isolates the IF port if the SDR is not explicitly activated
* There are provisions to isolate the IF tap and ground the SDR when the radio is transmitting
* This design powers off the amplifier when the USB port is not connected, keeping disturbance at a minimum
* Avoiding potential ground loops
* SDRs has no filtering, since it is manufactured to accept the whole spectrum, and suffers chronically with strong signal images. By taking advantage of the transceiver's preselector filters you can get a cleaner spectrum output.
* You do not need to use external clumsy antenna switches to your radio / SDR
* You have access to HF, VHF and UHF bands just by selecting the band of interest in the radio
* Takes full advantage of the [FT-991/A preselectors](/rfrht/FT991A-PAT/wiki/appendix-preselector-rx-stage-characteristics) and [Bandpass Filters](https://rf3.org:8443/q/pat-991a/bpf-hf.png)
* While the built-in Scope provides a 1 MHz maximum band width, the panadapter provides you 2.4 MHz band coverage.

![SDR Frequency Span](https://rf3.org:8443/q/pat-991a/frequency-span.png)

*SDR Frequency Span - Red box depicts the SCP span*

## [04 - Building the Board](https://github.com/rfrht/FT991A-PAT/wiki/building-the-board)