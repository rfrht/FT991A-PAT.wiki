# A lightweight variation: [The Light Edition](https://github.com/rfrht/FT991A-PAT/tree/PAT-Light)

### Why so complex?

When I first projected the board, I wanted to be sure that it would interfere a minimum with the FT-991A - and I added a few instrumentation in order to assess it: A on-off front-end switch, the signal bypass, a band-pass filter, the G4HUP LPF.

* Over the course of the revisions, I got rid of G4HUP's LPF since I found it of no use and no practical effect;
* The bypass served to prove that the board is indeed tapping a minimal of the signal; when the bypass is enabled (isolating the amplifier and splitting the IF signal at the board's porch) there's indeed a noticeable (though low) signal loss in the radio, 
* And the 3 MHz band-pass  - I'm still struggling to make it work.

All of this adds complexity; it's two RF switches for each gizmo, signal routing creativity stretch and... Loss.

### The Light Edition

After pondering, I decided to create a new version without those extras, reducing the total bill of materials, the insertion loss and doing what the board is meant to do: Reliably tapping the signal disturbing the radio a minimum.

This resulted in the [Light Edition](https://github.com/rfrht/FT991A-PAT/tree/PAT-Light) branch: quicker, less loss, cheaper and easier to build - and I'll be probably making this revision the Master one (after the BPF test) and moving the other one with bells and whistles to the Experimental branch.

![Panadapter - Full Edition](https://rf3.org:8443/q/pat-991a/pat-991-full.jpg) versus ![Panadapter - Light Edition](https://rf3.org:8443/q/pat-991a/pat-991-le.jpg)

*Full Edition PCB comparing with the Light Edition*

I would also like to gauge if is there any interest from the public if are you interested in having a user-selectable toggle RF switch - I could provide (like existing in Rev. O) a GPIO line in tandem with the TX9 line, joined by the "OR" port - so either the GPIO coming from the SDR or the TX9 signal would flip the RF switch to off, stopping entirely any signal tap from the IF signal - this would only add a resistor and a SMD "OR" logic IC.

I would be delighted to hear from you.

73 de [PY2RAF](https://www.qrz.com/db/PY2RAF).

## [Home](https://github.com/rfrht/FT991A-PAT/wiki/)