# LEMYO U1 — 2.4.2 beta 1

- Based on official Snapmaker Orca 2.4.2, retaining the upstream credits and licences.
- Integrated U1 dashboard with toolhead/spool visuals, printer-reported nozzle data, native controls, job details, file selection and preferences.
- Sequential multi-filament load/unload selection and printer-state tracking.
- Z contouring (ZAA) ported from OrcaSlicer with U1 path segmentation, preview and re-slicing adaptations; controlled export comparison documented.
- Experimental opt-in unloading after the last use of selected filaments, following tool assignments.
- Filament catalogue and profile matching improvements, without firmware or RFID format changes.
- LEMYO U1 window branding, icon and welcome presentation.
- Dedicated installer, shortcuts, automatic retrieval of missing official components and preference-preserving updates/uninstall.
- Installer resource copying corrected to retain internal web data and guide assets; existing managed installation folders handled during updates.

No physical-print quality certification is claimed. See the README for limits and the ZAA evidence page for measured export results.

## Revision 7 — 14 December 2026 (Windows 2.4.2.7)

- Dedicated Calibration and Filament Manager tabs after Project.
- Persistent RFID inventory, editable nominal/remaining mass and recognised-spool indicators.
- Estimated consumption accounting, including saved per-colour G-code checkpoints for interrupted multicolour jobs.
- Persistent printer/job identities and applied deductions prevent double charging after restart; incomplete tracking is marked for verification.
- G-code reads currently need the printer local network, including for a Cloud session, and support files up to 64 MiB. No physical remaining-weight measurement is claimed.
- Validation: 92 web tests, 44 native cases passed with 11 fixture-dependent skips, and 19 assertions in the two targeted consumption/Tsuki cases. No physical print or calibration was launched.
- Installer revision 2.4.2.7 preserves preferences, profiles and the accounting journal. Upstream and ZAA credits remain unchanged.
