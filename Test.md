You should now test that the work so far was successful.
Any issues will be much easier to fix before switches are added.

The board halves should now look like this,
  though displayed here with the right MCU not yet inserted into its sockets.

![Board halves with LEDs, diodes, reset, TRRS, sockets, and MCUs all on top](image/socketed_pair.png "Socketed pair of boards with LEDs, diodes, reset, TRRS, and MCUs")

To test the board, the MCU needs to be flashed with the firmware.
See [QMK](https://docs.qmk.fm/#/newbs) for instructions.

When plugging and unplugging your board, never plug or unplug the TRRS cable with the USB-C connected, you risk shorting out and damaging the MCU! Always disconnect the USB-C before plugging or unplugging the TRRS cable!

With the default firmware,
  the left side is the side normally connected to the computer.
Plug the left side into the computer to test that all the LEDs light and that each key produces
  a response.
To 'press' at each switch, short together the contacts of the footprint with tweezers.

You can see the keypresses with QMK configurator's [key test page](https://config.qmk.fm/#/test/).
It will flash and color in the keys as you send those keycodes from the keyboard.

![Left board plugged in shorting switch with tweezers](image/testing_one.png "Testing left board")

Once you have tested the left side, test the right.
If you plug the right side into the computer,
  that MCU will think it is socketed on the left side of the board,
  so you will still get letters from the left half.
This is normal, but will still let you test that the LEDs and switches work.

Now disconnect the right side from the computer.
With both sides not powered,
  connected them to each other with the TRRS cable.
Then reconnect the left side to the computer
  and test that that both sides send the expected keycodes and all the LEDs work.

![Full board plugged in shorting switch with tweezers](image/testing_both.png "Testing full board")

If you have:
- a row of switches that does not register,
    - check the solder connection of that row at the MCU.
- a column that does not register,
   - check that column connection at the MCU.
- scattered single switches that do not register,
  - check the solder connection for the diodes of those switches.
- right side does not register when connected to the left,
   - check the TRRS connections.  

See the [schematic](https://github.com/mmccoyd/hillside) for how the switch rows and columns are numbered and connected to pins on the MCU.

Next: [Switches](Switches)
