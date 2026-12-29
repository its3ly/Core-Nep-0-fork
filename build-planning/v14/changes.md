# What changed from v13 to v14

v14 is v13 with rails on Z, a lighter X rail, full side panels and the stock rear fan bar. **v13 is unchanged in `../v13/`.** The frame, all cut lengths, the Duender X and Y parts, belts, lead screws and stock toolhead are the same.

![v14 front](core-nep-0-v14-front.png)

| | |
|---|---|
| Print area | 320 x 320, stock bed |
| Z travel | 385 mm |
| X and Y travel | -6 to 326 and -12 to 330, stop to stop, as in v13 |
| Outside size | About 571 wide, 620 deep, 731 tall, plus the cable post and loop |

## Changes

| Change | Why |
|---|---|
| Bed guided by two MGN12H rails, 450 mm, on the inner faces of the Z uprights | Replaces the stock V-wheel brackets, which stuck out 22 mm past each side. The uprights stay 2040 x 495 |
| New printed Z carriage brackets | The v8 ones do not fit. The bed frame sits higher against its rail than in v8, so the new bracket is about 81 mm tall instead of 42 |
| Plain 3 mm panels on the left and right, 525 x 593, no slot | Stops the frame swaying front to back. Bolted to the legs, uprights, base and Y beams, 29 M5 bolts a side |
| 20 mm printed spacers behind the top edge of each panel | The Y beams sit 20 mm further in than the legs |
| X rail is MGN9H, 400 mm | About 136 g lighter on the moving gantry |
| Plate A has a 3 mm pad for the MGN9H carriage | MGN9H is 3 mm shorter in height than MGN12H. The pad keeps the nozzle and belts where they were |
| X stops moved in slightly | The MGN9H carriage is shorter. X travel is unchanged |
| Stock rear fan bar fixed to the rear top bar, with its slot at nozzle height | The nozzle stays at one height, so the bar always blows across the fresh layer |
| Fan bar plugged into FAN3 | The slicer can control it on its own with `M106 P2` |

## Rear fan bar

![Rear fan bar](fan-bar.png)

**Its size is a guess from a drawing.** Elegoo publishes no dimensions, so the 320 x 66 x 42 mm shape was scaled from the 60 mm fan in the parts drawing. The outline and slot are stand-ins. Measure the real one before printing the two brackets. A second scaling of the same drawing gave about 350 mm long with the outer screws 290 mm apart, against 260 mm in this model. There is room for a bar up to 370 mm long and for outer screws 260 to 310 mm apart, checked with the head at the back and the bed fully up. The brackets slide along the top bar, and their screw slots give 16 mm front to back. **Update, 29 December:** the front view in Elegoo's manual gives about 334 mm long, 78 mm from the top to the outlet edge, and 276 mm between the outer screws. The length and screws fit the room above. The extra 12 mm has not been checked in the model.

The bar uses two of its three stock M4 x 50 screws. In the model it clears the head by about 6 mm when the head is right at the back, and passes about 11 mm under the X beam.

## Fitting the Z rails

![Z carriage bracket](z-rail-bracket.png)

Bolt one rail down firmly and leave the other slightly loose. Join the bed frame to both carriages, run it slowly by hand from bottom to top a few times, then tighten the second rail. If the bed gets stiff at one end, the rails are not parallel. Do this before fitting the lead screws.

Put the rail tops level with the tops of the uprights. The carriages stop 4.6 mm short of the rail end at the top and 15 mm short at the bottom.

## Side panels

Aluminium composite sheet is the first choice. `side-panel-525x593.dxf` is the cutting file, and one drawing does both sides. **Dry-fit the frame and measure it before ordering the sheets.** Fit the panels last, with the frame square, because they lock its shape. They cover the sides, so reach the Z motors and rails from the front or back.

## Room for a Dragon Burner and MedusaHC later

Same as v13: the front stops can slide forward about 42 mm, and the head clears everything there in the model. Two docks still need to be drawn, along with a beam to hold them.

## Credits

The X and Y joints, motor mounts, belt tensioners and pulley spacers are from the [Duender](https://github.com/Irbis3D/Duender) by Irbis3D, GPL version 2, unchanged. You can print the original files from its `XY Axis MGN12H` folder instead. That is still the right folder, because the Y rails are MGN12H.

## What was checked

- All 212 M5 holes that meet an extrusion line up with a slot. So do the screws on all five rails.
- No clashes across 91 X and Y positions with the bed fully raised, through 36 bed heights, or with the head against each stop. This includes screws, panels and the fan bar.
- The X and Y stops touch the carriages before anything else hits.
- Belts keep the same length in every position tried, 2,205 mm each, and touch only their pulleys, bearings and clamp.
- Wires touch only what they connect to.
- Z carriage brackets: a steady 50 N push (about 5 kg) moves one less than 0.1 mm in any direction in a computer estimate.
- Every STL is a closed solid. They sit as assembled, so turn each one to suit your slicer.

**Not checked:** how stiff the real frame and panels are, airflow, heat, vibration, or fit on real parts. Print plate A and one Z carriage bracket first. Have someone qualified check the mains wiring.

## How to move the model

Select **PRINTER CONTROLS**, open Object Properties, then Custom Properties, and change X, Y or Z in mm. Press Space to play the demo. To move it by hand, delete the keyframes on PRINTER CONTROLS first. `viewer/` holds the browser version: it needs to be served, not opened as a file.

The toolhead mount, the way the legs and top join, and the fixes to v11 are described in `../v13/changes.md` and still apply.
