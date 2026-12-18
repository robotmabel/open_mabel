# MABEL sheet-metal fabrication

Use **5052-H32 aluminium**. The seven reference patterns make eight pieces for one robot.
Select one lift adapter. The [v4 upper assembly](../cad/assembly_v4_upper.step.zip) uses the
[66 mm web version](v4/) in place of the original 110 mm web version.

[Download the reference DXF set](MABEL_sheet_metal.zip) · [Thickness and quantity CSV](parts.csv) · [Historical quotes](../README.md#sheet-metal-fabrication)

## Cut list

All dimensions are in millimetres. Select the stock thickness explicitly when ordering.
A flat DXF describes the cut path. The thickness in its comment may be ignored by CAM software.

| Ref | Part and DXF | Qty | Thickness (mm) | Flat size (mm) | Bends | Operations |
|---|---|---:|---:|---|---:|---|
| 1.02 | [Base sheet metal, lower](dxf/1.02_base_lower.dxf) | 1 | **3.175** | 429.6 × 431.8 | 0 | Laser cutting only |
| 1.03 | [Base sheet metal, upper](dxf/1.03_base_upper.dxf) | 1 | **3.20** | 557.4 × 557.4 | 4 | Bends, dimple forming, hardware insertion, tapping |
| 2.02 | [Lift-to-torso adapter (original)](dxf/2.02_lift_to_torso_adapter.dxf) | 1 | **3.20** | 311.4 × 110.0 | 2 | Bends, dimple forming, hardware insertion, tapping |
| 2.03 | [Torso output plate](dxf/2.03_torso_output_plate.dxf) | 1 | **6.30** | 196.0 × 77.5 | 1 | Bend, hardware insertion, tapping |
| 2.04 | [Body bottom plate](dxf/2.04_body_bottom_plate.dxf) | 1 | **3.20** | 168.4 × 60.0 | 2 | Bends, hardware insertion, tapping |
| 2.05 | [Arm mounting plate](dxf/2.05_arm_mounting_plate.dxf) | 2 | **3.20** | 130.0 × 60.0 | 0 | Hardware insertion, tapping |
| 2.06 | [Neck mounting plate](dxf/2.06_neck_mounting_plate.dxf) | 1 | **3.20** | 115.4 × 60.0 | 2 | Bends only |

**For v4**, replace row 2.02 with [2.02 v4 DXF](v4/2.02_adapter_v4_3.20mm.dxf),
one piece, **3.20 mm**, 299.1 × 110.0 mm, two bends. Send the
[folded STEP](v4/2.02_adapter_folded.step) with it and confirm the bend allowance.

## Revision checks

- **1.02 lower base** uses **1/8 in (3.175 mm)** stock by manufacturing specification.
  The source `base_manufacture/body_plate` solid is 6.00 mm thick. Its face projection
  supplies the outline and 19 internal openings. Check fastener engagement and spacers
  for the thinner stock. The source solid is unchanged.
- **1.03 upper base** measures 3.20 mm between opposite faces. The flat includes the
  0.0078 mm straight segment between two arcs of an internal slot, restored from the
  folded base to close the cut path.
- **2.02 lift adapter** has two revisions. The original has nine web openings.
  The v4 part has five. Compare the [v4 drawing and fold notes](v4/) to your lift.
- **2.03 torso output plate** and **2.06 neck plate** measure 6.30 mm and 3.20 mm
  respectively between opposite faces in the v4 STEP. Check mounting holes and bend
  directions against the assembly you are building.
- **2.04 body bottom** and **2.05 arm mounts** use the 3.20 mm measurements from
  the reference `body_structure` and `arm_mounting_plate` designs. Their flat patterns
  have not been matched to separate bodies in the v4 assembly. Verify those interfaces
  before ordering for v4.

## CAM setup

1. Import at 1:1 in millimetres (`$INSUNITS = 4`). Compare overall size with the cut list.
2. For 1.02, cut the closed profiles on layer `0`. For the other parts cut only
   `OUTER_PROFILES` and `INTERIOR_PROFILES`. Preserve arcs, splines and ellipses.
3. Use `BEND` for bend centre lines and `BEND_EXTENT` for the bend boundaries.
   Exclude both layers from laser cutting. Confirm inside radii, bend direction
   and allowances with the shop using the folded model.
4. Specify any threads, inserts and dimples separately. Obtain a new quote for
   the selected thickness. The [original prices](../README.md#sheet-metal-fabrication)
   used 0.080 in stock.

## Reference previews

<p>
<img src="previews/1.02_base_lower.svg" width="300" alt="1.02 lower base">
<img src="previews/1.03_base_upper.svg" width="300" alt="1.03 upper base">
</p>
<p>
<img src="previews/2.02_lift_to_torso_adapter.svg" width="380" alt="2.02 original lift adapter">
<img src="previews/2.03_torso_output_plate.svg" width="240" alt="2.03 torso output plate">
</p>
<p>
<img src="previews/2.04_body_bottom_plate.svg" width="220" alt="2.04 body bottom">
<img src="previews/2.05_arm_mounting_plate.svg" width="180" alt="2.05 arm mount">
<img src="previews/2.06_neck_mounting_plate.svg" width="160" alt="2.06 neck mount">
</p>

The reference set comes from Fusion 360 flat patterns and the 1.02 face projection.
The 1.03 export was converted from inches by a factor of 25.4. All patterns carry
a DXF group 999 comment with the stock and quantity. The ZIP includes thickness and quantity in each DXF filename,
a matching manifest and ordering notes. The v4 alternative is separate.

Licensed under [CERN-OHL-S-2.0](../../LICENSE-HARDWARE.txt).
