# Z contouring (ZAA) in LEMYO U1

## Origin and implementation

Ported from [OrcaSlicer PR #12736](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736), by adob / Matthias Nott and contributors, under the existing AGPL-3.0 licensing. Reference merge: `0f366ddff14a37a9c19fc6f626bd0191799f007f`.

The core implementation uses mesh intersections to generate eligible three-dimensional extrusion paths and adjust extrusion. LEMYO integrates it with the native U1 pipeline: colour clipping preserves Z coordinates, preview metadata retains nominal layers separately from XYZ, and option changes invalidate slicing caches. U1 start/end sequences and tool assignments are retained.

This is not a new algorithm invented by LEMYO. See [the implementation note](../doc/ZAA-U1.md).

## Quality settings

![Quality settings](images/zaa-quality-settings.png)

The capture shows where the setting appears in Advanced Quality. It is an interface capture; the numerical benchmark below uses 35° for the angle, rather than the 0° visible in that capture.

## Controlled export comparison

Model: TeachingTech's [undulating block](https://www.printables.com/model/848822-non-planar-3d-printing-test-models), uniformly scaled to 60%, 60 × 60 × 5.4 mm. Model provenance records CC BY 4.0; the STL is not bundled here.

Both projects used native Snapmaker PLA Basic U1 settings, a 0.4 mm Standard nozzle, 0.20 mm layers including the first, two walls, 10% infill and five top layers. Wall and top surface speeds: 20 mm/s. Supports and ironing off. Only `zaa_enabled` differed between the projects. ZAA settings: minimum 0.05 mm, angle 35°, fill alternation retained.

| Export measurement | Without ZAA | With ZAA |
| --- | ---: | ---: |
| Extruded movements | 41,045 | 50,711 |
| Extruded movements with changing Z | 0 | 8,672 |
| Contoured extrusion segments | 0 | 15,062 |
| Minimum offset from nominal Z | 0 mm | −0.146 mm |
| Maximum offset from nominal Z | 0 mm | +0.050 mm |
| Estimated print time | 37m04s | 37m30s |

Both exports use logical tool T0. Neither contains a last-use unloading procedure. The two previews covered all 27 layers; the native export check passed 11 assertions. No file was sent to the U1 and no print was started as part of this comparison.

![Real contoured segment, nominal reference and offset map](images/zaa-toolpath-comparison.png)

The figure displays actual exported contour coordinates against the nominal planar reference and an XY offset map. It is not a physical print comparison or a prediction of surface finish.

[Machine-readable measurements and G-code hashes](validation/zaa-undulating-block.json) · [Model provenance](validation/zaa-model-source.txt).

## What remains to test

Print the two variants with the same ordinary PLA spool, machine and settings, then compare the curved surface. Model geometry affects the benefit; ZAA is not a promise to remove all layer lines, nor a replacement for support, overhang or collision checks.
