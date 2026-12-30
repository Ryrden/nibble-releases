<div align="center">

<img src="images/cover.png" width="900" alt="DiskLens: see what filled your disk" />

# DiskLens: see what filled your disk on Windows

**Shows which app or game took your space and when, and cleans what is safe to clean. For Windows 10 and 11.**

### [⬇ Download DiskLens for Windows](https://github.com/Ryrden/disklens-releases/releases/latest/download/DiskLens-win-x64.zip)

[Install](#install) · [Privacy](#privacy) · [FAQ](#faq) · [Português](README.pt-BR.md)

<img src="images/what-filled-it.png" width="900" alt="DiskLens showing how much space each game and app took on each day" />

<sub>The real window in demo mode. This disk is invented.</sub>

</div>

## What you get

- **What filled it, and when.** See which games and apps grew, day by day. It works from the first scan.
- **A map of your disk.** Every folder is a box: the bigger the box, the more space it takes.
- **Clean up without fear.** Only caches and leftovers that apps make again. You see the list first, and it goes to the Recycle Bin.
- **One scan a day.** Next to the clock, it keeps the history up to date and tells you when a lot of space is gone.
- **Updates in one click.** Your history and settings stay as they are.

<img src="images/clean-up.png" width="900" alt="The clean up page of DiskLens, with temporary files, shader caches and browser caches" />

## Install

1. **[Download DiskLens](https://github.com/Ryrden/disklens-releases/releases/latest/download/DiskLens-win-x64.zip)** (about 70 MB) and unzip it anywhere. There is no installer.
2. Open `DiskLens.exe`. It doesn't ask for administrator rights.

You need Windows 10 or 11, 64-bit.

> [!NOTE]
> DiskLens is not digitally signed yet, so Windows may show "Windows protected your PC". If you downloaded it from this page,
> click **More info** and then **Run anyway**. To check the file first, compare it with `SHA256SUMS.txt` in the
> [release](https://github.com/Ryrden/disklens-releases/releases/latest):
>
> ```powershell
> Get-FileHash DiskLens-win-x64.zip
> ```

## Privacy

DiskLens reads the names, sizes and dates of your files, never what is inside them. All of it stays on your PC. It goes online
only to ask GitHub if there is a new version, and you can turn that off.

## FAQ

### What does it delete?

Nothing until you press the button. Then only what you ticked: temporary files untouched for 2 days, shader caches, browser and app
caches, crash reports and package caches. Never documents, saved games, passwords or the registry.

### I cleaned up and the free space is the same. Why?

What you clean goes to the Recycle Bin. The space is free once you empty it.

### How does it know the past on the first scan?

From the dates of the files that are still on the disk, so those days are an estimate. From then on it compares one scan with the next.

### How do I uninstall it?

Turn off **Start with Windows** in Settings, exit DiskLens from its icon next to the clock and delete `DiskLens.exe`. The history is
in `%APPDATA%\DiskLens`.

## Found a problem?

[Open an issue](https://github.com/Ryrden/disklens-releases/issues/new). Issues are public, so leave personal data and folder names out.
