Hillside is a split ergonomic keyboard
  with 3x6+4+2 choc-spaced keys with the Ferris' aggressive stagger,
  a longer thumb arc and a break-off pinky column.
This wiki describes what you need to order and build your board.

![Keyboard with Nice!nano and switches](image/nice_pair_stacked.png "Keyboard with Nice!nano and switches")

Hillside is provided as KiCad files, zips of the files for ordering the PCB, 
  build documentation, and QMK and ZMK firmware files.
See the [README](https://github.com/mmccoyd/hillside) for Hillside's features, firmware access, and rationale.

## KiCad 6

The dev branch has updates that migrate the project to KiCad 6,
 some cleanups enabled by that and some tweaks of the edge cuts.
I'm building and testing those changes now and should make a release of them soon.

## PCB Manufacturing
The gerber and drill files to send to a manufacturer are
  under [releases](https://github.com/mmccoyd/hillside/releases) 
  and in the commits history.
If you would like to make changes, the KiCad 5.1.10 files are
  [here](https://github.com/mmccoyd/hillside/tree/master/kicad/).
The latest KiCad, v5.1.12,
  loads the KiCad files and plots gerber files,
  though I have not manufactured and tested with that version.

To order,
  just upload to a [PCB manufacturer](https://pcbshopper.com/)
  the gerber file zip from the
  [current release](https://github.com/mmccoyd/hillside/releases).
I used [JLCPCB](https://jlcpcb.com) for the final prototype
 and [AllPCB](https://allpcb.com) for earlier ones
 with settings of: 10mil trace, 0.4mm min drill hole/via size, 2 layers,
 1.6mm board, 1oz copper, and 98 x 137mm size.

One thing that the fab might ask about is within the encoder footprint 
  along the bottom of the board.
That footprint handles either a choc switch or an encoder.
Yet the choc switch's right stabilizer hole 
   is *right* next to the ground pin hole for the encoder.
If the stabilizer hole was the normal non-plated through-hole, 
  they likely would complain that the two were too close.
So the stabilizer hole is described as a plated though-hole 
  and there is a note in the readme
  within the gerber folder describing 
  that it is fine if it joins with the adjacent 
  plated through-hole ground pin for the encoder.
But they may not read that note and may ask about it.

The fabrication cost is around $11 plus $13 to $27 shipping
 (for five PCBs or two and a half keyboards)
 for a board with a simple solder mask and finish.

## Soldering Skills

The Hillside through-hole parts are easy with good soldering technique.
The SMT parts require a more careful touch but are larger and easier SMT sizes.

The below are good guides and examples of the technique to use and the results
  you are aiming for.
Somewhat less pristine results than that will also work,
  *provided* you use flux first and heat the joints, not just the solder.
I found the SOT23 diodes less work than through-hole or single SMT diodes,
 but any SMT requires a more delicate touch and thin solder
 if you want it looking very nice with minimal sloped sides.
A bit clunkier of a job is not much different than good through-hole work.

A bit of magnification to see the details of the solder joint as it is being created
  is also helpful for those with more than 20 year old eyes.

Some introductory guides may help those who have not done small soldering.
- Adafruit: [Guide To Excellent Soldering](https://learn.adafruit.com/adafruit-guide-excellent-soldering)
- SparkFun:
     - [How to Solder: Through-Hole Soldering](https://learn.sparkfun.com/tutorials/how-to-solder-through-hole-soldering/all)
     - [Troubleshooting Tips](https://learn.sparkfun.com/tutorials/sparkfun-troubleshooting-tips)

These videos cover tools and through-hole and SMT soldering.
- BEST Norman Meir:
    - [Lead Free SOT23 Installation](https://www.youtube.com/watch?v=iQujMK_rju0) Shows soldering the diodes' SOT23 format using 0.5mm SAC305 solder and a conical tip.
- EEVblog:
    - [Soldering Tutorial Part 1 - Tools](https://www.youtube.com/watch?v=J5Sb21qbpEQ)
    - [Soldering Tutorial Part 2 - Though Hole](https://www.youtube.com/watch?v=fYz5nIHH0iYß) on flux and heating the pad and pin, bad joints, solder wick. For the sockets, TRRS and switches. Up to 25:20, plus end summary at 32:20.
    - [Soldering Tutorial Part 3 - Surface Mount](https://www.youtube.com/watch?v=b9FC9fAlfQE&t=0s) Mostly up to 14:00 for basic tack and solder technique with 0.5 mm solder.
- Mr. SolderFix: (warning: load opening music)
        - [How To Solder SMD Correctly - Part 1 /SMD Soldering ](https://www.youtube.com/watch?v=EW9Y8rDm4kE) Very precise technique, though with 0.25 mm solder for the later fine pitch stuff and I believe the SOT23 as well. Up to 4:30.
        - [How To Use flux / When To Use Flux || Great Tips + Advice](https://www.youtube.com/watch?v=zXIXVRw69t0) General techniques for fixing or cleaning up soldering.

A bad solder job will increase your frustration and likely require debugging.
A good clean solder job is likely to lead to a trouble-free assembly.


## Tools and Parts

To build your board, you need a temperature-controlled soldering iron.
The core parts for the board are MCUs and sockets, diodes, TRRS jacks, switches and keys.
See [Tools and Parts](./Tools%20and%20Parts) for the details.

For options such as tenting, encoders, haptic feedback or a trackball,
  see [Tenting and Optional Parts](./Tenting%20and%20Optional%20Parts).

For a wireless Nice!nano build, you will also need a battery, power switch, and a capacitor;
  see [Wireless Nicenano Parts](./Wireless%20Nicenano%20Parts).

## Building

It is highly recommended that you read this entire wiki before starting work.

The build links to the right will step you through
 constructing your board.

**All components go on the top side of the board.**
(Well, you could put the diodes on the bottom instead,
  but on the top they are protected and hidden by the switches.)

**The MCUs go with the side with the components face down.**
A sure way to check is to match up the pin labels on the MCU
 with the hole labels on the side of the board you are putting the MCU on,
 the current top side.

If you are breaking off the outer columns for a 5 column board, the center break-off connector does not always break straight. It can sometimes break in toward the two vias there. Which is fine functionally, but not great aesthetically. I would reinforce the 'board' side of the center connector with say some pliers with some paper between them and the board. After using wire cutters on the two outer connectors to sever them and scoring across the center connector on both sides with a knife.