# Neptune 4 Plus sizes used in v14

Collected online on 27 December 2026. Nothing here was measured on our own printers. "Agreed" means separate sources give the same size.

| Part | Size | Where from | How sure |
|---|---|---|---|
| Bed plate | 330 x 330 x 3 mm, 1.33 kg, 24 V, 320 W | [Botland](https://botland.store/hot-beds/26905-heating-bed-for-elegoo-neptune-4-plus-3d-printers-6932704907085.html), [ElectronicsComp](https://www.electronicscomp.com/elegoo-neptune-4-plus-hot-bed-plate-assembly) | Agreed |
| Bed screws, outer six | 256 mm apart left to right, in rows 132.5 mm apart (265 front to back) | [OpenNept4une config](https://github.com/OpenNeptune3D/OpenNept4une/blob/main/printer-confs/n4plus/section_screw_tilt.cfg), [CerebroJD config](https://github.com/CerebroJD/n4plus_screws_tilt_adjust), [owner's measurements](https://github.com/OpenNeptune3D/OpenNept4une/issues/412) | Agreed within 3 mm |
| Bed screws, two centre | 118 mm apart, about 59 mm either side of the middle | Same three | Agreed |
| Probe | 24.25 mm left of the nozzle, 20.45 mm behind it | Stock config, in the CerebroJD repository | One source, from Elegoo's own file |
| Head mount, three posts | Two at the top 15 mm apart, one centred 26 mm lower, 7.5 mm tall | [CNC conversion](https://github.com/dalan-s/neptune4-cnc), [A4T adapter](https://github.com/Open-Elegoo-Community/Neptune4_Adapter_for_A4T), [CoPrint Neptune 4 Plus part](https://github.com/coprint/AssemblingParts), [Hephaestus](https://github.com/AL-ExtremeError/Hephaestus.github.io) | Four sources, within 1.5 mm |
| Head mount, two side screws | M3, 60 mm apart, 8.7 mm below the top pair | A4T adapter, CoPrint part | Agreed |
| Nozzle to the front of the stock carriage plate | 21.5 mm | Neptune 3 Pro factory CAD, in the [FilaNEPtrix](https://github.com/RoyalNautilus/FilaNEPtrix) repository. The probe sits at the same depth on both printers | Likely |
| Nozzle tip below the top pair | 70 mm, give or take 4 | 65 mm in the Neptune 3 Pro CAD, plus the longer Neptune 4 nozzle and heater block | Worked out. Measure it |
| Head outside size | 74 wide, 82 deep, 78 tall. The front is 58 mm ahead of the nozzle | Neptune 3 Pro factory CAD | Likely |
| X motor | 42-40, 17.5 mm shaft | [Elegoo parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569), [3DJake](https://www.3djake.com/elegoo/stepper-motor-4) | Agreed |
| Y motor, our A and B | 42-48, 20 mm shaft | Elegoo parts drawings for the shaft, 3DJake agrees on 42-48 | Agreed on length |
| Power supply | Chengliang CL-P400W24V, 215 x 115 x 30 mm | Model from the [igor's LAB teardown](https://www.igorslab.de/en/elegoo-neptune-4-max-3d-printer-test-how-big-is-too-big/4/) of the Max, size from [Newegg](https://www.newegg.com/p/1HU-01K6-002F4) | Likely. The Plus and Max share the spare part |
| Main board | 140 x 90 mm, 4 mm holes set in 4 mm | [r6e.dev](https://r6e.dev/neptune_4/hardware.html), a plain Neptune 4 | Likely the same on the Plus |
| Bed power board | ZNP-MOS25, about 50 x 54 mm | Exists in the teardown and the parts drawings. Size scaled from the drawing | Rough |
| Rear fan bar | About 320 long, 66 deep, 42 tall, with three M4 x 50 screws about 130 mm apart. A second scaling of the same drawing gave about 350 long and 145 mm apart | Scaled from the [Neptune 4 Plus parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569), page 23, using the 60 mm fan as the ruler | Rough. **Measure it before printing its brackets** |
| Rear fans | Two 6025 blowers, 60 x 60 x 25 mm | [PartsBuilt](https://partsbuilt.com/6025-blower-fan-for-neptune-4-max-4-plus-elegoo/) | Agreed |
| Rear fan power | 24 V, 0.40 A each | A [compatible replacement fan](https://www.tesseract3d.com/product/tesseract-6025-brushless-dc-blower-fan-compatible-with-neptune-4-plus-and-neptune-4-max-24v-0-40a/) | Likely. Check the label |
| Fan header | FAN3 is pin PC9 | [OpenNept4une Plus config](https://github.com/OpenNeptune3D/OpenNept4une/blob/main/printer-confs/n4plus/section_fans.cfg), and a [Neptune 4 Max owner](https://github.com/adonm/neptune4max-opennept4une) who runs the bar from it | Agreed |
| MGN12H and MGN9H rails | Standard catalogue sizes: 13 mm and 10 mm tall, M3 holes 20 x 20 and 16 x 15 | Standard sizes, not looked up again for this design | Check yours when they arrive |

Hephaestus also publishes a power supply and board box, but its author warns that the holes do not line up, so v14 does not use it.
