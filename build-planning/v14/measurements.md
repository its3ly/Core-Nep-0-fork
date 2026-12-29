# Neptune 4 Plus sizes used in v14

Collected online on 27 December 2026, with more added on 29 December 2026. Nothing here was measured on our own printers. "Agreed" means separate sources give the same size.

"Scaled" means read off a drawing, not a printed dimension. The front and side views in the user manual were checked against five sizes we already know (20 mm beam, 330 mm bed, 440 mm top beam, 360 mm gap between uprights, 60 mm head screws) and agree within about 1%.

**The v14 model has not been changed to match the new sizes.** Two matter before printing anything:

- **Nozzle height.** The nozzle probably sits 5 to 6 mm lower than v14 assumes. The head mount slots only allow 4 mm, so do not print the head mount until this is measured.
- **Rear fan bar.** It is probably 12 mm bigger from top to outlet than drawn. Do not print its brackets until it is measured.

| Part | Size | Where from | How sure |
|---|---|---|---|
| Bed plate | 330 x 330 x 3 mm, 1.33 kg, 24 V, 320 W | [Botland](https://botland.store/hot-beds/26905-heating-bed-for-elegoo-neptune-4-plus-3d-printers-6932704907085.html), [ElectronicsComp](https://www.electronicscomp.com/elegoo-neptune-4-plus-hot-bed-plate-assembly) | Agreed |
| Bed screws, outer six | 256 mm apart left to right, in rows 132.5 mm apart (265 front to back) | [OpenNept4une config](https://github.com/OpenNeptune3D/OpenNept4une/blob/main/printer-confs/n4plus/section_screw_tilt.cfg), [CerebroJD config](https://github.com/CerebroJD/n4plus_screws_tilt_adjust), [owner's measurements](https://github.com/OpenNeptune3D/OpenNept4une/issues/412) | Agreed within 3 mm |
| Bed screws, two centre | 118 mm apart, about 59 mm either side of the middle | Same three | Agreed |
| Probe | 24.25 mm left of the nozzle, 20.45 mm behind it | Stock config, in the CerebroJD repository | One source, from Elegoo's own file |
| Head mount, three posts | Two at the top 15 mm apart, one centred 26 mm lower, 7.5 mm tall | [CNC conversion](https://github.com/dalan-s/neptune4-cnc), [A4T adapter](https://github.com/Open-Elegoo-Community/Neptune4_Adapter_for_A4T), [CoPrint Neptune 4 Plus part](https://github.com/coprint/AssemblingParts), [Hephaestus](https://github.com/AL-ExtremeError/Hephaestus.github.io) | Four sources, within 1.5 mm |
| Head mount, two side screws | M3, 60 mm apart, 8.7 mm below the top pair | A4T adapter, CoPrint part | Agreed |
| Nozzle to the front of the stock carriage plate | 21.5 mm | Neptune 3 Pro factory CAD, in the [FilaNEPtrix](https://github.com/RoyalNautilus/FilaNEPtrix) repository. The probe sits at the same depth on both printers | Likely |
| Nozzle tip below the top pair | **About 75.5 mm, give or take 2.** The v14 model still uses 70 | Scaled from the side view in the [Neptune 4 Plus user manual V1.5](https://m.media-amazon.com/images/I/C1ET4wr73HL.pdf), cross-checked against a rear photo in the [Elegoo wiki](https://wiki.elegoo.com/en/machines/neptune/maintenance/neptune-4-plus-4-max/nozzle-assembly-replacement) (74.7 to 76.4) | Likely. **Measure it before printing the head mount** |
| Head outside size | About 71 to 74 wide, 76 deep, and 85 tall plus about 25 for the cable plug. The front is about 50 mm ahead of the nozzle. The v14 model uses 74 x 82 x 78 and 58 | Scaled from the [Neptune 4 Plus user manual V1.5](https://m.media-amazon.com/images/I/C1ET4wr73HL.pdf) | Likely |
| X motor | 42-40, 17.5 mm shaft | [Elegoo parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569), [3DJake](https://www.3djake.com/elegoo/stepper-motor-4) | Agreed |
| Y motor, our A and B | 42-48, 20 mm shaft | Elegoo parts drawings for the shaft, 3DJake agrees on 42-48 | Agreed on length |
| Power supply | Chengliang CL-P400W24V, 215 x 115 x 30 mm. Held by four M4 x 4 screws. Rows about 50 mm apart, and probably 150 mm the other way | Model from the [igor's LAB teardown](https://www.igorslab.de/en/elegoo-neptune-4-max-3d-printer-test-how-big-is-too-big/4/) of the Max, size from [Newegg](https://www.newegg.com/p/1HU-01K6-002F4) | Likely. The Plus and Max share the spare part. The 150 is the usual pattern for this case size, not confirmed |
| Main board | 140 x 90 mm, 4 mm holes set in 4 mm, four screws | [r6e.dev](https://r6e.dev/neptune_4/hardware.html), a plain Neptune 4. The [Elegoo wiki](https://wiki.elegoo.com/en/machines/neptune/maintenance/neptune-4-plus-4-max/motherboard-replacement) shows four screws on the Plus and Max | Likely the same on the Plus |
| Bed power board | ZNP-MOS25 V2.0, up to 25 A, about 50 x 54 mm | Exists in the teardown and the parts drawings. No published size found, so this is scaled from the drawing | Rough. Measure it |
| Rear fan bar | About 334 long, 78 from the top to the outlet edge, and 42 through. Three M4 x 50 screws about 138 mm apart, so 276 between the outer two. The outlet is a strip about 3 mm high. The v14 model uses 320 x 66 x 42 and 130 mm | Scaled from the front view in the [Neptune 4 Plus user manual V1.5](https://m.media-amazon.com/images/I/C1ET4wr73HL.pdf). The 42 comes from the screw length. The [Elegoo parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569), page 21, give 137 to 138 mm for the screws | Likely. **Measure it before printing its brackets** |
| Rear fans | Two 6025 blowers, 60 x 60 x 25 mm | [PartsBuilt](https://partsbuilt.com/6025-blower-fan-for-neptune-4-max-4-plus-elegoo/) | Agreed |
| Rear fan power | 24 V, 0.40 A each | A [compatible replacement fan](https://www.tesseract3d.com/product/tesseract-6025-brushless-dc-blower-fan-compatible-with-neptune-4-plus-and-neptune-4-max-24v-0-40a/) | Likely. Check the label |
| Fan header | FAN3 is pin PC9 | [OpenNept4une Plus config](https://github.com/OpenNeptune3D/OpenNept4une/blob/main/printer-confs/n4plus/section_fans.cfg), and a [Neptune 4 Max owner](https://github.com/adonm/neptune4max-opennept4une) who runs the bar from it | Agreed |
| MGN12H and MGN9H rails | Standard catalogue sizes: 13 mm and 10 mm tall, M3 holes 20 x 20 and 16 x 15 | Standard sizes, not looked up again for this design | Check yours when they arrive |
| X profile, bare | About 464 mm, give or take 6. v14 needs 455 | Scaled from [Elegoo parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569), page 21, using the 334 mm fan bar beside it as the ruler | Rough. Measure it before cutting |
| Main board fan | 6010, 60 x 60 x 10 mm, plugs into FAN6. It shares pin PC7 with the heat break fan | [Elegoo parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569), page 57, [Elegoo wiki](https://wiki.elegoo.com/en/machines/neptune/maintenance/neptune-4-plus-4-max/motherboard-replacement), OpenNept4une Plus config | Agreed. Not drawn in v14 |
| Bed springs and screws | 8 x 20 mm springs and M4 x 35 countersunk screws. The gap under the bed is about 15 mm when tightened | [Elegoo parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569), and the [Neptune 4 Plus user manual V1.5](https://m.media-amazon.com/images/I/C1ET4wr73HL.pdf) for the gap | Sizes are Elegoo's own. The gap is scaled |
| Runout sensor | About 42 wide and 38 tall | Scaled from the [Neptune 4 Plus user manual V1.5](https://m.media-amazon.com/images/I/C1ET4wr73HL.pdf) | Rough. Not drawn in v14 |
| Spool holder | Tube about 30.5 mm across with about 93 mm usable. Fixed by two M4 x 18 screws | [Neptune 4 Plus user manual V1.5](https://m.media-amazon.com/images/I/C1ET4wr73HL.pdf) and [Elegoo parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569) | Likely. Not drawn in v14 |
| Stock support struts | About 586 mm, eye to eye | Scaled from the [Neptune 4 Plus user manual V1.5](https://m.media-amazon.com/images/I/C1ET4wr73HL.pdf) | Likely. Too short for the 680 mm cross bracing |
| Toolhead cable | Both of our printers have the older ribbon version, length not published. The Type-C version is 0.8 m. **The route drawn in v14 needs about 1.9 m** | [Electus Distribution](https://www.electusdistribution.com.au/replacement-extruder-cable-type-c-nep-plus/p/002385/) for the 0.8 m. Elegoo sells the [ribbon version for the Plus](https://us.elegoo.com/products/extruder-cables-for-neptune-4-series) without giving a length. The 1.9 m is added up from the v14 model | The ribbon is probably close to 0.8 m too, as it does the same job. Measure it |

Hephaestus also publishes a power supply and board box, but its author warns that the holes do not line up, so v14 does not use it.

## Still needs a ruler or a look at the label

1. Nozzle tip up to the two upper mounting holes on the back of the head.
2. Rear fan bar: length, height, depth and screw spacing.
3. Bare X profile, which must be at least 455 mm, and the four Neptune Y profiles.
4. Bed power board: outside size and holes.
5. Power supply and main board: hole spacing.
6. Toolhead ribbon cable: its length from plug to plug, the number of wires, and the plug type at each end.
7. Hotend heater wattage. Sources give 50, 60 and 80 W. With the 320 W bed and about 19 W of fan bar, an 80 W heater would pass the supply's 400 W.
