# Updating LEMYO U1

The existing **2.4.2 Beta 1** release was refreshed on 7 December 2026 with Windows build **2.4.2.6**. No Beta 2 release was created.

## Existing installations

Download the refreshed `LEMYO-U1-2.4.2-beta1-Windows-x64-Setup.exe` from the [release page](https://github.com/rmncld/LEMYO-U1/releases/tag/v2.4.2-lemyo-beta.1), save your projects, close LEMYO U1 and run Setup over the existing installation. Preferences and profiles remain in `%LOCALAPPDATA%/LEMYO-U1/Data`.

**This first upgrade must be installed manually.** Earlier builds checked Snapmaker's application update service, so they cannot display a LEMYO update notification retroactively.

## Following updates

Build 2.4.2.6 checks the LEMYO release feed at startup. Help / Check for updates checks the same feed manually. A higher Windows build revision prompts the user before downloading and opening Setup. The installer remains interactive; it does not silently replace a running slicer. Download integrity is checked against the feed's SHA-256. An unavailable feed does not prevent normal startup. Official preset updates remain separate.

The feed is [updates/windows.json](../updates/windows.json). Only publish a higher revision after its matching installer and corresponding sources have been uploaded and verified. Keep `version`, `url` and `sha256` in sync. The download URL must point to an executable in this repository's GitHub releases. Do not reuse a build revision for different application binaries.

## Corrections in this refresh

- Adapted multi-plate 3MF import accepts valid geometry with no plate assignment, while retaining its size and position until arrangement.
- Import optimisation groups pieces by their actual assigned filament set, keeps different groups on separate plates, and checks spacing and bed containment. Very small pieces stay on separate plates for inspection. Users can choose to retain the source plate layout instead.
- LEMYO's application update menu uses the LEMYO feed rather than offering an official installer that would replace the custom edition.

No printing operation is required to install or check an update. Last-use filament unloading remains experimental and opt-in. ZAA credits and upstream licences are unchanged.
