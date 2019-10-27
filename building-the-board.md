# Building the board

Use this [circuit board gerber file](https://github.com/rfrht/FT991A-PAT/raw/master/Design/board-gerbers.zip) and order from your favourite PCB fab. I would recommend [JLCPCB](https://jlcpcb.com/quote), all it takes is upload the gerber ZIP file (DO NOT uncompress it) and pay for it. And it is cheap ($2 for 5 boards).

The Bill of Materials is provided in a format that contains Digikey's part number - Just upload the [BOM .CSV file](https://raw.githubusercontent.com/rfrht/FT991A-PAT/master/Design/bom-ft991-panadapter.csv) to [Digi-key's shopping cart](https://www.digikey.com/ordering/ShoppingCart). It will load automagically in your shopping cart.

Revision N currently costs $2 for PCB and around $20 for parts (before shipping & tax).

![Revision N unpopulated board - top side](https://rf01.org:8443/q/pat-991a/unpopulated-board-top.jpg)

*Revision N unpopulated board - top side*

![Revision N unpopulated board - bottom side](https://rf01.org:8443/q/pat-991a/unpopulated-board-bottom.jpg)

*Revision N unpopulated board - bottom side*

In order to assemble the board, you will need **good** soldering skills and a steady hand, since this is a [small](https://rf01.org:8443/q/pat-991a/02-pat-scale.jpg), 100% SMD board and some footprints are really challenging, such as the PE4259 RF switch, the AND gate or even the tiny 0805-sized inductors. If you don't have a professional solder station with a thin tip, you could resort to a USB Soldering Iron, powered by a Power Bank. Yup, it works!
Estimated effort: Around 1h-1h30 to solder the entire board.

Some devices (all Q and D devices) are ESD-sensitive. So ensure that you have countermeasures against it, especially in low humidity environments.

Last but not least, after finishing the board, do not skip the obvious testing: checking continuity, looking for shorts in close solderings and a dry run outside the radio checking for heating. The board should draw **no more than 10 mA** in the 13.8V supply line.

Do yourself this favour.

## Finished board

![Revision N fully assembled board - bottom side](https://rf01.org:8443/q/pat-991a/assembled-board-bottom.jpg)

*Revision N fully assembled board - bottom side*

![Revision N fully assembled board - top side](https://rf01.org:8443/q/pat-991a/assembled-board-top.jpg)

*Revision N fully assembled board - top side*


## [05 - Main Unit USB Controller Replacement](https://github.com/rfrht/FT991A-PAT/wiki/usb-controller-replacement)