# TWEX downloads

**Total War Extended: Engine & Mod Building Tool** (TWEX) is a free Windows tool for making and fixing mods for
*Medieval II: Total War* and *Rome: Total War* on the **M2EX** and **REX** engine upgrades.

This page holds only the installer. TWEX's source isn't here.

## Install

1. Open the [latest release](https://github.com/KingSav3ge/TWEX-Releases/releases/latest).
2. Download `TWEX-VERSION-Setup.exe` and run it. It needs no Python and no administrator rights.
3. TWEX is now in the Start menu. Open it and pick your mod folder, the one with `data` inside it.

If you'd rather not install anything, download `TWEX-VERSION-Portable.zip`, unzip it anywhere and double-click `TWEX.exe`.

**Windows may warn you first.** TWEX isn't signed, so SmartScreen may stop it: choose **More info**, then **Run anyway**.

**To check your download**, open PowerShell in its folder and compare the result with the line in `SHA256SUMS.txt`:

    Get-FileHash .\TWEX-VERSION-Setup.exe

To remove TWEX, uninstall it from Windows' settings. Your mods and TWEX's settings stay.

## Before you use it on a mod

Most of TWEX has passed its own tests but hasn't been tried in the running games yet. It backs up files before it changes them, and you can undo a
save from the **History** page. Keep your own copy of your mod as well.

## Licence

TWEX is free to use, and the mods you make with it are yours. You may share the installer or the zip unchanged and free of charge. The terms are
in [LICENSE.md](LICENSE.md). The credits (`NOTICE.md`) and the licences of the libraries TWEX uses are installed with it.

TWEX is unofficial fan work. It isn't connected with Creative Assembly, SEGA or Feral Interactive.
