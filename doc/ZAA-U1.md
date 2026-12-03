# Z contouring in the U1 TEST branch

## Upstream source and licence

The implementation is ported from OrcaSlicer pull request 12736 by adob / Matthias Nott and its contributors:
https://github.com/OrcaSlicer/OrcaSlicer/pull/12736

Reference merge commit: `0f366ddff14a37a9c19fc6f626bd0191799f007f`.
Reference feature head: `3d0b24f94db0698f5b38f824e65bf56e18a26d2a`.
The original source is distributed under GNU AGPL version 3. The repository's original copyright notices and LICENSE.txt remain applicable. This port does not claim authorship of the ZAA algorithm.

## Integration

The upstream implementation provides three-dimensional extrusion paths, the contouring step after infill/ironing, an offset slicing plane, mesh raycasting, per-point Z emission and extrusion adjustment. Settings belong to print regions, so objects and parts can override them. Fill direction and perimeter height adjustment use the upstream options. Contoured paths use linear XYZ moves rather than XY-only fitted arcs.

The previous limited projection in the G-code writer has been removed. The native U1 tool assignment, start/end sequences, flow variants, tool changes and optional last-use plan remain in the U1 implementation. Their commands are not replaced by commands from another printer.

U1-specific adaptations preserve contour Z coordinates when colour segmentation clips paths in XY. Preview metadata identifies a move's nominal sliced layer separately from its actual XYZ coordinates. Changing ZAA options invalidates slicing so that old contoured paths cannot be reused after disabling the feature. The U1 cache/re-slice branch invokes contouring as well.

## Verification

Local comparison uses the same dragon, scale, material settings, layer height, supports and head assignment, changing only the ZAA enable flag. It compares exported movements and checks the nominal-layer metadata separately. These checks do not execute printer commands.

An upstream feature port is not a physical-print certification. Upstream restrictions on special paths and object instances remain relevant; unsuccessful slicing must report an error instead of producing an unverified print file. No firmware changes or automatic printing are part of this integration.
