# Core Nep 0 v14: wiring plan

Draft, 27 December 2026. Uses one ZNP-K1 board and one 400 W PSU, both under the deck.

| Board port | Goes to | Notes |
|---|---|---|
| X motor | Motor A, rear **right** (belt A, lower) | About 1 m of extension |
| Y motor | Motor B, rear **left** (belt B, upper) | About 1 m of extension |
| Z motor | Left pair of Z motors | Two motors on one output, as stock |
| E1 socket (new TMC2209) | Right pair of Z motors | Pins used by Hephaestus on the Neptune 4 Max: step PB1, dir PB2, enable PB0, UART PB6. Confirm on your board |
| Toolhead cable | Stock toolhead | Ribbon version on both donors. The route drawn (board, up the rear corner, post, loop to the head) needs about 1.9 m: 1.3 m fixed and 0.6 m of loop. The stock ribbon is very likely too short, so it needs an extension or a main board mounted higher at the back. It also carries the hotend heater current, so do not extend it with thinner wire |
| Bed power board (ZNP-MOS25) | Between the PSU and the bed | The Plus switches its bed through this separate board. Take it from the donor, with its control lead to the mainboard |
| Bed heater | Stock 320 bed, from the bed power board | 24 V, 320 W, so about 13 A. Reuse the stock cable or the same thickness. Leave about 650 mm free above the deck for the 385 mm of travel, with strain relief at both ends |
| FAN3 header (pin PC9) | Rear fan bar, two 6025 blowers | 24 V. About 0.4 A each, going by a compatible replacement fan. Stock wiring runs the bar in parallel with the part fan through its top switch; FAN3 lets the slicer control it. About 1.2 m of cable. Check plug and polarity on your board |
| Stock fan plug, FAN6 in the Elegoo wiki | Main board fan, stock 6010 (60 x 60 x 10 mm) | Leave it in the plug it came from. The config runs it together with the heat break fan on pin PC7. Not drawn in v14, so leave room for it under the deck |
| Bed thermistor | Stock bed | Same loop as the heater cable |
| Bed accelerometer | Not connected | The toolhead one covers both axes |
| Screen | Front skirt opening | |
| PSU | Under the deck | Earth the frame, the bed and both metal panels, if they are metal |

The second board and PSU are spares. Joining both Neptune boards into one Klipper setup is unproven, and v14 does not need it.

Read the wattage on your hotend heater before power-on. Sources give 50, 60 and 80 W. With the 320 W bed and about 19 W of fan bar, 80 W would pass the 400 W supply.

## Safety

- Mains and the PSU sit in a closed space under the deck. Have someone qualified check the mains wiring, the fuse, the switched inlet and the earth before power-on.
- Keep the skirt vents clear, and add a fan if the drivers or PSU run hot.
- Keep the bed cable away from the screws and the sync belts.
