# Dissidia 012 PC

An unofficial native Windows port of *Dissidia 012 [duodecim] Final Fantasy* (PSP, North American version ULUS-10566). The game's code is recompiled to run natively on PC rather than inside an emulator, built on [PortableKit](https://github.com/TeamGDB/PortableKit).

> **Status: 1.0.2.** Story mode, the world map, battles, menus and movies play natively at full speed, with saves, high resolutions and frame rates up to your display's refresh rate. New in 1.0.2: a Training Mode for Quick Battle practice. Known limits are listed in each release's notes.

## Which release do I download?

From the [Releases page](https://github.com/synvdev/Dissidia012-Releases/releases), the latest release:

- `Dissidia012-PC-<version>-windows-x86_64.zip`: the launcher and everything it needs to build the game. **This is the one to download.**
- `Dissidia012-PC-<version>-source.zip`: the matching source code.
- `SHA256SUMS.txt`: checksums to verify the downloads. `release.json` is for the launcher's updater.

## What you need

- Windows 10 or 11, 64-bit.
- A processor from about 2017 or newer, for example an Intel Core i5-8250U or an AMD Ryzen 5 3500U. Entry-level processors such as Celeron may slow down in busy battles and can take up to an hour to install.
- Graphics with Vulkan support and a current driver: Intel HD, UHD or Iris graphics from 6th-generation Core (2015) or newer, AMD Radeon (including the graphics built into Ryzen processors) or NVIDIA GeForce. The Intel graphics of 4th- and 5th-generation Core processors have no Vulkan driver on Windows.
- About 3 GB of free disk space and 8 GB of memory or more.
- Your own copy of *Dissidia 012 [duodecim] Final Fantasy* for PSP (ULUS-10566), dumped from your own UMD as an ISO image.
- A controller (DualSense, Xbox, Switch Pro and others) or keyboard and mouse.

Nothing has to be installed on Windows: no Visual Studio, no Python, no admin rights.

On older laptops with Intel graphics (UHD 620 and similar), set **Resolution** to ×1 in the game's settings menu (Esc > Video) if battles stutter.

## Your game files

The game is **not included** and never will be. The launcher builds the game on your PC from your own disc image. Your ISO is only read: it is never changed, copied or uploaded.

## First-time setup

1. Extract the Windows zip where you want the game to live. A short path works best, for example `C:\Games\Dissidia012-PC`: the build fails if the path is very long. Folder names in any language work on Windows 11 and on Windows 10 version 1903 or later; on older Windows 10 the folder's name must use the letters of your Windows language. Everything stays inside the `Dissidia012-PC` folder.
2. Open `Dissidia012-PC.exe`. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**: the launcher is not code-signed. On Windows 11 with Smart App Control turned on, Windows may block the launcher or the game for the same reason; this release has not been tested with Smart App Control.
3. On the **Install** page, click **Choose ISO…** or drag your `.iso` onto the launcher window. The launcher checks that it is the right game.
4. Click **Install**. The game is built from your ISO on your PC, which takes about 5 to 20 minutes on most PCs and up to an hour on entry-level laptops. Leave the ISO where it is: the game reads it while you play.
5. Click **Play**. In the game, Esc (or L3 + R3 on a controller) opens the settings menu.

## Training

The launcher's **Training** button starts the game for practice on a copy of your data, so your own saves and settings are never touched. In a Quick Battle, open the in-game menu (Esc, or L3 + R3) > **Training** to set each fighter's HP, Bravery, EX and Assist, turn knock-outs off, choose the opponent's behaviour (Normal AI, Jump, or a second gamepad) and show overlays (input history, hit damage, gauges, Bravery Breaks).

## Saves

Saves are in `Dissidia012-PC\data\ms0\PSP\SAVEDATA` and settings in `Dissidia012-PC\data\settings.ini`. Back up the `data` folder to keep them; deleting the folder deletes them too. To bring a save from a PSP or PPSSPP: in-game menu > System > Import save.

## Updates

In the launcher: **Updates** > **Check for updates**. The update is downloaded from this page and verified; your saves, settings and built game are kept. If an update needs it, the launcher asks you to press Install again.

## Problems

Please open an issue here with the logs from the `logs` folder: `install.log` for install problems, `play_session.log` for problems in the game.

## Legal

This is a fan project. It is not affiliated with, endorsed by or sponsored by Square Enix or Sony. DISSIDIA and FINAL FANTASY are trademarks of Square Enix. The code in this repository is released under the MIT licence (see [LICENSE](LICENSE)); PortableKit is MIT licensed by its authors; the tools bundled in the release keep their own licences (the `LICENSES` folder in the zip). Please support the official releases.
