For an optional wireless build, there are a few extra steps:

- the capacitor
- the battery
- the power switch

You can also leave off the TRRS connector if desired.

I would do all the soldering with the MCU off the board.

First, solder the decoupling capacitor while there are no battery wires in the way.
The capacitor goes along the board edge under the USB connection.

Wiring the battery leads is delicate. 
They can be wired to the pads along the board edge or to the pads at the bottom end of the MCU.
The pads at the bottom end of the MCU give more clearance between
 the battery's circuitry bump and the MCU's USB bump.

Next: [Reset (Optional)](Reset%20(Optional))
Place the battery between the MCU sockets and judge how much you want to trim the wires.
One approach is threading the wires through the pad holes, leaving and bending over a bit extra, 
and soldering from the bottom side.
Going through the pad helps in getting the wires to stay in place while soldering.
You can always trim a bit more, but you can't untrim.
Be careful to not short the wires together while trimming, handling or soldering.
Trim each wire separately, _not_ together.
Tinning each wire can help insert through the pad.

Finally, solder the power switch. 

Next: [Reset (Optional)](Reset%20(Optional))