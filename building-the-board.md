# Building the board
[Time-lapse video](https://youtu.be/GDGhqthAV7A )

## A testimonial on SMD soldering and required tools

I won't be discussing here the main unit USB hub replacement - **that** requires advanced soldering skills, way beyond my par and has a chapter of its own.

Coming back to the board, I didn't (and still don't) have a strong background on soldering stuff - This was actually my first SMD enterprise - but guess what: I enjoyed a *lot*.

The RF Switch (PE4259) will be challenging to solder - and the LNA (BFR193) a **genuine pain in the neck**. These will require a looking glass.

You will also exercise extra care when soldering the UMCC/U.FL connectors, assuring that no solder drops gets to the connector - They are not cheap so be careful.

All it took was a thin tip soldering iron - My friend [Hugo](https://www.qrz.com/db/PY2UGO) was kind enough to lend me one of those [El Cheapo Amazon USB soldering irons](https://www.amazon.com/DAOKI-Professional-Soldering-Indicator-Portable/dp/B01EE4WBJU/ref=sr_1_9?crid=2IYCYROLPJ9C7&keywords=usb+soldering+iron&qid=1574894738&s=electronics&sprefix=usb+sold%2Celectronics%2C276&sr=1-9) - and oh boy, they are **perfect** for the job: Thin tip, heats in a jiffy, lightweight, very malleable and comfortable!

Coupled with a [rosin pen](https://www.digikey.com/product-detail/en/mg-chemicals/835-P/473-1033-ND/949475), [thin solder wire](https://www.digikey.com/product-detail/en/chip-quik-inc/RASW.015-100G/RASW.015100G-ND/9681995) and a *very well lighted* and calm environment - Soldering it was, above all things, **FUN**. Yes, you can do it!!!

## Quick Start

1. Use this [circuit board gerber file](https://github.com/rfrht/FT991A-PAT/raw/master/Design/board-gerbers.zip) and order from your favourite PCB fab. I would recommend [JLCPCB](https://jlcpcb.com/quote), all it takes is upload the gerber ZIP file (DO NOT uncompress it) and pay for it. And it is cheap ($2 for 5 boards).

2. The Bill of Materials is provided in a format that contains Digikey's part number - Just upload the [BOM .CSV file](https://raw.githubusercontent.com/rfrht/FT991A-PAT/master/Design/bom-ft991-panadapter.csv) to [Digi-key's shopping cart](https://www.digikey.com/ordering/ShoppingCart). It will load automagically in your shopping cart.

Revision U - Lite Version currently costs $2 for PCB and around $18 for parts (before shipping & tax).

Consider buying extra quantity of components in order to account for any error/mistake.

![Panadapter Board FT-991 Revision T Lite board - top side](https://github.com/user-attachments/assets/618e31f2-e6a5-419c-bb86-331d414e20c0)

*Revision T Lite Version unpopulated board - top side*

![Panadapter Board FT-991 Revision Q Lite board - bottom side](https://github.com/user-attachments/assets/e1234e65-8d15-4fbc-85b7-b59873c287f2)

*Revision T Lite Version - bottom side*

## Assembling the board

In order to assemble the board, you will need reasonable soldering skills and a steady hand, since this is a [small](https://rf3.org:8443/q/pat-991a/02-pat-scale.jpg), 100% SMD board and some footprints are really challenging, such as the PE4259 RF switch and the 2SC5086.
Estimated effort: Around 1h-1h30 to solder the entire board.

Some devices (all Q and D devices) are ESD-sensitive. So ensure that you have countermeasures against it, especially in low humidity environments.

I also found (the hard way) that the El-Cheapo soldering iron that not only is not isolated, but it is also **hot on 5V** in its tip! So ensure to **not have** your board grounded when soldering it, otherwise you might zap the components. You can mitigate it by using a powerbank - since different ground references, it renders the iron essentially isolated.

Another *pro-tip*: Start soldering the small parts, like the RF switch, the transistors, 0805 capacitors, then move to the larger parts.

Last but not least, after finishing the board, do not skip the obvious testing: checking continuity, looking for shorts in close solderings and a dry run outside the radio checking for heating (use your fingers, you should have **no** heated components). The board should draw **no more than 10 mA** in the 13.8V supply line. Check for more information in the upcoming [testing](https://github.com/rfrht/FT991A-PAT/wiki/testing) section.

Do yourself this favor.

## Finished board

![Revision T - Full fully assembled board - bottom side](https://github.com/user-attachments/assets/ca7f009c-9700-4090-973a-c45b9ac48e12)

*Revision T, **Lite version** - fully assembled board - bottom side*

## [05 - Testing](https://github.com/rfrht/FT991A-PAT/wiki/testing)