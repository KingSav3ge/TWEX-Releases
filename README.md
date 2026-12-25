# TWEX downloads

**Total War Extended: Engine & Mod Building Tool** (TWEX) is a free Windows tool for making and fixing mods for
*Medieval II: Total War*, *Rome: Total War* and *Total War: Rome Remastered*, and for the **M2EX** and **REX** engine upgrades.

The current version is **3.0.0**.

This page holds only the downloads. TWEX's source isn't here.

## Install

1. Open the [latest release](https://github.com/KingSav3ge/TWEX-Releases/releases/latest).
2. Download `TWEX-3.0.0-Setup.exe` and run it. It needs no Python and no administrator rights. It's about 1.2 GB, because the map data of the whole world is inside.
3. TWEX is now in the Start menu. Open it, choose your game, and pick your mod folder, the one with `data` inside it.

You need only one of the two downloads, not both. If you'd rather not install anything, download `TWEX-3.0.0-Portable.zip` instead, unzip it anywhere and double-click `TWEX.exe`.

**Windows may warn you first.** TWEX isn't signed, so SmartScreen may stop it: choose **More info**, then **Run anyway**.

**To check your download**, open PowerShell in its folder and compare the result with the line in `SHA256SUMS.txt`:

    Get-FileHash .\TWEX-3.0.0-Setup.exe

To remove TWEX, uninstall it from Windows' settings. Your mods and TWEX's settings stay.

## Before you use it on a mod

TWEX has passed its own tests, but much of it hasn't been tried in the running games yet, and nothing in Rome Remastered has. The release's text
says what was tried. TWEX backs up files before it changes them, and you can undo a
save from the **History** page. Keep your own copy of your mod as well.

## Licence

TWEX is free to use, and the mods you make with it are yours. You may share the installer or the zip unchanged and free of charge. The terms are
in [LICENSE.md](LICENSE.md). The credits (`NOTICE.md`) and the licences of the libraries TWEX uses are installed with it.

TWEX is unofficial fan work. It isn't connected with Creative Assembly, SEGA or Feral Interactive.
