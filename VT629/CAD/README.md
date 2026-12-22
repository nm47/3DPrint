# VT629 · Voron Trident 250

Open [VT629_AsBuilt.FCStd](VT629_AsBuilt.FCStd) in FreeCAD. The saved configuration has **natural aluminium structural sides**, LDO Monolith CNC 2WD, 9 mm belts, No Protrusion, the XOL and a front-left Nocturne. The USB lead follows the fixed left Y extrusion and rises over the rear motor, leaving the upper rails free for case lights. The front stays open to clear the full-size plates.

| Saved configuration | Original clear sides and Clicky-Clack | Front-left camera and Y beam |
|:---:|:---:|:---:|
| ![Trident 250 with natural aluminium side plates and an open front](Camera/Nocturne/VT629.png) | ![Single acrylic door swung out on the right](Clicky-Clack.png) | ![Nocturne and teal USB lead entering the slot above the left Y rail](Camera/Nocturne/Corner.png) |

[Camera installation](Camera/Nocturne/README.md) · [Monolith print plate](Camera/Nocturne/VT629_Nocturne_Y_Beam.3mf) · [Y slot clip](Camera/Nocturne/Nocturne_Y_slot_clip.stl) · [Offline view comparison](Camera/Nocturne/Nocturne.html)

## Structural sides

Select **Panels → Side Panel Controls**. Under **Data → Panels**, choose **Sides** to switch between natural aluminium, graphite aluminium and the original clear sides. Each metal side uses one Monolith VT_250 plate (410 × 500 × 3 mm), a continuous 2 mm gasket, 19 M5 × 10 button heads and 19 slot nuts. Both finishes use the same geometry. The lid stays on in all three views.

The left plate overlaps the Clicky-Clack latch and center fastener. The right plate overlaps the hinges, top spool holder and PTFE guide. **Overlay** shows these clashes on the metal sides for inspection. Leave it at **None** for the saved setup. **Original clear sides** restores the door, clear panels, clips, seals, filament mounts and tube. The rear inlet plate stays in place throughout.

The metal configuration models the stock Monolith plate pattern. A replacement door, heater and new spool mounts remain outside this assembly.

## Nocturne USB route

