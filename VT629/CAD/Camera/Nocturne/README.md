# VT629 · Nocturne USB camera

[VT629 in FreeCAD](../../VT629_AsBuilt.FCStd) · [Y beam print plate](VT629_Nocturne_Y_Beam.3mf) · [Y slot clip](Nocturne_Y_slot_clip.stl) · [R1 templates](Nocturne_install.pdf) · [Compare nine XOL positions](Nocturne.html)

The [as-built assembly](../../VT629_AsBuilt.FCStd) opens with the cable in the top slot of the fixed left Y extrusion. It follows the beam for 192 mm, rises over the rear motor and drops behind it into the rear-left post. This leaves the upper extrusions free for case lights. Select **Frame → Nocturne Camera → Cable Controls** and change **Data → Cable → Routing** to switch the lead and its hardware together.

The front-left mount puts the lens **110 mm above the nozzle**, looking 51° right of straight back and 37° down. Watch the lines as the XOL moves away. With the head centered, the simulation shows about 72% of the sheet and the fan hides the nozzle tip. Moving the head 82 mm right and back reveals about 93% of the sheet.

![Nocturne installed above the front-left idler on the R1](Installed.jpg)

*Mount shown before securing the cable. See the [camera tie placement](Camera_tie.jpg) for the final bend.*

## Check these two things first

