# VT629 · Voron Trident 250

Open [VT629_AsBuilt.FCStd](VT629_AsBuilt.FCStd) in FreeCAD. The file contains the complete printer reference, including the R1 gantry, XOL toolhead and front-left Nocturne camera. All geometry is embedded.

| VT629 | Front-left camera, panels and X axis hidden |
|:---:|:---:|
| ![Trident 250 with the camera above the left idler](Camera/Nocturne/VT629.png) | ![Nocturne cover, post mount and USB lead](Camera/Nocturne/Corner.png) |

[Camera print files and installation](Camera/Nocturne/README.md) · [OrcaSlicer project](Camera/Nocturne/VT629_R1_Nocturne.3mf) · [Full-size templates](Camera/Nocturne/Nocturne_install.pdf) · [Offline view comparison](Camera/Nocturne/Nocturne.html)

## Finding parts

Select an assembly in the tree and press **Space** to toggle it. Hide **Panels → Transparent Panels** to reach through the doors, sides and lid. The glazing also allows click-through in the 3D view.

| Branch | Installed configuration |
|---|---|
| **Gantry** | R1 drives, idlers and XY joints, MGN9 Y rails, MGN12H X block, Gates idlers and two 6 mm belts. The X switch rides on the carriage. The Y switch sits under the A drive. |
| **Gantry → X Axis → Toolhead Assembly · XOL** | Standard XOL carriage, WristWatch BMG v3, Dragon UHF without extender, Mini mount, standard ducts, two 4010 blowers, 2510 hotend fan, LEDs, Beacon Rev H and Nitehawk 36. Umbilical strain relief is fitted. The flexible loom is omitted. |
| **Z Assembly** | Three Z drives, bed stack, WAGO mount and Z chain. The three-hole anchors match the modeled end links. Beacon replaces the mechanical Z switch. |
| **Skirt** | 250 skirt set, Adam Tech inlet in **Rear**, two fans on the right and Mini 12864 display in **Front**. |
| **Electronics** | Octopus, Pi, power supplies, SSR, DIN rails and distribution hardware. The layout is a reference. Verify the real boards, locations and wiring before designing around them. |
| **Frame** | Corner, top, bottom, rear and bed extrusions, braces, anchors, fasteners and the fixed camera installation. |
| **Frame → Nocturne Camera** | Mount, cover, board, mounting hardware, USB lead, both 2.5 mm ties and rear guide. Select **Cover** and set **Data → Inspection → Cover Slide** to 40 mm to see the board. Return it to 0 mm for the installed position. |
| **Panels** | Transparent and opaque panels, deck wire covers, door hardware and deck supports. |
| **Filament Path** | Spool holder, PTFE holder and plate, reverse Bowden tube routed to the WristWatch. |

The seven main branches follow the Voron assembly. Stock toolhead and probe options, X/Y cable chains and mounts, alternative inlets, spare skirt sizes and assembly jigs are omitted. Some repeated hardware is grouped in compounds. To edit one fastener, use **Part → Compound → Explode compound** on a copy.

## Design references

The file is a static assembly. Moving the toolhead alone leaves the belts and PTFE tube in their saved positions. The nozzle is at **(−195.000, 163.650, −209.324) mm** in Voron coordinates, 7.43 mm above the sheet. The duct lips sit 1.45 mm above the tip and the Beacon sensing face sits 2.86 mm above it. The coil offset is **X 0, Y +22 mm** per [beacon.cfg](../klipper_config/beacon.cfg).

