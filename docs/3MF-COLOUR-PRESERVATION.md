# 3MF import, repair and colour preservation

MakerWorld 3MF import and reading existing colour painting already exist in Snapmaker Orca. LEMYO does not claim to introduce them.

## Repair

LEMYO adds colour-paint transfer when repair changes the mesh, rather than clearing painting before repair. Colour boundaries on changed surfaces can be approximate and should be checked before slicing. This is not a guarantee of lossless colours for every damaged model or a claim to have invented colour-preserving repair.

The official [2.4.2 repair path](https://github.com/Snapmaker/OrcaSlicer/blob/v2.4.2/src/slic3r/GUI/GUI_ObjectList.cpp#L5701) calls a [clearing function](https://github.com/Snapmaker/OrcaSlicer/blob/v2.4.2/src/slic3r/GUI/Plater.cpp#L23732) before repair. The corresponding LEMYO source paths are `src/libslic3r/MeshPaintTransfer.hpp` and `src/slic3r/Utils/FixModelByWin10.cpp`.

## Simplification

**Colour preservation after simplification is not an advertised LEMYO feature. Simplification can remove colour painting.** The previous description incorrectly included it among the functional additions. Code inspection alone did not establish that the user-facing workflow preserved colours.
