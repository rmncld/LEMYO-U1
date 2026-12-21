# LEMYO U1

An independent Windows edition of Snapmaker Orca 2.4.2, with an integrated U1 dashboard and Z contouring (ZAA).

[Français](README.fr.md) · [Screenshots](docs/SCREENSHOTS.md) · [ZAA details and checks](docs/ZAA.md) · [Build and provenance](docs/BUILD-WINDOWS.md)

**Community beta for Windows x64.** [Download the installer and complete corresponding sources](https://github.com/rmncld/LEMYO-U1/releases/tag/v2.4.2-lemyo-beta.1-r8).

This repository presents the release, screenshots and validation notes. The matching application sources are attached to the current release. Unchanged dependency sources are linked from its release notes.

![LEMYO U1 dashboard](docs/images/u1-dashboard.png)

## Revision 8 — 21 December 2026

Windows build **2.4.2.8** adds manual Color Mixing percentages, more compatible suggestions and estimated mixed colours in the sliced preview. The editor, saved swatches and preview use one estimator. **Tool** view keeps the actual component filament colours.

An exported 21-layer project confirms real tool changes for both mixtures. Short intervals necessarily round the requested layer proportions; apparent colours are estimates. See [Color Mixing controls, screenshot and exported G-code check](docs/COLOR-MIXING.md).

## Retained from revision 7 — 14 December 2026

Revision 7 introduced the following additions, retained in revision 8:

- Dedicated Calibration and Filament Manager tabs after Project.
- Persistent RFID spool inventory, editable nominal/remaining mass and recognised-spool indicators.
- Automatic estimated consumption for tracked jobs; interrupted multicolour jobs use saved per-colour G-code checkpoints instead of a uniform progress percentage.
- A persistent accounting journal avoids charging the same job twice after restarting LEMYO. Uncertain stops, missing associations or incomplete tracking are marked **Check estimate**.

Checkpoint analysis currently needs LEMYO running and access to the printer's local network, including when its connection is Cloud. It analyses explicit G-code extrusion, not a physical weight measurement or a complete measurement of native purge/calibration routines. See [filament accounting](docs/FILAMENT-ACCOUNTING.md) and [update instructions](docs/UPDATES.md).

## What LEMYO adds

- A single U1 dashboard with toolhead states, reported nozzle diameter and flow type, temperatures, spool colours, filament details and machine lifetime pickup counters.
- Z contouring (ZAA), ported from OrcaSlicer and integrated into Quality and the U1 slicing paths. See the trajectory comparison below.
- Integrated access to printer controls, job information, file selection and print preferences, using the existing printer connection rather than requiring users to switch to the original device view.
- Multiple filament selection and sequential load/unload requests, with progress reported from the printer. These use native operations; they do not enable the printer touchscreen's local animations remotely.
- An optional, experimental plan to unload selected filaments after their last use, tied to the actual tool assignment. It is separate from manual loading/unloading in Device.
- Colour-paint transfer when repairing a mesh. Existing painting is transferred to the changed geometry rather than cleared first; inspect colour boundaries afterwards.
- A dedicated installer, shortcuts and an uninstaller. Preferences are kept across updates and uninstallation.

Snapmaker Orca already provides 3MF import, multicolour slicing, filament profiles, LAN/cloud connectivity and native machine controls. LEMYO integrates or extends these functions; it does not claim to have invented them. No printer firmware modification is included.

## Z contouring (ZAA)

ZAA changes the Z coordinate along eligible extrusion paths to follow a surface more closely. It is more than a preview effect and is not variable layer height alone. It does not remove every layer line on every model.

![ZAA in Quality](docs/images/zaa-quality-settings.png)

The implementation comes from [OrcaSlicer PR #12736](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736), by adob / Matthias Nott and contributors. LEMYO's work is the integration and U1 adaptations, including colour segmentation, preview layer metadata and re-slicing. Original credits and AGPL licensing are retained.

An exported G-code comparison on the same curved test model and PLA settings confirms that ZAA changes the extrusion paths in Z. A side-by-side printed comparison of surface finish is still to be completed. Detailed measurements are available on the [ZAA verification page](docs/ZAA.md).

![Actual ZAA trajectory and nominal planar reference](docs/images/zaa-toolpath-comparison.png)

The figure shows a real contoured segment against its nominal planar reference, and an offset map. It is not a photograph of two printed results. [Settings, attribution and numerical results](docs/ZAA.md).

## Current refresh and updates

The current installer contains Windows build **2.4.2.8** and retains revision 7's repair of existing Desktop and Start menu shortcuts. LEMYO launchers from 2.4.2.6 onward detect the higher build through the LEMYO update feed; earlier editions need one manual upgrade. Preferences, inventory and estimated masses are retained. [Update instructions](docs/UPDATES.md).

## Installation

Windows 10/11, x64. Installer: `LEMYO-U1-2.4.2-beta1-r8-Windows-x64-Setup.exe`.

The installer includes the LEMYO application and retrieves missing official components automatically. Internet access may be required on first launch. A separate TEST checkout or existing Orca installation is not required. The executable is currently unsigned.

Settings are stored in `%LOCALAPPDATA%/LEMYO-U1/Data`. Updates and uninstall retain that folder. Printer accounts and connections still depend on the official connection service and the user's own credentials.

## What is experimental?

**Unloading after a filament's last use is experimental and opt-in.** It follows the assigned toolheads and still needs supervised testing across more materials and printer configurations. Manual load/unload selection in the Device view is a separate function that uses the printer's native procedures.

ZAA is integrated and its exported paths have been checked. The remaining check is a controlled comparison of printed surface finish; the exported-path results alone do not prove a particular improvement on every model.

## Filament information and colour preservation

Filament information comes from data reported by the U1 or entered manually. Choosing a profile in Prepare does not rewrite a spool's RFID or automatically change its name on the printer screen. Toolhead pickup counters show the machine's lifetime totals.

Opening MakerWorld 3MF projects and reading their existing colour painting already work in official Snapmaker Orca. LEMYO's addition is transferring that painting when **repair changes the mesh**. This does not guarantee exact colour boundaries on altered surfaces: review them before slicing. Transfers that cannot be completed within the implementation's checks are rejected rather than deliberately clearing the original painting.

This is an improvement over the official 2.4.2 repair path, not a claim to have invented colour-preserving repair. See the [code comparison](docs/3MF-COLOUR-PRESERVATION.md).

Colour preservation after simplification is not an advertised LEMYO feature; simplification can remove the painting.

The printer firmware is unchanged. Remote triggering of the touchscreen's loading/unloading animations is not implemented. Filament profiles still require calibration appropriate to the material and nozzle.

## Sources and acknowledgements

Based on [Snapmaker Orca](https://github.com/Snapmaker/OrcaSlicer), with upstream OrcaSlicer, PrusaSlicer and other contributions. See [LICENSE.txt](LICENSE.txt), [upstream README](docs/UPSTREAM-README.md), source headers and bundled notices. These attributions remain part of the distribution. LEMYO U1 is an independent community project, not an official Snapmaker release.