- The [VT629 slicer profile](../../OrcaSlicer/machine/VT629%20-%200.4.json) uses the 250 class. The frame is 410 × 410 mm with 500 mm posts. The assembly models a 254 × 254 × 6.35 mm plate. Voron's [plate drawing](https://github.com/VoronDesign/Voron-Trident/blob/7fcb3257a3063225934d9608f82037aa6587d844/Drawings_DXFs/Build_Plate/VRN-BP-VT-250-R0_-_VORON_Trident_Build_Plate_250mm.pdf) specifies 9.5 mm. Measure the installed plate for thickness-critical work.
- The R1 gantry uses the original rail and carriage coordinates. Both toothed belt paths terminate at the XOL clamps. The right front bearing stack was raised 1.8 mm to center it in its housing. Slot nuts were aligned with their screws and right-joint bolts sized for the removed chain bridge and switch pod. The two lower drive housings needed local face repairs on import.
- [nitehawk.cfg](../klipper_config/nitehawk.cfg) supplies the 50:10 gearing and X-switch configuration. The model uses the v1.4 toolboard with 20 mm standoffs. The hotend is an external fit reference with the extender removed and the nozzle raised 8.5 mm. Confirm actual hardware, probe gap and cable clearance on the machine.
- The Z chain keeps its 17 mm pin pitch. The upper end was realigned by 2.5 mm to the insert axes. The simplified end link meets the insert lip with 0.15 mm of overlap. Imported threads, fits and cable anchors also have small local overlaps. Use the original manufacturing files for printing.
- The Nocturne lens is 110 mm above the nozzle. The modeled 2 m cable runs about 0.96 m to the rear deck exit. The remainder to the Pi is unmodeled. Verify the actual board and harness against the [installation guide](Camera/Nocturne/README.md) before fitting.

## Sources

Saved and reopened in FreeCAD 1.1.3. The frame, bed, skirts and enclosure come from the R2 assembly. VT629 uses the earlier R1 gantry. Both source archives are available directly from Voron Design under the [Voron license](upstream/LICENSE).

| Voron source | Archive SHA-256 | STEP SHA-256 |
|---|---|---|
| [Trident R2 base](https://github.com/VoronDesign/Voron-Trident/blob/7fcb3257a3063225934d9608f82037aa6587d844/CAD/trident_assembly.step.zip) | `9fe5a74f77048603e9289bdfcfa0db60b443252b9236ac3ef39821dc2a91209a` | `416eda4e9212b894ed6f78ad3a6af55757115ebfcc4c18db933743d97dd48ccf` |
| [VTr1 gantry](https://github.com/VoronDesign/Voron-Trident/blob/86eae85057df4e3d1a07fe7eae44d6126724fe00/CAD/Trident_Assembly_STEP.zip) | `324ee585b875030249a33579991a1664a0ffd404105c37c7ea0aa7035ba34c55` | `e26006c887004d1dcacac36e08ca083268336d80668ea2d868a16e2b20aee370` |

- [Armchair Heavy Industries · XOL](https://github.com/Armchair-Heavy-Industries/Xol-Toolhead/tree/c00b13ef851d38fef6e295e18296650e1ca50d7e/CAD). Used the 20240615 assembly guide, the Dragon UHF Mini fan mount, probe modules, G2SA adapter, WWBMG front and WWBMG strain relief from the EBB mounts file. See the [mount selection table](https://github.com/Armchair-Heavy-Industries/Xol-Toolhead/blob/c00b13ef851d38fef6e295e18296650e1ca50d7e/docs/printing.md) and [XOL license](upstream/LICENSE-XOL.txt).
- [Voron contributors · WristWatch BMG v3](https://github.com/bythorsthunder/Voron_Mods/blob/7be44f0a8e23e4b8d938e2354b8bfd3ad595644b/Wristwatch_Extruder_BMG/CAD/Wristwatch%20BMG%20v3.step). The 10T plate, arm and drive components are from this assembly. The print support and alternate housings were omitted. [Repository license](upstream/LICENSE).
- [Beacon · Rev H normal](https://github.com/beacon3d/docs/blob/bb8e34c6fd7fb3b200c3a2688fee9f4ce8c76278/mcad/beacon/Beacon_RevH_Assm_Normal.STEP). The reference disk and keep-out volume were omitted. [Beacon license](upstream/LICENSE-Beacon.txt).
- [LDO · Nitehawk 36](https://github.com/MotorDynamicsLab/Nitehawk-36/blob/feae221a011b71557e052a52fef90ecce21b2477/CAD/Nitehawk-36_V1.4%203D%20Model.step) and [Phaetus · Dragon UHF dimensional reference](https://github.com/Phaetus/Dragon-UHF/tree/922008ada144cf337b42533458d64b4b01c4c85d).
