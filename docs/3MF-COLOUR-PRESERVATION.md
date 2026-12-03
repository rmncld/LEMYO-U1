# 3MF import, repair and colour preservation

## Existing in official Snapmaker Orca

MakerWorld/Bambu-format 3MF import and reading existing colour painting are upstream features. LEMYO does not introduce them. Repairing a mesh is also an existing operation; it is not a new MakerWorld download or import service.

## LEMYO's change

When repair or simplification changes triangle geometry, LEMYO prepares a replacement mesh and transfers surface annotations before applying it. Unchanged matching faces retain their annotations; changed faces use a geometric transfer. This covers colour painting and the other supported surface annotations. Failed preparation leaves the original in place.

Colour boundaries on changed surfaces are approximate. Strong simplification, thin details and nearby opposing surfaces need visual inspection. This is not a guarantee of lossless colours for every damaged model, nor a claim to have invented paint-preserving repair.

## Compared with official 2.4.2

The official [repair path](https://github.com/Snapmaker/OrcaSlicer/blob/v2.4.2/src/slic3r/GUI/GUI_ObjectList.cpp#L5701) calls `clear_before_change_mesh` before repair. The official [simplification path](https://github.com/Snapmaker/OrcaSlicer/blob/v2.4.2/src/slic3r/GUI/Gizmos/GLGizmoSimplify.cpp#L538) does the same. The [clearing function](https://github.com/Snapmaker/OrcaSlicer/blob/v2.4.2/src/slic3r/GUI/Plater.cpp#L23732) resets colour segmentation, support, seam and fuzzy-skin annotations across the object's volumes.

In the complete LEMYO source archive attached to the release, see `src/libslic3r/MeshPaintTransfer.hpp`, `src/slic3r/Utils/FixModelByWin10.cpp` and `src/slic3r/GUI/Gizmos/GLGizmoSimplify.cpp` for the replacement paths. Their presence was checked against the published source archive. This comparison checks code behaviour; it does not certify every possible 3MF file or repaired mesh.