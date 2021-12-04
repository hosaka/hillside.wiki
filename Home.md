Hillside is a split ergonomic keyboard
  with 3x6+4+2 choc-spaced keys with the Ferris' aggressive stagger,
  a longer thumb arc and a break-off pinky column.
This wiki describes what you need to order and build your board.

![Keyboard with nice!nano and switches](image/nice_pair_stacked.png "Keyboard with nice!nano and switches")

Hillside is provided as gerber and KiCad files for ordering the PCB, build documentation, and QMK and ZMK firmware files.
See the [README](https://github.com/mmccoyd/hillside) for Hillside's features, firmware access, and rationale.

## PCB Manufacturing
The gerber and drill files to send to a manufacturer are
  [here](https://github.com/mmccoyd/hillside/tree/master/kicad/gerber_hillside/).
If you would like to make changes, the KiCad 5.1.10 files are
  [here](https://github.com/mmccoyd/hillside/tree/master/kicad/).
The KiCad files load and plot gerber files with the latest KiCad version 5.1.12,
  though I have not manufactured and tested with that version.

Just zip up the gerber folder and order. I used [JLCPCB](https://jlcpcb.com) for the final prototype and [AllPCB](https://allpcb.com) for earlier ones with settings of: 10mil trace, 0.4mm via hole, 2 layers, 1.6mm board, 1oz copper, and 98 x 137mm size. Other options can be found with [PCBShopper](https://pcbshopper.com/).

The cost of fabrication is around $11 plus $13 to $27 shipping (for 5 PCBs or 2.5 keyboards) for a board with a simple solder mask and finish.

## Soldering Skills

The Hillside through-hole parts are easy with good soldering technique.
The SMT parts require a more careful touch, but are deliberately at the larger and easier end of SMT component sizes. Both likely benefit from a bit of magnification to see the details of the solder joint as it is being created.

Some introductory guides may help those who have not done small soldering.
- Adafruit: [Guide To Excellent Soldering](https://learn.adafruit.com/adafruit-guide-excellent-soldering)
- SparkFun:
     - [How to Solder: Through-Hole Soldering](https://learn.sparkfun.com/tutorials/how-to-solder-through-hole-soldering/all)
     - [Troubleshooting Tips](https://learn.sparkfun.com/tutorials/sparkfun-troubleshooting-tips)

These videos cover tools and through-hole and SMT soldering.
- Mr SolderFix:
    - [How To Solder SMD Correctly - Part 1 /SMD Soldering ](https://www.youtube.com/watch?v=EW9Y8rDm4kE)
    - [How To Use flux / When To Use Flux || Great Tips + Advice](https://www.youtube.com/watch?v=zXIXVRw69t0)
- BEST Norman Meir:
    - [Lead Free SOT23 Installation](https://www.youtube.com/watch?v=iQujMK_rju0) with 0.5mm SAC305.
- EEVblog:
    - [Soldering Tutorial Part 1 - Tools](https://www.youtube.com/watch?v=J5Sb21qbpEQ)
    - [Soldering Tutorial Part 2 - Though Hole](https://www.youtube.com/watch?v=fYz5nIHH0iYß)
    - [Soldering Tutorial Part 3 - Surface Mount](https://www.youtube.com/watch?v=b9FC9fAlfQE&t=0s)

A bad soldering job will increase your frustration and likely require debugging.
A good clean soldering job is likely to lead to a trouble free assembly.

## Tools and Parts

To build your board, you will need a temperture controled soldering iron. The core parts for the board are MCUs and sockets, diodes, TRRS jacks, switches and keys.
See [Tools and Parts](./Tools%20and%20Parts) for the details.

For options such as tenting, encoders, haptic feedback or a trackball,
  see [Tenting and Optional Parts](./Tenting%20and%20Optional%20Parts).

For a wireless Nice!nano build, you will also need a battery, power switch, and a capacitor;
  see [Wireless Nicenano Parts](./Wireless%20Nicenano%20Parts).

## Building

It is strongly recommended that you read this entire wiki before starting work.

The build links to the right will step you through
 constructing your board.

**All components go on the top side of the board.**
(Well, you *could* put the diodes on the bottom, but on top they are hidden by the switches.)

**The MCUs go with the side with the components face down.**
