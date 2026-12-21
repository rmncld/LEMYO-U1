# Color Mixing in revision 8

Revision 8 of LEMYO U1 Beta 1 adds editable percentages and an estimated mixed-colour preview to the existing Snapmaker Orca Color Mixing workflow.

## Controls and preview

- Ratio and Match allow numerical editing of two- and three-filament recipes. Other shares are redistributed to keep the total at 100%. Ratio's two-colour range is 10–90%; Match also respects its minimum-share setting.
- Suggestions include more compatible two- and three-colour combinations. Duplicate solid swatches are removed.
- The editor, saved recipe swatches and sliced Filament preview use the same colour estimator.
- Filament view shows the estimated apparent colour. Tool view shows the actual component filament colours. Material consumption remains assigned to physical filaments.
- `MIX_PREVIEW` comments carry display information only. They do not replace tool changes or control the printer.

![Manual percentages and colour suggestions](images/color-mixing-ratios-and-palette.png)

## Exported G-code check

A real 21-layer project was sliced and exported from the installed application, without starting a print. Its logical palette was F1 red, F2 black, F3 yellow and F4 white. G-code tool numbers are zero-based: T0 is logical F1, not necessarily physical head 1 after the launch-window assignment.

| Height interval | Requested recipe | Model-extrusion tools found in the exported file | Layer shares |
| --- | --- | --- | --- |
| 0.20–0.60 mm | F2 | T1 on all six layers | Black only |
| 0.68–0.92 mm | F1 20%, F2 60%, F3 20% | T0, T1, T2, T1 | 25%, 50%, 25% |
| 1.00–1.40 mm | F2 35%, F3 65% | T2, T2, T1, T2, T2, T1 | Approximately 33%, 67% |
| 1.48–1.80 mm | F4 | T3 on all five layers | White only |

Only T0–T3 were emitted; virtual filaments 5 and 6 were resolved to real component tools. Extruded XY moves on the model were checked separately from startup, purge and wipe-tower moves. The two mixed intervals carried their corresponding preview comments, which were cleared outside those intervals.

This confirms that the exported paths use the mixing recipes rather than merely repainting the preview. It also exposes a limitation: four whole layers cannot represent a 20/60/20 recipe exactly. The layer shares above are not mass percentages, since cross-sectional area varies by height. An apparent-colour swatch is an estimate, not a measured prediction of the printed surface. Filament opacity, thickness and lighting affect the result. Physical head assignments still need to match the installed spool colours in the launch window.

## Validation

- Native checks cover percentage totals and bounds, preview metadata boundaries, physical tool identity, mixed regions and layer-specific overrides.
- The complete native rerun passed 47 cases; 11 cases requiring additional local fixtures were skipped. One existing ZAA toggle check failed in an earlier run, then passed both in isolation and in the complete rerun. This intermittent result remains recorded rather than being presented as proof of zero regressions.
- An actual installer upgrade retained the filament inventory and remaining-material estimates. Desktop and Start menu shortcuts use the current launcher.
- No print, filament operation or calibration was started during this verification.

## Credits and experimental features

Color Mixing already exists upstream; this revision improves its controls and preview. Z contouring retains the upstream ZAA credits to adob / Matthias Nott and contributors, including [OrcaSlicer pull request 12736](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736). Original licence and copyright notices remain included.

Automatic unloading after a filament's last use remains opt-in and experimental. It requires inspection of the generated G-code and supervised physical trials. This release does not modify printer firmware.

