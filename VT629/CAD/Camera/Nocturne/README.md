# VT629 · Nocturne USB on the Trident R1

[VT629 in FreeCAD](../../VT629_AsBuilt.FCStd) · [OrcaSlicer project](VT629_R1_Nocturne.3mf) · [Full-size templates and installation guide](Nocturne_install.pdf) · [Compare nine XOL positions](Nocturne.html)

Open **Frame → Nocturne Camera** in the [as-built assembly](../../VT629_AsBuilt.FCStd) to inspect the installed parts and follow the cable to the rear deck.

The front-left mount puts the lens **110 mm above the nozzle**, looking 51° right of straight back and 37° down. Watch the lines as the XOL moves away. With the head centered, the simulation shows about 72% of the sheet and the fan hides the nozzle tip. Moving the head 82 mm right and back reveals about 93% of the sheet.

![Nocturne installed above the front-left idler on the R1](Installed.jpg)

*Mount shown before securing the cable. See the [camera tie placement](Camera_tie.jpg) for the final bend.*

## Check these two things first

1. **Board fit.** Print page 1 of the [US Letter guide](Nocturne_install.pdf) at **Actual size**. Measure the 50 mm bar. With USB down, check the four holes against the 33.50 mm square pattern. Check the lens barrel, the lights, the underside components and the plug against the loose parts before tightening anything.
2. **Cable access.** Check the rear-left deck opening and the front slot of the fixed rear crossbar. The guide bolts just to the right of the B drive. The small camera plug comes up from below the deck. You can leave the B drive and belts in place.

## Print and assemble

The [3MF](VT629_R1_Nocturne.3mf) has three parts on one plate with the VT629 0.4 mm profile and one ASA filament. OrcaSlicer estimated **1 h 35 min and 29.5 g**. Use 0.20 mm layers, four walls, four top and bottom layers and 40% triangles. The test slice used no supports or brim. Keep the supplied orientations so the short bridges in the screw recesses print correctly.

For separate colors, print the [mount](Nocturne_mount.stl) and [cable guide](Nocturne_guide.stl) on their flat backs in one run and the [cover](Nocturne_cover.stl) face down in another.

| Quantity | Hardware | Use |
| ---: | --- | --- |
| 3 each | M5 × 10 button heads and M5 drop-in nuts for 2020 | Two on the front-left post and one on the rear crossbar |
| 4 | M2 × 16 socket heads | Through the cover and board into the four printed pads |
| 2 | 2.5 mm cable ties | One at the lower end of the mount and one through the guide |

[See the exploded assembly](Assembly.jpg). Start the M2 threads gently in the 1.70 mm pilots with the board removed. Each screw engages about 4.8 mm. The M2 × 20 screws for Luke’s case would bottom out in these blind holes.

Park the XOL near the center, power down and route the cable as shown below. Thread the loose tie through the mount before installing both M5 screws in the rear-facing slot on the front-left post. Their centers sit **13.0 and 79.4 mm below the underside of the top left rail**, leaving 4.9 mm above the bracket. Use the paper strip to set the height. Connect the lead, seat the board USB edge down and fit the cover with its notch down. Tighten the four M2 screws lightly in a cross pattern. Stop if the board starts to bow.

## Route the 2 m lead

![Teal USB lead around the B drive and a close-up of the tie on the front of the rear crossbar](Routing.jpg)

The modeled 3.8 mm lead uses **about 0.96 m to the deck exit**, leaving **about 1.04 m** for the under-deck run to the front-left Pi and slack. That last run is outside the model.

1. Thread a loose tie through the guide. Use the **front slot** of the fixed rear crossbar. Looking from the front, put the bolt center **22 mm to the right of the B drive’s inner edge** with the tie on the left. Page 2 of the [guide](Nocturne_install.pdf) has a full-size gauge.
2. Lift the rear-left wire cover and feed the **small four-pin plug up from below** through the 14 × 12 mm deck cutout. Check the existing harness before refitting the cover. The modeled jacket alone leaves about 0.85 mm at the tightest point.
3. Follow the lower rear post anchors. Go below the motor and up its inboard side. Lay the jacket in the guide, tie it lightly and curve the lead over the drive. Keep it clear of the motor, pulleys and belts. The rear belt spans run behind the crossbar.
4. Secure the lead in the top slot of the fixed left Y extrusion between the front and rear fasteners. Pass above the front idler, keeping the bend clear of the moving left joint.

