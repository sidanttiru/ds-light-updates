# DS Light for Apple Silicon

[Download DS Light 3.2.2 preview](https://raw.githubusercontent.com/sidanttiru/ds-light-updates/refs/tags/macos-arm64-v3.2.2/DS-Light.dmg) · [Windows installer](https://github.com/sidanttiru/ds-light-updates/tree/install)

Requires an Apple Silicon Mac running macOS 14 Sonoma or later. DS and 3DS engines are included. Bring your own compatible games. No games, firmware or keys are included.

## Smoother 3DS gameplay

Version 3.2.2 uses the Apple GPU through Metal for 3DS graphics and adapts audio to late frames. It also corrects a small timing difference between the 3DS display and sound. Both engines are unchanged from the first preview.

Already on 3.2.1? Use **DS Light → Check for Updates**, download the verified image, quit DS Light and replace the app in Applications. Open your game and press **Esc**. The pause panel should say **Metal**. The default under **Settings → 3DS graphics** is **Automatic (Metal)**. Use **Software** if a title displays incorrectly. Software mode can be slow in 3D scenes.

## Install

Open the disk image, drag **DS Light** into **Applications**, eject the disk image and open DS Light from Applications. The app has an ad-hoc Mac code signature. It has no Apple Developer ID signature or Apple notarization. macOS may block first launch. Read [Apple’s guidance](https://support.apple.com/en-us/102445) and proceed only if you trust the download. Keep system protections enabled.

The DS Light publisher signed the disk image ([signature](DS-Light.dmg.sig)) and [update manifest](updates/macos-arm64.json) with RSA-PSS and SHA-256. The Mac app has the publisher key built in. The SHA-256 of the disk image is `90d924d67d7d296b68036427473b68a6b24187f94e88aeee0c7dd2701f2b352e`.

## Play

- Choose **File → Open Game** (⌘O) or **Add Folder**. The library accepts extracted .nds, .3ds, .cci, .cxi and .3dsx files. Compatibility depends on the game. Use supported, unencrypted images.
- Double-click a cartridge or press Return. F6 opens Details. On DualSense use ✕ to play, □ for Details, △ for favorites and ○ to go back.
- Click or drag on the lower screen. On DualSense use the right stick and R2 for the stylus. Hold L3 as well for 3DS. **Help → Controls** lists keyboard and controller shortcuts.
- Esc pauses, F2 changes layout, F3 swaps screens, F4 mutes audio and ⌘W saves the session and returns to the library. Save in-game regularly. Use **Boot game** if Resume is unavailable or fails.
- **DS Light → Settings** controls game volume, menu music, MP3 import, artwork, smoothing and theme. Optional artwork is on by default for supported titles. jsDelivr receives requests for fixed artwork and sees your IP address. Game files and saves stay local.

## Updates and saves

Use **DS Light → Check for Updates**. The app verifies the signed manifest and downloaded image. Quit, open the verified download and drag the new app into Applications to replace the old copy. Save data lives separately under `~/Library/Application Support/DS Light`. Use **DS Light → Open Save Folder** to find it and back up that folder with the app closed. A different engine can require booting from an in-game save.

Both displays run at their original resolution. GPU initialization can fall back to software. DS and 3DS homebrew passed automated testing on an Apple Silicon runner. Commercial game speed, physical controller behavior and audible speaker output still need device testing. Windows profiles and enhanced graphics settings are separate.

[Engine sources and build notes](Engine%20sources) · [Licenses](licenses)