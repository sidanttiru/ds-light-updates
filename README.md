# DS Light for Windows

**Latest signed update · 6.0.0**

[Download DS Light Setup for Windows x64](https://raw.githubusercontent.com/sidanttiru/ds-light-updates/refs/heads/install/windows/DS-Light-Setup.exe) · [Verification, notices and engine sources](https://github.com/sidanttiru/ds-light-updates/tree/install)

For a first installation, run DS-Light-Setup.exe and choose **Install**.
Setup checks the signed release before creating your desktop shortcut.
The installer has no Windows Authenticode certificate. Windows may show an
unknown publisher warning. Use the official link above.

Already installed? Use the in-app updater.
Open the installed DS Light app and choose **Settings → Check for updates**.
When a newer version is available, choose **Prepare update**, then **Restart and install**.
No GitHub account is required.

For offline use, [download the signed update](https://raw.githubusercontent.com/sidanttiru/ds-light-updates/refs/tags/windows-v6.0.0/DS-Light.dsupdate)
and drop it onto the installed library. This file requires DS Light 1.1.1 or later
with the matching runtime. For an earlier release, use DS Light Setup.

The desktop app automatically installs and updates the optional 3DS engine
when **3DS CPU warm-up** is set to **Auto** or **On**. The signed player
verifies the 29.3 MiB download before installation. Use **Off** to disable it.
The [Azahar engine and corresponding source](https://github.com/sidanttiru/ds-light-updates/tree/azahar-e549c447ceb4a15f8cfe8141933163df17a0ca75c8ac4d898173e25d1bdf10e9)
are available under a separate tag. GitHub's Download ZIP option does not
install the emulator.

Choose **F7 → Wii U**, then **F6 → Install engine**. Add a playable WUA with **F8**.
The optional [ParaLLEl-GX2 r1 engine, source and notices](https://github.com/sidanttiru/ds-light-updates/tree/parallel-gx2-r1-01f3d298e36a4d1811d235b527418ff6e9613efd4cf687a72b3dd580d3ae57fc)
are published separately. First visits can pause while shaders compile.

Choose **F7 → Pokémon mini → Settings → Install** for .min cartridges.
The optional [PokeMini r1 engine, source and license](https://github.com/sidanttiru/ds-light-updates/tree/pokemini-bf3a7fd10cbc105ca3b195c6319ed267e530a737376f1b989f05e3c641d4dc74)
are distributed together on a separate tag.

Press **F7** and choose **Virtual Boy** for VB and VBOY cartridges.
Open **Settings** on that home to install the optional 173 KiB download.
The [Beetle VB engine, source and license](https://github.com/sidanttiru/ds-light-updates/tree/beetle-vb-cfa4432d0d8689c5ae9e8bde9eb6d6e431d63c983e61bf28c5a65c268bba5847)
are available under a separate tag.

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

## Supported systems and controls

On Windows x64, press **F7** in the library to switch systems. Included engines work offline after setup. Optional engines need a one-time install. GameCube and Wii share a single Dolphin installation across players. Removing it affects both systems and leaves saves in place.

| System | Windows x64 engine | Gameplay controls | Progress |
| --- | --- | --- | --- |
| Nintendo DS | melonDS DS, included | Keyboard or gamepad, mouse or mapped stylus | In-game saves, resume and slots |
| Nintendo DSi Home | DS and DSi-enhanced cards in **DS mode** with melonDS DS | Same controls as DS | Same game entries, saves and slots as DS |
| Nintendo 3DS | Azahar, included with optional CPU warm-up | Keyboard or gamepad, mouse or mapped stylus, supported motion sensors | In-game saves, resume and slots |
| Game Boy | SameBoy, included | Keyboard or gamepad | Cartridge saves and suspend |
| Game Boy Color | SameBoy, included | Keyboard or gamepad | Cartridge saves and suspend |
| Game Boy Advance | mGBA, included | Keyboard or gamepad, supported tilt and light controls | Cartridge saves and suspend |
| NES / Famicom | TetaNES, included | Keyboard or gamepads, up to two players | Cartridge saves and suspend |
| SNES / Super Famicom | Snes9x 1.63, included for personal, non-commercial use | Keyboard or gamepads, up to two players | Cartridge saves and suspend |
| Pokémon mini | PokeMini v0.60 r1, optional | Shake with a button or opt into controller motion | Per-player EEPROM and suspend |
| Virtual Boy | Beetle VB 1.31.0, optional | Independent left and right directional pads on one gamepad or keyboard | Cartridge saves and suspend |
| Nintendo 64 | RetroArch and Mupen64Plus-Next, optional | Keyboard or up to four gamepads | Cartridge saves and Controller Paks |
| Dreamcast | Flycast, optional | Keyboard or gamepad | Shared VMU A1 per player |
| GameCube | Dolphin, optional | Keyboard or up to four gamepads | Regional memory cards |
| Wii | Dolphin, optional | Keyboard, mouse, gamepad or compatible Wii Remote, up to two players | Wii disc saves |
| Wii U | [ParaLLEl-GX2 r1](https://github.com/sidanttiru/ds-light-updates/tree/parallel-gx2-r1-01f3d298e36a4d1811d235b527418ff6e9613efd4cf687a72b3dd580d3ae57fc), optional | TV and GamePad in one window, touch, gamepad and on-screen keyboard | Per-player in-game saves |
| Switch homebrew | Eden Qt 0.2.1, local Windows x64 copy with Vulkan | Keyboard or one standard DualSense, Handheld and Docked modes | Separate in-game saves per player and homebrew build |

**Switch Home** — Press **F7 → Switch**. Browse the shelf with Left and Right. Press Down for All Software, Controllers, Save Data, Settings and Add game. **F8** opens or closes All Software, **F9** changes the sort order and **Ctrl+F** searches. Press **F6** for Details. On DualSense press **□ (Square)** for the grid, **△ (Triangle)** for Details and **L3** (click the left stick) to search. Back clears a search or returns from the grid first. Your view and selection are saved separately for each player. The menu uses local covers or embedded icons when available.

**Switch homebrew** — Choose **Add game** on Switch Home or **Open game** in All games and select a trusted, extracted `.nro` with embedded application metadata. Open **Set up engine** and choose your local original Eden 0.2.1 Windows x64 ZIP or its `eden.exe`. DS Light verifies the file for this player. No engine is bundled or downloaded. Each player can import or remove a copy separately. A new supported engine version will require a new DS Light verification.

**Switch repair** — Use a Vulkan-capable graphics driver and Microsoft's [Visual C++ v14 x64 runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170). Close Eden and allow at least 54 MiB of free space on the player drive. If DS Light detects a changed engine, choose **Repair engine → Repair from file** and select the original ZIP or executable. DS Light verifies the replacement and keeps a damaged copy separately. Existing saves stay in place. If Windows cannot open the ZIP, select the original extracted `eden.exe`.

Open **Game profile** in Details to choose Handheld or Docked for the next launch. The mode is saved per game and player. Both modes start with Vulkan at native 1× and VSync on. A game chooses its own internal resolution and target frame rate. Changing the mode in Eden affects the current session.

After you close a game, **Game profile** compares the median guest startup time and peak memory use from up to five recent launches in each mode. Guest startup ends when the engine confirms the game is running. Memory includes the whole Eden process. Changing builds or display drivers starts a new comparison. **Reset measurements** clears both modes for this game and player. Your game, saves, preferred mode and play time stay in place.

Open **Controllers** on Switch Home or **Controls & shortcuts** in Details to check the exact buttons for this player. Connect one standard DualSense before starting. **Auto input** uses it as a Pro Controller when recognized. Otherwise the guide shows keyboard controls. Choose **Keyboard only** to use the pad just for the library. You can swap the face buttons, edit bindings and set the trigger point to 50% or 75%. Motion and vibration are off. Hardware support is experimental.

Choose **Play**, release all controls and dismiss the optional setup prompt in Eden if it appears. The library steps aside while Eden runs the game. Save inside the game before exiting. The status bar has volume and display controls for this session.

- With default DualSense bindings, click the **touchpad** to pause. While paused, hold **Create + L1**, then press **△** for louder, **×** for quieter, **□** to mute, **○** for fullscreen, **R1** to change display mode or **Options** to exit. Release the buttons before clicking the touchpad to resume. The controller exit shortcut closes Eden directly. For a two-step exit use the keyboard sequence below.
- On the keyboard use **F4** to pause, **=** or **−** for volume, **Ctrl+M** to mute, **F11** for fullscreen, **F10** to change display mode. To leave, save in the game, press **F5** and confirm Stop. Wait for Eden’s library, then use **Ctrl+Q** or close the window. Eden occasionally reported an error on exit in testing, including once after Stop. If that happens, reopen the game and check your last in-game save. **C**, **X**, **V**, **Z** act as A, B, X, Y by default. Use **WASD** and **IJKL** for the sticks.

Use **Locate file** to reconnect a moved copy. A different build gets separate progress. Use **Back up saves** while the game is closed. A restored player needs a new local engine import. Save states, encrypted or retail packages, updates, add-ons and online play are unavailable for Switch. The original test homebrew passed on Windows with a GeForce RTX 3060. Compatibility varies by title and GPU.

**Wii U** — Choose **F7 → Wii U**, press **F6** and select **Install engine**. Use **F8** to add a ready-to-play WUA. WUD and WUX discs can be added in place, but some need additional data and may not launch. Originals stay unchanged. If a drive is disconnected, reconnect it or choose **Locate** and select the original file. DS Light verifies the copy before you can press **Play**. In supported games, type on the physical keyboard and press **Enter**, or use the D-pad and **×** to enter characters and **Options** to finish. Press the DualSense touchpad to pause. Save in the game before returning to the library. New shaders can cause brief pauses, especially on the first visit. Tested on a GeForce RTX 3060.

**Pokémon mini** — Open **F7 → Pokémon mini → Settings → Install**, then add an extracted `.min` cartridge. Tap **L1** or **Q** to shake. Screen shake and controller rumble have separate switches.

**Virtual Boy** — Press **F7 → Virtual Boy**, open **Settings** and choose **Install**. Single view uses grayscale and works on a standard screen. Switch to side by side or red/cyan in the same menu or while paused.

**Home theme** — Choose **Settings → Appearance & access → Home theme → Dark** for all Windows console homes. Wii also has a **Home theme** button in **Wii settings**. Both controls change the same setting for this player. Dreamcast has a separate override. Choose **Follow home** there to use the shared theme.

**DSi Home** — Use the software strip to browse your DS library. Native DSi mode, DSi-only cards and DSiWare are unavailable in this release. No DSi system files are needed to play in DS mode.

**Dreamcast archives** — Select a ZIP or 7z with **Add disc**. DS Light extracts the game beside the archive, shows progress and keeps the original. To choose a destination each time, open **Dreamcast → Settings → Extract archives**.

**Apple Silicon preview 3.2.2** requires macOS 14 or later. It includes melonDS DS for Nintendo DS and Azahar with Metal graphics for Nintendo 3DS. Both support keyboard, gamepad, a mouse or trackpad for touch, in-game saves and session resume. Use **Help → Controls** for shortcuts. Replace the app manually to update. The other systems above are Windows-only.

Bring compatible games of your own. Save in-game before switching engines or versions. Game compatibility, rumble, motion, physical controllers and audio output depend on the game and hardware. Automated tests use diagnostic games and simulated controllers. They do not certify every title or device.

### Windows performance and limits

We tested on one Windows 11 PC with a Ryzen 7 5800 and a GeForce RTX 3060. These are measurements from hidden windows with silent output. Results vary by game, driver and hardware.

| Test | What we measured | What to expect |
| --- | --- | --- |
| Browsing | With 1,000 games, 95% of grid moves took at most 3.1 ms in three dedicated runs, down from 15.4–15.7 ms in 5.9.0. With 1,160 games across 17 homes, 95% of repeat home changes took at most 16.5 ms. | The grid took up to 3.4 ms at the same percentile when paced at 60 Hz. Home changes took up to 17.6 ms at the 95th percentile with other work running. Controller and monitor latency come on top of these times. |
| Menu music | With the visualizer off, we saw no redraws over 34 one-minute visits. Peak use stayed below 0.37% of one logical CPU. | Turn off the visualizer for the lowest idle cost. |
| DS and 3DS | A DS and a 3DS test each averaged 59.82 fps over 10 minutes, with no unfilled audio requests on this build. | Heavy background work, new shaders and fast-forward can still cause slowdowns or audio gaps. |
| Wii U | One game paused for about 4 seconds on first shader compilation. Its early peak fell to 0.12–0.17 seconds on repeat visits. | Initial loads can hitch. Short audio interruptions can still occur later. |
| Switch homebrew | Original 30 and 60 fps graphics tests in both modes ran within 0.02% of standalone Eden on repeat visits. The first draw took 0.26–0.32 seconds. A separate 10-minute audio comparison found no gaps. | Requires a verified local engine and Vulkan at 1×. Eden used over 4 GiB of RAM in these tests and logged graphics warnings. Retail games are unsupported. |

We did not test integrated graphics, physical audio output or a physical controller for this release. Automated controls use simulated input. Physical DualSense support for Switch remains experimental.
