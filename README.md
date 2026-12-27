# DS Light for Windows

**Latest signed update · 4.9.0**

[Download DS Light Setup for Windows x64](https://raw.githubusercontent.com/sidanttiru/ds-light-updates/refs/heads/install/windows/DS-Light-Setup.exe) · [Verification, notices and engine sources](https://github.com/sidanttiru/ds-light-updates/tree/install)

For a first installation, run DS-Light-Setup.exe and choose **Install**.
Setup checks the signed release before creating your desktop shortcut.
The installer has no Windows Authenticode certificate. Windows may show an
unknown publisher warning. Use the official link above.

Already installed? Use the in-app updater.
Open the installed DS Light app and choose **Settings → Check for updates**.
When a newer version is available, choose **Prepare update**, then **Restart and install**.
No GitHub account is required.

For offline use, [download the signed update](https://raw.githubusercontent.com/sidanttiru/ds-light-updates/refs/tags/windows-v4.9.0/DS-Light.dsupdate)
and drop it onto the installed library. This file requires DS Light 1.1.1 or later
with the matching runtime. For an earlier release, use DS Light Setup.

The desktop app automatically installs and updates the optional 3DS engine
when **3DS CPU warm-up** is set to **Auto** or **On**. The signed player
verifies the 29.3 MiB download before installation. Use **Off** to disable it.
The [Azahar engine and corresponding source](https://github.com/sidanttiru/ds-light-updates/tree/azahar-ef22f47d91ab1dd8be2e6b3a740aeff1c091e2d9d36c886f9a3d5791c16cf89e)
are available under a separate tag. GitHub's Download ZIP option does not
install the emulator.

Press **F7** and choose **Nintendo 64** to add Z64, V64 or N64 cartridges.
Open **F9 → Engine** on that home to install the optional, separate
[RetroArch 1.22.2 and Mupen64Plus-Next runtime](https://buildbot.libretro.com/stable/1.22.2/windows/x86_64/).
The two official archives total 432 MB. Games and firmware are not included.

Press **F7** and choose **SNES / Super Famicom** for supported SFC and SMC cartridges.
The included [Snes9x 1.63 engine, source and notices](https://github.com/sidanttiru/ds-light-updates/tree/snes9x-5db4c5b541f2de50e46ddfae2bb6f33ddfd761f7b62936964d1d57ec301530e7)
are for personal, non-commercial use. The engine updates with DS Light.

Press **F7** and choose **NES / Famicom** to play supported iNES and NES 2.0 cartridges.
The built-in engine updates with the Windows player. Use **F9** for local multiplayer and video settings.

Dreamcast uses a separate [Flycast application](https://github.com/flyinghead/flycast/releases/tag/v2.7).
Choose **Dreamcast → Settings → Download** to get it directly from Flycast.
DS Light checks approved versions automatically after setup. Removing Flycast stops these checks.

Press **F7** and choose **GameCube → Options** or **Wii → Wii settings** to install Dolphin.
The signed player checks the [Dolphin 2612 Windows release](https://dolphin-emu.org/download/release/2612/)
before launching it with separate settings and saves for each system. Removing it affects both systems and stops automatic maintenance.
Windows must support 7z extraction and have the Visual C++ v14 x64 runtime.
