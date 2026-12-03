# Dissidia 012 PC

An unofficial native Windows port of *Dissidia 012 [duodecim] Final Fantasy* (PSP, North American version ULUS-10566). The game's code is recompiled to run natively on PC rather than inside an emulator, built on [PortableKit](https://github.com/TeamGDB/PortableKit).

> **Status: 1.0.0.** Story mode, the world map, battles, menus and movies play natively at full speed, with saves, high resolutions and frame rates up to your display's refresh rate. Known limits are listed in each release's notes.

## Which release do I download?

From the [Releases page](https://github.com/synvdev/Dissidia012-Releases/releases), the latest release:

- `Dissidia012-PC-<version>-windows-x86_64.zip`: the launcher and everything it needs to build the game. **This is the one to download.**
- `Dissidia012-PC-<version>-source.zip`: the matching source code.
- `SHA256SUMS.txt`: checksums to verify the downloads. `release.json` is for the launcher's updater.

## What you need

- Windows 10 or 11, 64-bit.
- A graphics card with Vulkan support (any recent graphics driver has it).
- About 3 GB of free disk space and 8 GB of memory or more.
- Your own copy of *Dissidia 012 [duodecim] Final Fantasy* for PSP (ULUS-10566), dumped from your own UMD as an ISO image.
- A controller (DualSense, Xbox, Switch Pro and others) or keyboard and mouse.

Nothing has to be installed on Windows: no Visual Studio, no Python, no admin rights.

## Your game files

The game is **not included** and never will be. The launcher builds the game on your PC from your own disc image. Your ISO is only read: it is never changed, copied or uploaded.

## First-time setup

1. Extract the Windows zip where you want the game to live. A short path works best, for example `C:\Games\Dissidia012-PC`: the build fails if the path is very long, and the folder's name must use the letters of your Windows language. Everything stays inside the `Dissidia012-PC` folder.
2. Open `Dissidia012-PC.exe`. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**: the launcher is not code-signed. On Windows 11 with Smart App Control turned on, Windows may block the launcher or the game for the same reason; this release has not been tested with Smart App Control.
3. On the **Install** page, click **Choose ISO…** or drag your `.iso` onto the launcher window. The launcher checks that it is the right game.
4. Click **Install**. The game is built from your ISO on your PC, which takes about 5 to 20 minutes depending on the PC. Leave the ISO where it is: the game reads it while you play.
5. Click **Play**. In the game, Esc (or L3 + R3 on a controller) opens the settings menu.

## Saves

Saves are in `Dissidia012-PC\data\ms0\PSP\SAVEDATA` and settings in `Dissidia012-PC\data\settings.ini`. Back up the `data` folder to keep them; deleting the folder deletes them too. To bring a save from a PSP or PPSSPP: in-game menu > System > Import save.

## Updates

In the launcher: **Updates** > **Check for updates**. The update is downloaded from this page and verified; your saves, settings and built game are kept. If an update needs it, the launcher asks you to press Install again.

## Problems

Please open an issue here with the logs from the `logs` folder: `install.log` for install problems, `play_session.log` for problems in the game.

## Legal

This is a fan project. It is not affiliated with, endorsed by or sponsored by Square Enix or Sony. DISSIDIA and FINAL FANTASY are trademarks of Square Enix. The code in this repository is released under the MIT licence (see [LICENSE](LICENSE)); PortableKit is MIT licensed by its authors; the tools bundled in the release keep their own licences (the `LICENSES` folder in the zip). Please support the official releases.
