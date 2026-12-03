# Windows build and distribution

Base: Snapmaker Orca 2.4.2, commit `e8f1aa06d6881c87083fcb79c674479dae22b6a7`. Profiles reference: `655b5b7f1711d1aa64d5fd00e061ba76514b0e4c`.

Use the existing Windows build instructions and scripts in the source tree. The native application uses C++17, CMake and Visual Studio. The build target is `Snapmaker_Orca_app_gui`; internal binary names are retained for service compatibility. The visible application name is LEMYO U1.

ZAA provenance and integration are described in [ZAA.md](ZAA.md). Original licences and source headers must remain in source and binary distributions.

The installer is built with `scripts/build_lemyo_installer.py` and Inno Setup 7.1.1 from a clean application payload. The builder requires Python with Pillow and the Windows .NET Framework C# compiler. See its `--help` for payload, compiler, staging, output and version arguments. Choose a new staging directory for each build.

Official Windows components are pinned to Snapmaker Orca 2.4.2 portable. SHA-256: `a688de4c12daa38c53f3d9715853c5a4cf9b686db93a984fc877855f895cfe25`. Missing components are retrieved by the launcher; no developer TEST directory is required. Do not distribute account data, cached connections, private logs, printer credentials or local build folders.

Release assets are distributed separately from this source repository. Corresponding application sources and dependency sources accompany the binary package. Preferences live outside the installed application directory and are retained across updates and uninstall.