Select **Frame → Nocturne Camera → Cable Controls → Data → Cable → Routing**. The saved **Y beam and rear post** path uses two push-in clips in the upward-facing slot of the fixed left Y extrusion. The lead rises just before the drive and passes over the motor. The [reused Voron anchor](Camera/Nocturne/README.md#anchor-above-the-left-rear-motor) guides the bend into the **chamber-facing groove** of the rear-left post. The Y beam bolt blocks the [front-facing groove](Camera/Nocturne/RearPost.png).

![Teal Nocturne cable along the Y beam and over the left rear motor, viewed through the lid](Camera/Nocturne/YBeamInstalled.png)

Move the spare anchor from the right Y extrusion to the rear-left post **above the motor**, centered **33 mm below the underside of the top frame**. Use a loose 2.5 mm tie. The highest part of the bend leaves 26 mm below the frame. Check the actual lights, brackets and wiring against this space. The lamps are omitted from the model.

Lay the jacket in the slot before fitting the drive plates. For [replacement with the drive installed](Camera/Nocturne/README.md#replace-the-lead-with-the-drive-installed), the CAD clears a 5 mm pull path with the tie removed. Check the actual camera end with its plug housing removed. **Crossbar guide** takes an intact plug on an assembled printer. **Upper rail and rear post** needs the post groove and the case-light mounting area clear. The selector exchanges the cable and its retainers together.

## Monolith gantry

Select **Gantry → Gantry Controls**. In **Data → Gantry → Configuration**, choose a configuration from the table. The matching assembly appears under **Monolith CNC · 9 mm**. Use **Space** on individual parts for inspection.

| 2WD · No Protrusion | AWD · No Protrusion |
|:---:|:---:|
| ![LDO 2WD with two rear motors and front idlers](Monolith-2WD.png) | ![LDO AWD with four motors](Monolith-AWD.png) |

| Configuration | Front | Rear | Fit on VT629 |
|---|---|---|---|
| **2WD · No Protrusion** | Idlers | NP | Saved setup. Clears the camera and rear panel. |
| 2WD · Full Travel | Idlers | FT | Space the rear panel out. |
| AWD · No Protrusion | NP | NP | Relocate the camera. |
| AWD · Full Travel front only | FT | NP | Relocate the camera. |
| AWD · Full Travel rear only | NP | FT | Relocate the camera and space the rear panel out. |
| AWD · Full Travel front and rear | FT | FT | Relocate the camera and space the rear panel out. |

**NP** means No Protrusion. **FT** means Full Travel and moves that pair of motor mounts 4 mm outward. The front idlers have a single position. The 2WD Builder code includes `FT` in the front field even with Protrusion set to None.

The selector changes the drives, idlers, XY joints, belt paths, rear support and Y switch together. Both rear-post routes stay fixed. The optional rear guide and its lead follow the crossbar. Shared hardware uses internal FreeCAD links. The X beam, XOL and Y rails stay in place. Each NP motor mount includes the kit spacers.

**XY motors** are LDO-42STH48-2504AH(S45R) Speedy Power HT in all six configurations. Select **Gantry Controls → Data → Gantry → Motor Model** to see the part number. The [LDO drawing](https://cdn.shopify.com/s/files/1/0541/6638/8905/files/HT_LDO-42STH48-2504AH_S45R_RevA_1.pdf?v=1797401710) specifies a round Ø5 × 45 mm shaft, a 31 mm square M3 pattern and a maximum case size of 42.3 × 42.3 × 48 mm. The [Monolith kit guide](https://github.com/Monolith3D/LDO_Monolith_Gantry_Kits/blob/main/Gantry_Kits.md#steppers) lists this motor for the supported shaft arrangement.

The camera and panels stay visible for fit checks. In 2WD NP, the front idler clears the camera tie by 11.52 mm and the closed door seal by 5.40 mm. The rear motors clear the panel by 2.90 mm. With rear FT they extend about 1.1 mm into the panel. Both AWD front positions overlap the camera mount and board. Hide **Frame → Nocturne Camera** to inspect AWD on its own.

The kit STEP models a 42.2 × 42.2 × 47 mm motor case. At LDO’s maximum case size, 2WD NP leaves 2.85 mm to the rear panel and 2.39 mm to the USB jacket on the Y beam route. The motor leads are omitted. Check the wire exit and connector on the actual motor.

## Finding parts

Select an assembly in the tree and press **Space** to toggle it. The clear panels allow click-through in the 3D view. Hide **Panels → Side Panels and Lid** or **Panels → Clicky-Clack Door → Door Leaf** to expose the interior.

| Branch | Installed configuration |
|---|---|
| **Gantry** | LDO CNC plates, 45 mm shaft NEMA 17 motors, GT2 20T pulleys, 9 mm belts, MGN9 Y rails and MGN12H X block. The X switch rides on the carriage. The rear crossbar carries the Y switch. |
| **Gantry → X Axis → Toolhead Assembly · XOL** | XOL MGN12H Arch-clip carriage with 9 mm clamps, WristWatch BMG v3, Dragon UHF without extender, Mini mount, standard ducts, two 4010 blowers, 2510 hotend fan, LEDs, Beacon Rev H and Nitehawk 36. Umbilical strain relief is fitted. The flexible loom is omitted. |
| **Z Assembly** | Three Z drives, bed stack, WAGO mount and Z chain. The three-hole anchors match the modeled end links. Beacon replaces the mechanical Z switch. |
| **Skirt** | 250 skirt set, Adam Tech inlet in **Rear**, two fans on the right and Mini 12864 display in **Front**. |
| **Electronics** | Octopus, Pi, power supplies, SSR, DIN rails and distribution hardware. The layout is a reference. Verify the real boards, locations and wiring before designing around them. |
| **Frame** | Corner, top, bottom, rear and bed extrusions, braces, anchors, fasteners and the camera installation. |
| **Frame → Nocturne Camera** | Mount, cover, board, hardware, USB lead, front tie and the selected keepers or rear guide. Select **Cover** and set **Data → Inspection → Cover Slide** to 40 mm to see the board. Return it to 0 mm for the installed position. |
| **Panels** | Side panels, lid, rear, deck, base, wire covers and deck supports. |
| **Panels → Clicky-Clack Door** | Included with the clear sides. The slotted 2020 frame has lift-off hinges on the right and the handle on the left. The latch clip retains the left side panel. |
| **Filament Path** | Rear inlet and exhaust plate. The clear enclosure also shows the spool holder, PTFE guide and reverse Bowden tube to the WristWatch. |

The seven main branches follow the Voron assembly. Stock toolhead and probe options, X/Y cable chains and mounts, alternative inlets, spare skirt sizes and assembly jigs are omitted. Some repeated hardware is grouped in compounds. To edit one fastener, use **Part → Compound → Explode compound** on a copy.

## Clicky-Clack door

Choose **Original clear sides** in **Side Panel Controls**. Select **Panels → Clicky-Clack Door → Door Controls**. Under **Data → Door**, set **Door Position** to **Open** and adjust **Opening Angle**. The default is 90°. **Closed** returns the door to its saved position. **Unlatched** shows the handle pulled 6.2° with the door still against the seal.

The open poses cover **3° to 180°**. The rigid handle and catch overlap briefly during the first few degrees of swing. The model skips that transition and omits plastic flex and foam compression.

The frame uses two 500 mm uprights, two 370 mm rails, a 380 × 470 × 3 mm pane and a 3 mm perimeter seal. The model assumes a centered latch and hinge joints 100 mm from the top and bottom edges. Check these positions on VT629 before designing mating parts. With the door closed, the leaf clears the nearest Nocturne mounting nut by 17.35 mm and the display hinge by 3.39 mm.

## Design references

The motion system is static. Moving the toolhead alone leaves the belts and PTFE tube in their saved positions. The nozzle is at **(−195.000, 163.650, −209.324) mm** in Voron coordinates, 7.43 mm above the sheet. The duct lips sit 1.45 mm above the tip and the Beacon sensing face sits 2.86 mm above it. The coil offset is **X 0, Y +22 mm** per [beacon.cfg](../klipper_config/beacon.cfg).

- The [VT629 slicer profile](../../OrcaSlicer/machine/VT629%20-%200.4.json) uses the 250 class. The frame is 410 × 410 mm with 500 mm posts. The assembly models a 254 × 254 × 6.35 mm plate. Voron's [plate drawing](https://github.com/VoronDesign/Voron-Trident/blob/7fcb3257a3063225934d9608f82037aa6587d844/Drawings_DXFs/Build_Plate/VRN-BP-VT-250-R0_-_VORON_Trident_Build_Plate_250mm.pdf) specifies 9.5 mm. Measure the installed plate for thickness-critical work.
- The 330 mm X beam and XY joints sit 7.5 mm forward of the Builder pose to preserve the nozzle location. The belt runs follow the Monolith paths, wrap around the XOL tubes and engage the pulley teeth. Straight runs use smooth envelopes. The NP rear support uses 2020 corner brackets. FT uses the reversed offset brackets.
- The [Klipper configuration](../klipper_config/printer.cfg) specifies 246 × 256 mm. In 2WD NP the XOL clears the joints at ±123 mm from center. At ±125 mm the clamps intersect the bearings. The modeled Y blocks have about 259 mm between hard stops at the front and rear plates. The Y check used −131.5 to +124.5 mm from the saved pose and allowed switch lever movement. Measure the actual switch trip points and overtravel before relying on these limits.
- [nitehawk.cfg](../klipper_config/nitehawk.cfg) supplies the 50:10 gearing and X-switch configuration. The model uses the v1.4 toolboard with 20 mm standoffs. The hotend is an external fit reference with the extender removed and the nozzle raised 8.5 mm. Confirm actual hardware, probe gap and cable clearance on the machine.
- The Z chain keeps its 17 mm pin pitch. The upper end was realigned by 2.5 mm to the insert axes. The simplified end link meets the insert lip with 0.15 mm of overlap. Imported threads, fits and cable anchors also have small local overlaps. Use the original manufacturing files for printing.
- The Nocturne lens is 110 mm above the nozzle. The previews highlight the USB jacket in teal and the reused anchor in orange. The Y beam route uses about 0.97 m of the 2 m lead to the rear deck exit. The run to the front-left Pi is unmodeled. Verify the actual board and harness against the [installation guide](Camera/Nocturne/README.md) before fitting.

## Sources

Saved and reopened in FreeCAD 1.1.3. The frame, bed, skirts and enclosure come from the R2 assembly. The Y beam screws, side seals and FT support hardware come from R1. [Voron license](upstream/LICENSE).

| Voron source | Archive SHA-256 | STEP SHA-256 |
|---|---|---|
| [Trident R2 base](https://github.com/VoronDesign/Voron-Trident/blob/7fcb3257a3063225934d9608f82037aa6587d844/CAD/trident_assembly.step.zip) | `9fe5a74f77048603e9289bdfcfa0db60b443252b9236ac3ef39821dc2a91209a` | `416eda4e9212b894ed6f78ad3a6af55757115ebfcc4c18db933743d97dd48ccf` |
| [VTr1 frame hardware](https://github.com/VoronDesign/Voron-Trident/blob/86eae85057df4e3d1a07fe7eae44d6126724fe00/CAD/Trident_Assembly_STEP.zip) | `324ee585b875030249a33579991a1664a0ffd404105c37c7ea0aa7035ba34c55` | `e26006c887004d1dcacac36e08ca083268336d80668ea2d868a16e2b20aee370` |

- [Monolith3D · LDO Monolith Gantry Kits](https://github.com/Monolith3D/LDO_Monolith_Gantry_Kits/tree/710457a385fe2552f0a307f0f97148e2654899fd/CAD) and [Monolith Gantry](https://github.com/Monolith3D/Monolith_Gantry/tree/6c4a47a543d1c8338c88024846118feaf5547bd3/CAD). The [default Builder configuration](https://build.monolith3d.xyz/?builder=1#gantry/M-VT-2-9-0-P-S-FT-NP-N-Y-250-250) uses VT, 250 × 250, LDO, 9/10 mm, long shafts and the Y switch. The XOL supplies its own X switch, so the separate gantry X housing is omitted. Checked all six builds against their Builder STEP assemblies. Adapted the beam position, belt ends, rear supports and grouping for VT629. Adjusted one edge tolerance on the Y switch housing to survive export. Monolith components and adaptations are under [CC BY-NC-SA 4.0](upstream/LICENSE-Monolith.txt).
- [Monolith3D · Structural Side Panels V2-VT](https://github.com/Monolith3D/MISC/tree/0275989a73178b8d76187c28e0869fc3fa041545/Structural_Side_Panels_V2-VT). Placed and recolored the VT_250 plate, one-piece gasket and fasteners from the [published STEP](https://github.com/Monolith3D/MISC/blob/0275989a73178b8d76187c28e0869fc3fa041545/Structural_Side_Panels_V2-VT/CAD/Structural_Side_Panels_V2-VT.step) without changing their geometry. The [plate DXF](https://github.com/Monolith3D/MISC/blob/0275989a73178b8d76187c28e0869fc3fa041545/Structural_Side_Panels_V2-VT/DXFs/VT_250.dxf) and [gasket DXF](https://github.com/Monolith3D/MISC/blob/0275989a73178b8d76187c28e0869fc3fa041545/Structural_Side_Panels_V2-VT/DXFs/VT_250_single_piece_gasket.dxf) contain the cutting patterns. [CC BY-NC-SA 4.0](upstream/LICENSE-Monolith.txt).
- [tanaes · Clicky-Clack Fridge Door](https://github.com/tanaes/whopping_Voron_mods/tree/62268ed817878e54d6a1186882060aa8368d4f0f/clickyclacky_door). Adapted the v14 Fusion geometry and published print revisions to the Trident 250 dimensions. The door uses the Trident's slotted profile, mirrored hinges and 45 mm dowels. Retainers, seal and hardware fits are simplified. Use the linked STLs for printing. [GPLv3](upstream/LICENSE).
- [Armchair Heavy Industries · XOL](https://github.com/Armchair-Heavy-Industries/Xol-Toolhead/tree/c00b13ef851d38fef6e295e18296650e1ca50d7e/CAD). Used the 20240615 assembly guide, MGN12H carriage and 9 mm belt clips from the parts STEP files, the Dragon UHF Mini fan mount, probe modules, G2SA adapter, WWBMG front and WWBMG strain relief from the EBB mounts file. See the [mount selection table](https://github.com/Armchair-Heavy-Industries/Xol-Toolhead/blob/c00b13ef851d38fef6e295e18296650e1ca50d7e/docs/printing.md) and [XOL license](upstream/LICENSE-XOL.txt).
- [Voron contributors · WristWatch BMG v3](https://github.com/bythorsthunder/Voron_Mods/blob/7be44f0a8e23e4b8d938e2354b8bfd3ad595644b/Wristwatch_Extruder_BMG/CAD/Wristwatch%20BMG%20v3.step). The 10T plate, arm and drive components are from this assembly. The print support and alternate housings were omitted. [Repository license](upstream/LICENSE).
- [Beacon · Rev H normal](https://github.com/beacon3d/docs/blob/bb8e34c6fd7fb3b200c3a2688fee9f4ce8c76278/mcad/beacon/Beacon_RevH_Assm_Normal.STEP). The reference disk and keep-out volume were omitted. [Beacon license](upstream/LICENSE-Beacon.txt).
- [LDO · Nitehawk 36](https://github.com/MotorDynamicsLab/Nitehawk-36/blob/feae221a011b71557e052a52fef90ecce21b2477/CAD/Nitehawk-36_V1.4%203D%20Model.step) and [Phaetus · Dragon UHF dimensional reference](https://github.com/Phaetus/Dragon-UHF/tree/922008ada144cf337b42533458d64b4b01c4c85d).
