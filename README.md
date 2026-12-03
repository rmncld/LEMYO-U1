# LEMYO U1

An independent Windows edition of Snapmaker Orca 2.4.2, with an integrated U1 dashboard and Z contouring (ZAA).

[Français](README.fr.md) · [Screenshots](docs/SCREENSHOTS.md) · [ZAA details and checks](docs/ZAA.md) · [Build and provenance](docs/BUILD-WINDOWS.md)

**Community beta for Windows x64.** [Download the installer and complete corresponding sources](https://github.com/rmncld/LEMYO-U1/releases/tag/v2.4.2-lemyo-beta.1).

This repository presents the release, screenshots and validation notes. The complete application and dependency sources are attached to the release as separate archives.

![LEMYO U1 dashboard](docs/images/u1-dashboard.png)

## What LEMYO adds

- A single U1 dashboard with toolhead states, reported nozzle diameter and flow type, temperatures, spool colours, filament details and machine lifetime pickup counters.
- Z contouring (ZAA), ported from OrcaSlicer and integrated into Quality and the U1 slicing paths. See the trajectory comparison below.
- Integrated access to printer controls, job information, file selection and print preferences, using the existing printer connection rather than requiring users to switch to the original device view.
- Multiple filament selection and sequential load/unload requests, with progress reported from the printer. These use native operations; they do not enable the printer touchscreen's local animations remotely.
- An optional, experimental plan to unload selected filaments after their last use, tied to the actual tool assignment. It is separate from manual loading/unloading in Device.
- A dedicated installer, shortcuts and an uninstaller. Preferences are kept across updates and uninstallation.

Snapmaker Orca already provides 3MF import, multicolour slicing, filament profiles, LAN/cloud connectivity and native machine controls. LEMYO integrates or extends these functions; it does not claim to have invented them. No printer firmware modification is included.

## Z contouring (ZAA)

ZAA changes the Z coordinate along eligible extrusion paths to follow a surface more closely. It is more than a preview effect and is not variable layer height alone. It does not remove every layer line on every model.

![ZAA in Quality](docs/images/zaa-quality-settings.png)

The implementation comes from [OrcaSlicer PR #12736](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736), by adob / Matthias Nott and contributors. LEMYO's work is the integration and U1 adaptations, including colour segmentation, preview layer metadata and re-slicing. Original credits and AGPL licensing are retained.

On the TeachingTech undulating block, two exports with the same PLA settings produced **0 extruded moves with changing Z without ZAA**, and **8,672 with ZAA**. Estimated times were 37m04s and 37m30s. This checks exported paths, not a measured improvement in physical print quality.

![Actual ZAA trajectory and nominal planar reference](docs/images/zaa-toolpath-comparison.png)

The figure shows a real contoured segment against its nominal planar reference, and an offset map. It is not a photograph of two printed results. [Settings, attribution and numerical results](docs/ZAA.md).

## Installation

Windows 10/11, x64. Installer: `LEMYO-U1-2.4.2-beta1-Windows-x64-Setup.exe`.

The installer includes the LEMYO application and retrieves missing official components automatically. Internet access may be required on first launch. A separate TEST checkout or existing Orca installation is not required. The executable is currently unsigned.

Settings are stored in `%LOCALAPPDATA%/LEMYO-U1/Data`. Updates and uninstall retain that folder. Printer accounts and connections still depend on the official connection service and the user's own credentials.

## Current limits

Filament information depends on what the U1 reports or what the user declares. Selecting a brand in Prepare does not rewrite a spool's RFID or automatically change the printer's screen. Profile matching does not imply support for reading another manufacturer's RFID format.

Toolhead pickups are lifetime machine counters, not a count of colour changes in the current job. Catalogue profiles still require appropriate material, nozzle and flow calibration; they are not certification of every filament and nozzle combination.

Last-use unloading is experimental and opt-in. Tool reassignment and the physical filament path matter. Physical testing under supervision remains necessary; this repository does not establish that all printer/material combinations have been validated.

## Sources and acknowledgements

Based on [Snapmaker Orca](https://github.com/Snapmaker/OrcaSlicer), with upstream OrcaSlicer, PrusaSlicer and other contributions. See [LICENSE.txt](LICENSE.txt), [upstream README](docs/UPSTREAM-README.md), source headers and bundled notices. These attributions remain part of the distribution. LEMYO U1 is an independent community project, not an official Snapmaker release.
