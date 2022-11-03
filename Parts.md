# Parts

The parts to create the keyboard are described below.
A few extra of the smaller parts is a good idea
 as sometimes things go wrong or get lost,
 especially diodes and LEDs.

In many cases just the footprint and specification matters, e.g. SOT-23 and BAV70, not the exact part or source.
I've listed the specification and footprint but also specific parts and sources that I used or that seem like good choices. 
The sources are mostly focused on the USA, where I am.

On the Hillside 52 or 46, having the factory do PCBA saves sourcing many of these parts. This includes the SMT diodes, resistors, capacitors and ESD chip. Also optionally the reset on both and the battery power switches on the 52.

## Board Hardware

At its core, the board needs MCUs, diodes, TRRS jacks and optionally reset switches. The models differ in how many diodes they use: 24, 28 or 30 for the Hillsides 48, 52 and 56.

| Part  | Type  | Count | Shops  | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| MCU    | ProMicro, Elite-C, Nice!nano | 2 |  [Keebio](https://keeb.io/collections/diy-parts/products/elite-c-low-profile-version-usb-c-pro-micro-replacement-atmega32u4), [MKUltra](https://mkultra.click/elite-c-v4/), [LittleKeyboards](https://www.littlekeyboards.com/collections/mcus/products/elite-c-v3)   | $36  |
| Diodes |  BAV70 SOT-23 | 24, 28 or 30  | [Digi-Key](https://www.digikey.com/en/products/detail/panjit-international-inc/BAV70-AU-R1-000A1/14660844), [Mouser](https://www.mouser.com/ProductDetail/Toshiba/BAV70LM?qs=BZBei1rCqCActe0RKyHdcw%3D%3D), [LCSC](https://lcsc.com/product-detail/Switching-Diode_Jiangsu-Changjing-Electronics-Technology-Co-Ltd-BAV70_C68978.html) | $5 |
| TRRS Jack | MJ-4PP-9 or PJ-320A | 2 | [MKUltra](https://mkultra.click/pj-320a-3-5mm-trrs-jack/), [Keebio](https://keeb.io/products/trrs-jack-3-5mm), [Amazon](https://www.amazon.com/uxcell-Connector-Female-Socket-PJ-320A/dp/B07KY8NMD5), [LCSC](https://lcsc.com/product-detail/Audio-Connectors_XKB-Connectivity-PJ-320A_C2884926.html) | $1 |
| Reset Switch  | 5.2 x 5.2 mm | 2 | Alps SKQG at [Mouser](https://www.mouser.com/ProductDetail/Alps-Alpine/SKQGAFE010?qs=N5Jky1br14NfR%252BVUVAoP9A%3D%3D), COMAX at [Digi-Key](https://www.digikey.com/en/products/detail/apem-inc/MJTP1117/1795496), [SparkFun](https://www.sparkfun.com/products/8720), [LCSC](https://lcsc.com/product-detail/Tactile-Switches_ALPSALPINE-SKQGAFE010_C202424.html) | $1 |

Either the Alps SKQG or a COMAX work as the reset switch.

The Hillside 46 ESD protection uses these additional parts:

| Part  | Type  | Count | Shops  | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| ESD chip | SRV05-4 | 2 |  [Digi-Key](https://www.digikey.com/en/products/detail/semtech-corporation/SRV05-4ATCT/2603596), [Mouser](https://www.mouser.com/ProductDetail/Semtech/SRV05-4ATCT?qs=rBWM4%252BvDhIeXn6TwZ0a5VQ%3D%3D), [LCSC](https://lcsc.com/product-detail/TVS_ProTek-Devices-SRV05-4-P-T7_C85364.html)   | $2  |
| Decoupling capacitor  | SMT 0805 4.7uF 6.3v| 4 | [Mouser](https://www.mouser.com/ProductDetail/Samsung-Electro-Mechanics/CL21A475KPFNNNE?qs=yOVawPpwOwmSlN4VFiPp3g%3D%3D), [Digi-Key](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL21A475KPCLNNC/3888075), [LCSC](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_YAGEO-CC0805KKX7R5BB475_C520073.html) | $1 |




With parts availability currently uncertain,
here are 
[DigiKey](https://www.digikey.com/en/products/filter/diodes-rectifiers-arrays/286?s=N4IgjCBcpgTAnBaIDGUBmBDANgZwKYA0IA9lANogAsADAKwDM88IxtdVYNr19tLAXWIAHAC5QQAZVEAnAJYA7AOYgAvsTDwAHC2RpIWPEVIUQ3ISDETp85WuIBaOlFD7DBYmUiVYIAavUQX28QACEAQQA1AHZzVSA)
and 
[Mouser](https://www.mouser.com/c/semiconductors/discrete-semiconductors/diodes-rectifiers/diodes-general-purpose-power-switching/?package%20%2F%20case=SOT-23%7C~SOT-23-3&series=BAV70~~BAV70L&active=y&rp=semiconductors%2Fdiscrete-semiconductors%2Fdiodes-rectifiers%2Fdiodes-general-purpose-power-switching%7C~Series)
searches for the diodes.
Each diode is: BAV70, packaged as SOT-23-3, supplied as cut tape.

<details>
Of the two reset switches, the Alps seems well regarded for keyboards,
 though the COMAX should function just as well.
Both fit the footprint on the PCB.
The Alps SKQG and COMAX both have legs 1.0 wide, centers 3.7 apart, and extending to 6.4mm.
Their spec sheets each suggest a footprint with pads 1.1 x 1.8 with centers 3.7 and 6.2 apart, which is what Hillside has.

The switch details are:

- Alps SKQG [SKQGAFE010](http://www.alps.com/prod/info/E/HTML/Tact/SurfaceMount/SKQG/SKQGAFE010.html) available from
[Mouser](https://www.mouser.com/ProductDetail/Alps-Alpine/SKQGAFE010?qs=N5Jky1br14NfR%252BVUVAoP9A%3D%3D)
with 100 grams force.  
- COMAX RS-187R05A2-DS MT RT
available from
[Digi-Key](https://www.digikey.com/htmldatasheets/production/877745/0/0/1/rs-187r05-ds-mt-rt-drawing.html)

JLCPCB's available basic tactile switch, TS-1187A-B-A-B [#C318884](https://lcsc.com/product-detail/Tactile-Switches_XKB-Connectivity-TS-1187A-B-A-B_C318884.html), has a leg profile that extends just 0.1mm (+- 0.25mm) further than the Alps and COMAX ones, though the pads of their suggested footprint are much larger and the body is 0.1mm smaller.

SparkFun also carries this switch, though I'm not sure whose version they have.

You can also go without the reset switch as you can set a key on a layer to do that.
Or with tweezers you can briefly connect the two vias on the reset footprint, or their connected pads.
</details>

## MCU Sockets

It is highly recommended that you socket the MCU as insurance against a damaged MCU bricking half of the keyboard. Or of a year from now wanting the latest cool MCU instead of the one soldered to your keyboard with the 24 closely spaced pins it came with. So I'm only going to go over the socketed approach. (The non-socketed approach does not need any extra parts anyway beyond the square pins that came with your MCU, pin that don't work with either of the below options.)

There are two main options:
- If you *ever* think you might want to use a wireless nice!nano, you want to use higher profile sockets to provide battery space under the facedown MCU. Of the higher profile sockets, Mil-Max has a higher profile socket that has just enough clearance for the MCU and battery. You can get similar machine pin sockets from several sources.

| Part  | Type  | Count | US Shops | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| Machine pin female sockets | 0.1" pitch, single row of 12 | 4 | [MKUltra](https://mkultra.click/mill-max-micro-controller-sockets-and-pins/) | $10 |
| MCU pins | Mil-Max pin: 3320-0-00-15-00-00-03-0 | 48 | [MKUtra](https://mkultra.click/mill-max-micro-controller-sockets-and-pins/), [DigiKey](https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/3320-0-00-15-00-00-03-0/4147392), LittleKeyboards   |  $5 |

There are also longer .5" pins P/N 3320-1-00-15-00-00-03-0. 
The [nRFMicro wiki](https://github.com/joric/nrfmicro/wiki/Sockets) has more information on machine pin sockets.

- If you will *never* use a nice!nano wireless MCU, the common choice is ultra low Mil-Max headers and brass pins. The 48 pins come loose and you need to push them into the sockets to align them in a row before soldering the pins to the MCU, but the MCU sits a few millimeters lower as a result.

| Part  | Type  | Count | US Shops | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| Machine pin female sockets | Mil-Max Ultra Low header: 315-43-112-41-003000 | 4 | [MKUtra](https://mkultra.click/mill-max-micro-controller-sockets-and-pins/) $2.50 ea, [Digi-Key](https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/315-43-112-41-003000/4455232) $3.20 ea., Mouser $2.60 ea., [LittleKeyboards](https://www.littlekeyboards.com/products/mill-max-ultra-low-profile-sockets) $2.25 ea. | $10 |
| MCU pins | Mil-Max pin: 3320-0-00-15-00-00-03-0 | 48 | [MKUtra](https://mkultra.click/mill-max-micro-controller-sockets-and-pins/), [DigiKey](https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/3320-0-00-15-00-00-03-0/4147392), LittleKeyboards   |  $5 |



## Switches, Keycaps, Cables

You'll need switches, keycaps, a USB cable to your computer, and a common TRS cable or a less common TRRS cable to connect the keyboard halves.

| Part  | Type  | Count | US Shops  | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| Switches | Choc v1 | 48, 52 or 56 |  [MKUltra](https://mkultra.click/choc-switches), [LittleKeyBoards](https://www.littlekeyboards.com/collections/keyboard-switches), [MechanicalKeyboards](https://mechanicalkeyboards.com/shop/index.php?l=product_detail&p=6340), [SplitKB](https://splitkb.com/collections/switches-and-keycaps/products/kailh-low-profile-choc-switches)  | $33 |
| Keycaps | Choc v1 | 48, 52 or 56 |  MBK: <br>-MKUltra ([black/white](https://mkultra.click/mbk-choc-keycaps), [dyed colors](https://mkultra.click/mbk-colors/), [factory colors](https://mkultra.click/mbk-factory-colors/)) <br> -LittleKeyboards([black/white big kit](https://www.littlekeyboards.com/collections/new-products/products/mbk-choc-low-profile-keycaps), Legend, Glow) <br> -SplitKB ([colors](https://splitkb.com/collections/switches-and-keycaps/products/coloured-blank-mbk-choc-low-profile-keycaps)) <br> MoErgo POM: [SplitKB](https://splitkb.com/collections/switches-and-keycaps/products/moergo-mcc-profile-1u-keycap), [MKUltra](https://mkultra.click/moergo-mcc-pom-1u-keycap/) <br>Artisan: [Asymplex](https://www.asymplex.xyz/category/choc)    | $19 |
| TRS or TRRS cable | 3.5mm  | 1 | [TripLite](https://www.tripplite.com/3.5mm-mini-stereo-audio-cable-for-microphones-speakers-headphones-male-1-ft~P312001) 1' angled or straight plastic <br>[Keebio](https://keeb.io/collections/diy-parts/products/trrs-cable?variant=8139444519018) 1' and 3', angled or straight<br>Mouser [SparkFun](https://www.sparkfun.com/products/14163) 1' angled <br>[Hosa CMM-100.8RR](https://www.adorama.com/hocmm1008rr.html) 8" angled <br>[Teenage Engineering](https://www.chicagomusicexchange.com/products/teenage-engineering-po-multi-colored-sync-cable-kit-1072792) 6" straight <br>[Cable Mart](https://www.mycablemart.com/store/cart.php?m=product_detail&p=5768) 6" angled <br> Search: short 3.5mm TRS cable| $7 |
| USB-C cable |    | 1 | [Boardsource](https://boardsource.xyz/store/5f2ef9f22bf5e8714a60f62f) 3' USB-A to C, very flexible silicon <br>[Keebio](https://keeb.io/collections/diy-parts/products/usb-c-to-usb-c-cable)  3' and 1' USB-C to C<br>[Tripp Lite U420-001-RA](https://www.digikey.com/en/products/detail/tripp-lite/U420-001-RA/15298679) 1' angle to straight USB-C to C <br>[Adafruit](https://www.adafruit.com/product/4432) 90 degree angle adaptor USB-C to C|  $12 |   

- You do *not* need a super high speed USB-C cable,
  there is not much traffic from a keyboard to the computer.

## Feet

The simplest 'stand' is flat on a desk, for which some small silicon feet will keep the pin bottoms and your desk separate.

Separating all the pads and pins on the board bottom from anything conductive you might put it on is a good thing. The high tech way is to add a conformal coating. A low tech version of that is Plasti-Dip. Most just add plastic bump-ons or something like a cut-to-fit mouse pad or kitchen drawer lining.

| Part  | Type  | Count | US Shops | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| Silicon Feet | 2mm such as 3M SJ5302   | about 16 to 30 | Amazon | \$8 |

More bump-on options: [Hexagons 3.2 or 1.6mm](https://www.mouser.com/ProductDetail/3M-Electronic-Specialty/SJ-5201-LT.BROWN?qs=fltJrqpyVmUyyECodR4FZw%3D%3D), [Dragon Grips .5mm](https://dragon-grips.com/collections/multi-use-grips)

# Optional


LEDs add some visual feedback of any modes the keyboard is in.

| Part  | Type  | Count | Shops | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| LEDs   | SK6812-MINI-E | 10 | [Digi-Key](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4960/14302512), [Keebio](https://keeb.io/collections/diy-parts/products/sk-6812-mini-e-rgb-leds-12-pack), CustomKBD, [Adafruit](https://www.adafruit.com/product/4960), [KeyHive](https://keyhive.xyz/shop/rgb-leds) | $3 |
