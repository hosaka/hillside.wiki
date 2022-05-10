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

## Soldering Skills and Tools

You need decent small electronics soldering skills and a _temperature controlled_ iron.
The through-hole parts are easy with good soldering technique.
The SMT parts require a more careful touch but are larger and easier SMT sizes.
See [Soldering Skills and Tools](./Soldering%20Skills%20and%20Tools) for some useful guides and videos.
A bad solder job will increase your frustration and likely require debugging.
A good clean solder job is likely to lead to a trouble-free assembly.


## Parts

The core parts for the board are MCUs and sockets, diodes, TRRS jacks, switches and keys.
See [Parts](./Parts) for the details.

For options such as tenting, encoders, haptic feedback or a trackball,
  see [Tenting, Case and Optional Parts](./Tenting,%20Case%20and%20Optional%20Parts).

For a wireless Nice!nano build, you will also need a battery, power switch, and a capacitor;
  see [Wireless Nicenano Parts](./Wireless%20Nicenano%20Parts).

## Building

It is highly recommended that you read through all the preparation and build pages before starting work.

The build links to the right will step you through
 constructing your board.

**All components go on the top side of the board.**
(Well, you could put the diodes on the bottom instead,
  but on the top they are protected and hidden by the switches.)

**The MCUs go with the side with the components face down.**
A sure way to check is to match up the pin labels on the MCU
 with the hole labels on the side of the board you are putting the MCU on,
 the current top side.