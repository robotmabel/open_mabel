# 2.02 · Lift-to-torso adapter for the v4 upper assembly

[Flat DXF](2.02_adapter_v4_3.20mm.dxf) · [Folded STEP](2.02_adapter_folded.step) · [Complete upper assembly](../../cad/assembly_v4_upper.step.zip)

Order **one** in **3.20 mm 5052-H32 aluminium** in place of the original 2.02.
The 66 mm web has four slots and one central hole. The two end plates have
eight and fifteen holes. The original 110 mm web has four additional slots.

![V4 adapter flat pattern with two red dashed bend lines](2.02_adapter_v4_3.20mm.svg)

The DXF unfolds the planar faces of the adapter in `assembly_v4_upper.step`.
The two parallel 90° bends form a U, with both end plates on the same side of
the web. The inside radius is 3.20 mm. The straight span between bend tangencies
is 81.60 mm. Each bend runs across 66 mm.

The nominal flat measures **299.1 × 110.0 mm**. Each bend uses a 7.2382 mm allowance
calculated as π/2 × (3.20 + 0.44 × 3.20). The assumed K-factor of 0.44 reproduces
the original 2.02 flat pattern’s bend allowance. **Confirm the allowance with the
fabricator before cutting.** Use the folded STEP as the dimensional reference
if their tooling requires a different flat.

Cut only `OUTER_PROFILES` and `INTERIOR_PROFILES`. The two `BEND` lines and
four `BEND_EXTENT` lines are references. Confirm secondary operations for this
revision separately. The older quote covers the original design.
