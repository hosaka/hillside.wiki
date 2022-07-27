## Tenting Hardware Options

Tenting can make things much more ergonomic by stressing the wrists less. You can do that with a book, some wood, or with a tenting puck and more sophisticated camera mounting components. SplitKB created the keyboard tenting puck that Hillside is designed for. Yet choc switch bodies are closer than the MX keys the puck was likely meant for. So some screws with narrower heads may help. I'm testing narrow head screws from McMasterCarr. UPDATE

| Part  | Type  | Count | US Shops  | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| Tenting Puck | SplitKB | 2 | [SplitKB](https://splitkb.com/collections/keyboard-parts/products/tenting-puck) | $35 |
| Tenting screws  | M2 | 8 | McMasterCarr | |

For throwing in a bag, a small tripod option is:

| Part  | Type  | Count | US Shops  | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| Camera micro-tripod  | Manfrotto Pocket Tripod 1/4"  | 2 | various photo shops, [SplitKB](https://splitkb.com/products/manfrotto-pocket-tripod) |$60 |


To tent higher or for a desk, an option is a photography magic arm and cheese plate as base:

| Part  | Type  | Count | US Shops  | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| Magic arm | such as [SmallRig 2163](https://www.smallrig.com/smallrig-universal-magic-arm-with-small-ball-head-2163.html) | 2 | Amazon | $13 |
| Cheese plate | such as [SmallRig 1681](https://www.smallrig.com/smallrig-cheese-plate-1681.html) | 2 | Amazon | $50 |

## Case

For the Hillside 48, there is a [tray case](https://www.thingiverse.com/thing:5381637) created by chewiedies
 with flat, legged and tented battery compartment options.

## Encoders

Alps EC11 or EC12 encoders fit the footprints and are available with matching knobs at various keyboard
stores. Some have an extra plastic stub on the bottom that would go through the board. If you get one with the extra stub, just cut it off with snips as I did not add a hole for it.

## Haptic Feedback

If you'd like tactile feedback of keypresses or modes, you can mount a haptic board above the MCU.

| Part  | Type  | Count | US Shops  | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| Pimoroni Haptic Buzzz | PIM452 | 1 | [Digi-Key](https://www.digikey.com/catalog/en/partgroup/drv2605l-linear-actuator-haptic-breakout-board/90539) | $15 |
| I2C Resistors | 0805 roughly 4.7 kOhm 5% 1/8W to 1/4W | 2 | [Digi-Key](https://www.digikey.com/en/products/detail/RC0805JR-074K7L/311-4.7KARCT-ND/731274), [LCSC](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_PANASONIC-ERA6AEB472V_C473295.html) | $1 |
| Hex Standoff | M2.5 .45 x 6mm Metal Female Female Threaded | 1 | [Digi-Key](https://www.digikey.com/en/products/detail/keystone-electronics/24381/1532919) | $1 |
| Machine Screw | M2.5 .45 x 4mm | 2 | [Digi-Key](https://www.digikey.com/en/products/detail/29300/36-29300-ND/2746317) | $1 |

I used a spacer that is 5.0mm in diameter, [732-12827-ND](https://www.digikey.com/en/products/detail/970060154/732-12827-ND/9488531). But wider clearance from the MCU pins is good, so the spacer listed above is 4.5mm in diameter. The 6mm vertical clearance between boards worked well with a socketed MCU, but it is possible that a 5mm clearance could also. UPDATE

## Trackball
The Hillside 48 has mount holes around the upper thumb key for an optional Pimoroni trackball, though I have not tried it. It is a very coarse resolution trackball. You would need to hand wire it to the I2C header that was laid out for the haptic feedback.
