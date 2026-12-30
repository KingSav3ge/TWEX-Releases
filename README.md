# TWEX downloads

**Total War Extended: Engine & Mod Building Tool** (TWEX) is a free tool for Windows and Linux for making and fixing mods for
*Medieval II: Total War*, *Rome: Total War* and *Total War: Rome Remastered*, and for the **M2EX** and **REX** engine upgrades.
It also opens and changes the packs of the Total War games since *Empire*, and the units, campaigns, texts, pictures and region maps of the first *Shogun* and the first *Medieval*.

The current version is **4.0.0**.

This page holds only the downloads. TWEX's source isn't here.

## Install

1. Open the [latest release](https://github.com/KingSav3ge/TWEX-Releases/releases/latest).
2. Download `TWEX-4.0.0-Setup.exe` and run it. It asks for TWEX's language first, and needs no Python and no administrator rights. It's about 1.3 GB, because the map data of the whole world is inside.
3. TWEX is now in the Start menu. Open it, choose your game, and pick your mod folder, the one with `data` inside it.

If you have an older TWEX, run the new Setup over it. Your mods and settings stay.

If you use the portable copy of 3.0.0, install the new version with Setup and delete the old folder. There is no portable copy any more.

**Windows may warn you first.** TWEX isn't signed, so SmartScreen may stop it: choose **More info**, then **Run anyway**.

**To check your download**, open PowerShell in its folder and compare the result with the line in `SHA256SUMS.txt`:

    Get-FileHash .\TWEX-4.0.0-Setup.exe

To remove TWEX, uninstall it from Windows' settings. Your mods and TWEX's settings stay.

## On Linux

The Linux Setup of 4.0.0 follows after the Windows one. Until then, take the one of [version 3.0.0](https://github.com/KingSav3ge/TWEX-Releases/releases/tag/v3.0.0).
It's about 1.3 GB and needs no Python and no root.

Run `sh TWEX-3.0.0-Linux-Setup.run`. TWEX goes in `~/.local/share/TWEX` and in your menu, and `uninstall-twex` in that folder takes it out again.

You need a 64-bit Linux with glibc 2.35 or newer, such as Ubuntu 22.04, Debian 12, Fedora 36 or Linux Mint 21, or anything newer. Setup tells you if yours is older.

The games, IWTE, the map program and Med2 Save Parser are Windows programs, so TWEX starts them through Wine or Steam's Proton. In Steam, set the game to use Proton so that it installs the Windows game. `twex-cli linux` shows which one TWEX found. Installing, opening, the command line and the MCP server have been tried on Linux, but no game has been run under Wine or Proton yet.

**To check your download**, run this in its folder and compare the result with the line in `SHA256SUMS.txt`:

    sha256sum TWEX-3.0.0-Linux-Setup.run

## Before you use it on a mod

TWEX has passed its own tests, but much of it hasn't been tried in the running games yet. The release's text
says what was tried. TWEX backs up files before it changes them, and you can undo a
save from the **History** page. Keep your own copy of your mod as well.

## Licence

TWEX is free to use, and the mods you make with it are yours. You may share the installer unchanged and free of charge. The terms are
in [LICENSE.md](LICENSE.md). The credits (`NOTICE.md`) and the licences of the libraries TWEX uses are installed with it.

TWEX is unofficial fan work. It isn't connected with Creative Assembly, SEGA or Feral Interactive.