### Camera strain relief

![The tie grips the jacket beside the lower M5. The side view shows its head tucked next to the front post.](Camera_tie.jpg)

Feed a **2.5 mm tie** through the 3.8 × 2.0 mm slot next to the lower M5. Loop it under the mounting foot with the locking head toward the door. Snug it around the **outer jacket** shown in teal. Leave the four individual wires slack. The model puts the tie about 5 mm back from the end of the jacket. Adjust for the actual lead.

With the printer still off, give the jacket a light tug. The plug should stay still and the tie should leave no dent. Check full XY and bed travel, the umbilical and door closure before homing.

## Inspect or change the model

In [VT629_AsBuilt.FCStd](../../VT629_AsBuilt.FCStd), expand **Frame → Nocturne Camera**. Select a group in the tree and press **Space** to toggle its visibility.

| To inspect | Action |
| --- | --- |
| Mount and printed cover | Hide **Panels → Transparent Panels** and zoom to the upper front-left corner. |
| Board and connector | Select **Cover**. Under **Data → Inspection**, set **Cover Slide** to 40 mm. The cover and four screws move together. Return it to 0 mm for the assembled position. |
| Strain relief | Expand **USB Cable and Strain Relief** to inspect the plug, conductors, jacket and front tie. |
| Rear guide | Select **Rear Cable Guide** and zoom to the crossbar. Hide **Gantry → A/B Drives · R1 → B Drive** to expose the bend. |
| View from the lens | Open the [offline comparison](Nocturne.html) and choose one of the nine XOL positions. The printer file uses a fixed pose. |

The [STEP](VT629_R1_Nocturne.step) contains all three printable solids in their installed positions. Run the [FreeCAD macro](VT629_R1_Nocturne.FCMacro) to rebuild them in a new document. Adjust `PITCH`, `PILOT_DIAMETER` or `LENS_HEIGHT` if measurements require it. Recheck the fit and print orientation after changes.

## What the model verifies

The earlier clearance study used a centered [246 × 256 mm travel envelope](../../../klipper_config/printer.cfg). In that study the rigid camera assembly cleared the XOL by at least 16.6 mm and the left XY joint by at least 14.7 mm. The cable bend at the camera cleared the XOL by at least 12.5 mm. Allow for movement near the left joint, where the modeled clearance was about 5.4 mm.

The full printer includes both R1 belt paths, the enclosure, the Z chain, both cable ties and the guide. In the saved pose the installed camera and cable have no modeled solid overlap with the printer. The view simulator uses a 0.20 mm first layer. The FreeCAD file keeps the working pose with the nozzle 7.43 mm above the sheet.

The [Luke’s Lab housing](https://www.printables.com/model/305428-usb-camera-housing) STEP files have 2.8 mm clearance holes on 34 mm centers. The printed pilots here follow the [Hampo 003-0353 board drawing](https://www.hampotech.com/uploads/0353-07_2.jpg) instead. It shows a 38 × 38 × 1.2 mm PCB with 2.1 mm holes on 33.5 mm centers and a 17 mm barrel projecting 21.94 mm from the PCB. The new cover has a 20.3 mm lens hole, two 7.08 mm light slots and a 13.4 mm open USB notch. The supplied camera may differ.

[Luke’s Lab](https://www.lukeslabonline.com/products/usb-camera-1080p) lists a custom 96° lens and a 70 °C upper limit. Check local temperature during a hot print. The [preview](Nocturne.html) lets you treat 96° as diagonal or horizontal. The figures above use the diagonal setting. Check focus on lines about 23 cm away at bed center. The [saved Crowsnest configuration](../../../klipper_config/crowsnest.conf) uses 640 × 480 at 15 fps. Try a supported 16:9 mode when comparing the live image with the preview.

The [Voron VTr1 assembly](https://github.com/VoronDesign/Voron-Trident/tree/86eae85057df4e3d1a07fe7eae44d6126724fe00) supplies the R1 geometry. The [VT629 CAD notes](../../README.md) list the XOL, WristWatch BMG and Beacon sources. See the [Voron](../../upstream/LICENSE), [XOL](../../upstream/LICENSE-XOL.txt) and [Beacon](../../upstream/LICENSE-Beacon.txt) source terms.
