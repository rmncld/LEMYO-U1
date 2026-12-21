# Updating LEMYO U1

Current Windows build: **2.4.2.8**, 21 December 2026. This is revision 8 of **2.4.2 Beta 1**; no Beta 2 was created.

[Download revision 8 and matching application sources](https://github.com/rmncld/LEMYO-U1/releases/tag/v2.4.2-lemyo-beta.1-r8).

## Existing installations

Save your projects and close LEMYO U1 before running the new Setup over the existing installation. Preferences, profiles, RFID inventory and accounting journal remain in `%LOCALAPPDATA%/LEMYO-U1/Data`.

Build 2.4.2.6 and later LEMYO launchers check the LEMYO release feed at startup. **Help / Check for updates** starts the same check manually. A higher Windows build revision prompts before downloading and opening Setup, checks its SHA-256, and preserves preferences. Setup is interactive; it does not silently replace a running slicer. An unavailable feed does not prevent normal startup. Official preset updates are separate.

**Earlier editions need one manual upgrade.** They checked Snapmaker's feed and cannot receive a LEMYO notification retroactively. Open the LEMYO U1 shortcut (START-LEMYO.exe) for the startup check; directly opening Application/snapmaker-orca.exe bypasses that launcher check.

## Release integrity

The feed is [updates/windows.json](../updates/windows.json). It is advanced only after the referenced installer is published. Download URLs are restricted to this repository's GitHub release assets, and the installer must match the published SHA-256.

Revision 8 includes the matching application source ZIP. Dependency source contents are unchanged from the previous release; their existing archive remains linked from the revision 8 release notes and its hash is listed in SHA256SUMS.txt. The Windows executable is unsigned.

## Filament accounting after updating

Existing remaining-mass entries are retained. Historical jobs from before initial accounting setup are not charged retroactively to the spools currently installed. Keep LEMYO running for checkpoints; interrupted jobs with missing or uncertain tracking show **Check estimate**. See [filament accounting](FILAMENT-ACCOUNTING.md).

## Repeated update offer from an older shortcut

The installer refresh repairs existing LEMYO launcher shortcuts on the desktop and in the Start menu even when creating a new desktop shortcut is unchecked. This was verified with a shortcut targeting 2.4.2.6 and a broken versioned shortcut. Two subsequent Desktop launches opened 2.4.2.7 without another update offer; six saved spool records and their recorded masses were retained. No print was started.

Revision 8 advances the application to **2.4.2.8**. Installed 2.4.2.7 users can now receive the Color Mixing update. The shortcut repair remains included; a correctly installed 2.4.2.8 launcher does not offer the same version again. Deliberately launching a separate old portable executable can still detect a newer version; use the repaired LEMYO shortcut.

## Color Mixing in revision 8

Manual percentage editing, expanded compatible suggestions and estimated mixed-colour preview are included. Actual tool commands were checked in an exported 21-layer project. Short mixtures round whole-layer shares; the preview is not a measured colour prediction. See [the controls and verification](COLOR-MIXING.md).
