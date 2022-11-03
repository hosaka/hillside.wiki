## Nice!nano wireless MCU

A nice!nano provides a wireless option. A high profile socket is best to provide more space under the MCU for the battery instead of the low profile sockets.

You do not _need_ the power switch and decoupling capacitor if you want to solder the battery to the nice!nano directly, but I would recommend using them.

| Part  | Type  | Count | Shops  | Cost  |
| ---   | ----  | ----:   | --- | ---: |
| Nice!nano  |  | 2 | [MKUltru](https://mkultra.click/nice-nano-v2/), [LittleKeyBoards](https://www.littlekeyboards.com/collections/new-products/products/nice-nano) | $50 |
| Battery  | 301230 110mAh | 2 | [MKUltra](https://mkultra.click/301230-lipo-battery-with-jst-connector/),  | $8|
| Power switch  | C&K JS Series JS202011AQN  | 2 | [Mouser](https://www.mouser.com/ProductDetail/CK/JS202011AQN?qs=LgMIjt8LuD%252Bmsz6wAeWWtQ%3D%3D), [Digi-Key](https://www.digikey.com/en/products/detail/c-k/JS202011AQN/1640096), [LCSC](https://www.lcsc.com/product-detail/Slide-Switches_C-K-JS202011AQN_C221662.html) | $1 |
| Decoupling capacitor  | SMT 0805 4.7uF 6.3v| 2 | [Mouser](https://www.mouser.com/ProductDetail/Samsung-Electro-Mechanics/CL21A475KPFNNNE?qs=yOVawPpwOwmSlN4VFiPp3g%3D%3D), [Digi-Key](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL21A475KPCLNNC/3888075), [LCSC](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_YAGEO-CC0805KKX7R5BB475_C520073.html) | $1 |


- The battery leads are soldered to the board, so it does not need a connector.
- The power switch is double pole double throw as the double pole mount is sturdier; this model is also symmetric, which is important for a reversible board. The listed switch is side activated, there is a JS Series top activated one with an identical footprint that would work fine as well (part JS202011CQN).
- The capacitors mitigate power surge when turning on the battery. They are already present on the nice!nano MCU, so are not needed with that wireless MCU. They only need to handle 4.2v, but a bit more capable is rarely bad.


## Hillside 46/40

A wider footprint gives more options for the power switch, which the factory can also install as part of the PCBA.

| Company | Model | LCSC # | Cost | 
| ---     | ---   | ---    | ---  | 
Korean Hroparts Elec | K3-2235D-F1  | C189615  |.17 @ 2+ |