1. **Board fit.** Print page 1 of the [US Letter guide](Nocturne_install.pdf) at **Actual size**. Measure the 50 mm bar. With USB down, check the four holes against the 33.50 mm square pattern. Check the lens barrel, the lights, the underside components and the plug against the loose parts before tightening anything.
2. **Cable access.** Check the rear-left deck opening and measure the jacket. The CAD uses a round 3.8 mm lead. With the drive plates fitted, the [camera end can pass through the post groove with the plug housing removed](#replace-the-lead-with-the-drive-installed) if the protected end fits. **Crossbar guide** keeps the factory plug intact on an assembled drive. **Upper rail and rear post** occupies the space used by VT629’s case lights.

## Print and assemble

The OrcaSlicer projects use the VT629 0.4 mm profile and one ASA filament. Keep the supplied orientations for the clips, screw recesses and horizontal holes. The test slices use 0.20 mm layers, four walls, four top and bottom layers, 40% triangles, no supports and no brim.

| Route | Print once | OrcaSlicer estimate |
|---|---|---|
| [Monolith Y beam · saved route](VT629_Nocturne_Y_Beam.3mf) | Mount, cover and two identical push-in clips | 1 h 33 min · 28.0 g |
| [Monolith crossbar or R1](VT629_R1_Nocturne.3mf) | Mount, cover and rear cable guide | 1 h 35 min · 29.5 g |
| [Monolith upper rail](VT629_Monolith_Nocturne.3mf) | Mount, cover and two identical screw-on keepers | 1 h 39 min · 30.7 g |

If the [mount](Nocturne_mount.stl) and [cover](Nocturne_cover.stl) are already printed, the saved route only needs **two [Y slot clips](Nocturne_Y_slot_clip.stl)**. Print on the flat end as supplied, with the spring fingers lying in the plane of each layer. Test the first clip on a spare length of the same extrusion. The [clip STEP](Nocturne_Y_slot_clip.step) uses the same orientation. The clips require no screws.

| Quantity | Hardware | Use |
| ---: | --- | --- |
| 2 each | M5 × 10 button heads and M5 drop-in nuts for 2020 | Camera mount on the front-left post |
| Only for the alternative routes | M5 × 10 button heads and M5 drop-in nuts for 2020 | One set for the [crossbar guide](Nocturne_guide.stl) or two sets for the [upper rail keepers](Nocturne_rail_keeper.stl) |
| 4 | M2 × 16 socket heads | Through the cover and board into the four printed pads |
| 1 at the camera and 1 at the rear for the Y beam or crossbar route | 2.5 mm cable ties | Front strain relief and the upper post anchor or crossbar guide. Allow additional ties for the run to the deck. |
| 1 reused on the Y beam route | Voron twist-in cable anchor | Transfer the unused clip from the top of the right Y extrusion to the rear-left upright above the motor. |

[See the exploded assembly](Assembly.jpg). Start the M2 threads gently in the 1.70 mm pilots with the board removed. Each screw engages about 4.8 mm. The M2 × 20 screws for Luke’s case would bottom out in these blind holes.

Park the XOL near the center, power down and route the cable as shown below. Thread the loose tie through the mount before installing both M5 screws in the rear-facing slot on the front-left post. Their centers sit **13.0 and 79.4 mm below the underside of the top left rail**, leaving 4.9 mm above the bracket. Use the paper strip to set the height. Connect the lead, seat the board USB edge down and fit the cover with its notch down. Tighten the four M2 screws lightly in a cross pattern. Stop if the board starts to bow.

## Route the 2 m lead

### Monolith CNC 2WD with the Y beam and rear post

![Camera at the left, cable running along the Y extrusion and up over the rear motor at the right. The upper rail is clear.](YBeamRoute.png)

The front tie points the cable toward the upward-facing slot of the fixed left Y beam. At the back, use the slot on the **right face of the rear-left upright when facing the printer**. This groove opens toward the chamber. The front groove contains the M5 head securing the Y beam. The aluminium side panel uses the outside slot.

![Plan sections through the Y beam bolt and the CNC plate. The red outline collides with the bolt. The teal cable fits the adjacent slot.](RearPost.png)

1. With the printer off, lift the rear-left wire cover and pass the small four-pin plug up through the deck. Leave the USB-A end below. Follow the rear post anchors and leave slack to reach the camera.
2. During the build, lay the jacket into the chamber-facing groove before installing the drive. Center it through the full height of both plates and the motor. The plug stays above the drive. Check that the jacket sits below the face of the extrusion and that the plates seat flat without pinching it. For an assembled printer, follow the [replacement procedure](#replace-the-lead-with-the-drive-installed).
3. Fit the [anchor above the motor](#anchor-above-the-left-rear-motor). Bring the cable forward over the motor and down ahead of the CNC plate. The straight section sits in the **top slot of the fixed Y extrusion**. It begins 90 mm behind the front-left post and ends 88 mm before the rear-left post. The linear rail and its moving carriage stay on the chamber side of that extrusion.
4. Place the clip centers **110 mm and 260 mm back from the rear face of the front-left post**. Press the jacket to the bottom of the groove. Center the two fingers around it and push straight down until the shoulders sit on the extrusion. Check that both catches engage and the jacket can still slide. Stop if the fingers pinch the cable or the clip needs excessive force.
5. At the front, curve the lead up over the idler to the [camera tie](#camera-strain-relief). Secure the lower run to the rear post anchors and refit the deck cover. Move the carriage past both clips and check the rear bend against the lights, motor and motor leads before powering up.

![Y slot clip, section through the 6 mm slot and the rear motor bend](YBeamDetails.png)

The modeled jacket clears the clip fingers by 0.32 mm and the rear drive plates by 1.1 mm. The clip bodies clear the moving Y carriage by at least 5.7 mm. The rear bend has a minimum centerline radius of about 19 mm. Its highest point sits **26 mm below the underside of the upper frame**. That space must accommodate the actual lights, brackets and wiring, which are omitted from the model.

The run from the camera plug to the deck exit uses about **0.97 m**, leaving roughly **1.03 m** to reach the front-left Pi below the deck. The clips have been test-sliced. Physical fit, retention and cable stiffness still need checking.

#### Anchor above the left rear motor

![The reused anchor in orange and the black tie guiding the teal camera lead into the rear-left upright](AboveMotor.png)

Move the unused Voron anchor from the right Y extrusion into the **chamber-facing slot of the rear-left upright**, above the motor. Measure **33 mm down from the underside of the top frame** to the center of the anchor. The other nine frame anchors stay in place. Fit the anchor with the cable out of the way, then thread a 2.5 mm tie through its curved window.

Guide the jacket through the loop and into the groove just below the anchor. Keep the lock toward the front where you can reach it. Leave the jacket free to slide slightly. Tightening the tie against the lower edge would pull the bend toward the motor. The stock clip’s locking tabs have the same small interference fit in CAD as on the right rail. Check the twist fit by hand.

#### Replace the lead with the drive installed

![Section through the rear-left upright showing a 5 mm pull path between the anchor and motor and behind both plates](CableService.png)

The model clears a **5 mm diameter** path through the groove with the anchor installed and the tie removed. This leaves 0.5 mm per side at the plates. Check the wrapped contacts, the heat-shrink at the end of the jacket and the actual motor wiring before pulling. The test represents a flexible bundle. The assembled plug and ferrite are larger.

1. Power down and unplug both ends. Release the ties and clips. Remove the old camera plug housing, or cut it off if discarding the lead. Attach a thin pull cord to the old jacket at the camera end. Draw the lead down toward the deck, leaving the cord in the groove with both ends accessible.
2. Leave the replacement’s USB-A plug and ferrite below the deck. Photograph the keyed camera plug on both sides and record continuity from each contact to USB-A. The photo of [Luke’s 2 m cable](https://www.lukeslabonline.com/products/usb-camera-cable-2m) shows four crimp contacts. The listing does not identify the terminal series. Confirm how the actual contacts lock before releasing them individually. Keep the factory crimps if undamaged.
3. Stagger and protect the contacts in a smooth, narrow wrap. Attach the cord to the jacket so it carries the load. Feed upward while drawing gently. Bring the end out **between the motor and the anchor**. Stop if it catches. The crossbar guide is an alternative if the end is too bulky.
4. Restore each contact to its recorded cavity. If the new lead had to be cut, use fresh terminals matched to the housing and wire gauge. Keep the data pair twisted up to the short breakout. Check each latch, verify the original continuity map and test for shorts with both ends disconnected. Refit the ties and check the bend before reconnecting.

### Monolith CNC 2WD with the upper rail and rear post

![Alternative cable route along the underside of the top extrusion](UpperRailRoute.png)

Use this option only with the upper extrusion clear. Remove the anchor above the motor so the jacket can continue straight up the post. Follow the first two [Y beam installation steps](#monolith-cnc-2wd-with-the-y-beam-and-rear-post), then turn forward into the **underside slot of the top left 2020**. The model uses a centerline bend radius of about 21 mm here.

Fit two [upper rail keepers](Nocturne_rail_keeper.step) at **105 mm and 270 mm** from the rear face of the front-left post. At each mark put a drop-in nut in the chamber-facing slot of the top rail. Put the keeper's screw hole over the nut with the other leg under the cable. Use one M5 × 10 per keeper. The raised rib faces the jacket. Check that the cable is free to slide. Turn down alongside the camera and loop under the mount to the front tie.

![Left to right, underside keeper, rear motor in place and exposed cable in the rear post with the gantry hidden](UpperRailDetails.png)

The modeled lead uses **about 0.98 m** from the camera plug to the deck exit. That leaves about **1.02 m** for the front-left Pi and slack below the deck. The final run to the Pi is outside the model. The CAD leaves 1.1 mm from the jacket to the drive plates, 0.6 mm at the keeper ribs and 0.85 mm at the deck cover. The tightest bend is about 18 mm at the camera. Check the real jacket, bend limits, slot hardware and motor wiring before assembly. The keepers have been test-sliced. Physical fit still needs a check.

### Monolith CNC 2WD with the crossbar guide

This option uses the same prints as R1 and keeps the drive assembled. **Use the 35 mm guide position below for Monolith.** The 22 mm gauge on page 2 of the original PDF is for R1.

![Teal USB lead in front of the left rear motor and close-up of the guide with the belts hidden](MonolithRoute.png)

*The right-hand view hides the belts to show the tie. Both 9 mm belts pass in front of the crossbar.*

1. Facing the printer, locate the center of the guide screw **35 mm right of the inner edge of the left rear CNC plate**. This is 53.5 mm left of the center of the printer. Use the front slot of the rear crossbar with the tie on the left.
2. Feed the small four-pin plug up from below through the rear-left deck opening. Follow the rear post and bring the jacket into the guide from below.
3. Run the cable above the drive plate and **in front of the motor**. Keep it behind the moving toolboard. Turn down into the top slot of the left Y extrusion and follow it forward to the tie at the camera.
4. Check the gap between the guide tie and the moving belt. The model has 1.85 mm at the closest point. The lead clears the rear motor by 7 mm. This route uses the guide in place of the upper post anchor.

The 3.8 mm lead uses about **0.97 m** from plug to deck, leaving roughly 1.03 m to reach the front-left Pi with slack. All three routes require moving the camera for AWD.

### Original R1 gantry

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
| Mount and printed cover | Hide **Panels → Side Panels and Lid** and zoom to the front-left corner. With the clear enclosure selected, also hide the door leaf. |
| Board and connector | Select **Cover**. Under **Data → Inspection**, set **Cover Slide** to 40 mm. The cover and four screws move together. Return it to 0 mm for the assembled position. |
| Strain relief | Expand **USB Cable and Strain Relief** to inspect the plug, conductors, jacket and front tie. |
| Y beam and rear post | Choose **Y beam and rear post**. Expand **USB Cable and Strain Relief** for the two slot clips and the **Above motor** anchor and tie. Hide **Gantry** to see the path behind the motor. |
| Alternative upper rail keepers | Choose **Upper rail and rear post**. Expand **Upper Rail Keepers** for the parts and hardware. |
| Rear guide | Choose **Crossbar guide** in **Cable Controls**. Select **Rear Cable Guide** and zoom to the rear crossbar. Under the selected **Gantry → Monolith CNC · 9 mm** build, hide **Belts · 9 mm** to expose the tie. |
| View from the lens | Open the [offline comparison](Nocturne.html) and choose one of the nine XOL positions. The printer file uses a fixed pose. |

The [R1 STEP](VT629_R1_Nocturne.step) contains the mount, cover and crossbar guide in their R1 positions. The guide moves on Monolith 2WD. The [Y slot clip](Nocturne_Y_slot_clip.step) and [upper rail keeper](Nocturne_rail_keeper.step) are separate. Run the [FreeCAD macro](VT629_R1_Nocturne.FCMacro) to rebuild the three original parts in a new document. Adjust `PITCH`, `PILOT_DIAMETER` or `LENS_HEIGHT` if measurements require it. Recheck the fit and print orientation after changes.

## What the model verifies

The R1 clearance study used a centered [246 × 256 mm travel envelope](../../../klipper_config/printer.cfg). In that study the rigid camera assembly cleared the XOL by at least 16.6 mm and the left XY joint by at least 14.7 mm. The cable bend at the camera cleared the XOL by at least 12.5 mm. Allow for movement near the left joint, where the modeled clearance was about 5.4 mm.

In Monolith 2WD No Protrusion, the following clearances use a 3.8 mm jacket, the [modeled travel window](../../README.md#design-references) and the maximum LDO motor case. The beam, joint and XOL figures use conservative swept bounding boxes. All three routes clear the cover through its 40 mm slide.

| USB jacket clearance | Y beam and post | Crossbar guide | Upper rail and post |
|---|---:|---:|---:|
| Moving beam and XY joints | ≥ 6.2 mm | ≥ 6.2 mm | ≥ 6.8 mm |
| XOL | ≥ 11.2 mm | ≥ 11.2 mm | ≥ 11.0 mm |
| Rear motor envelope | 2.39 mm | 6.95 mm | 2.45 mm |

The view simulator predates the gantry swap and uses a 0.20 mm first layer. The FreeCAD printer keeps the nozzle 7.43 mm above the sheet.

The [Luke’s Lab housing](https://www.printables.com/model/305428-usb-camera-housing) STEP files have 2.8 mm clearance holes on 34 mm centers. The printed pilots here follow the [Hampo 003-0353 board drawing](https://www.hampotech.com/uploads/0353-07_2.jpg) instead. It shows a 38 × 38 × 1.2 mm PCB with 2.1 mm holes on 33.5 mm centers and a 17 mm barrel projecting 21.94 mm from the PCB. The new cover has a 20.3 mm lens hole, two 7.08 mm light slots and a 13.4 mm open USB notch. The supplied camera may differ.

[Luke’s Lab](https://www.lukeslabonline.com/products/usb-camera-1080p) lists a custom 96° lens and a 70 °C upper limit. Check local temperature during a hot print. The [preview](Nocturne.html) lets you treat 96° as diagonal or horizontal. The figures above use the diagonal setting. Check focus on lines about 23 cm away at bed center. The [saved Crowsnest configuration](../../../klipper_config/crowsnest.conf) uses 640 × 480 at 15 fps. Try a supported 16:9 mode when comparing the live image with the preview.

The [Voron VTr1 assembly](https://github.com/VoronDesign/Voron-Trident/tree/86eae85057df4e3d1a07fe7eae44d6126724fe00) supplies the R1 geometry. The [VT629 CAD notes](../../README.md) list the Monolith, XOL, WristWatch BMG and Beacon sources. See the [Voron](../../upstream/LICENSE), [XOL](../../upstream/LICENSE-XOL.txt) and [Beacon](../../upstream/LICENSE-Beacon.txt) source terms.
