# DS Light 4.5.0 for Windows x64

[Download DS Light Setup](https://raw.githubusercontent.com/sidanttiru/ds-light-updates/refs/heads/install/windows/DS-Light-Setup.exe)

Run DS-Light-Setup.exe, choose **Install**, then open DS Light from the desktop.
Setup works offline and installs only for your Windows account. Choose **Open game**
or **Add folder** to use your own games. Games and console data are not included.
Use **Settings → Check for updates** for future versions.

## Verification

Use the official download link above. The installer checks all 15 runtime files
against the signed Windows release before running the installation helper.
Windows may display an unknown publisher warning because the project does not have
an Authenticode certificate. The [detached publisher signature](windows/DS-Light-Setup.exe.sig)
covers the complete EXE using RSA-PSS with SHA-256 and the same DS Light publisher
key trusted by existing installations.

To compare the download with this release, run the following command from the
download folder in PowerShell and check that both hashes match.

    Get-FileHash -Algorithm SHA256 -LiteralPath .\DS-Light-Setup.exe

    4f088cb71665ed33002a5ae4b56b67604b8d69a05afd0cb45c468c1bcc3beb36

## Third-party software

The installer includes the unmodified Azahar 2127.1 and melonDS DS 1.4.0
libretro engines. Download the corresponding [Azahar source](sources/Azahar-2127.1.tar.gz)
and [melonDS DS source](sources/melonDS-DS-1.4.0.tar.gz). The [revision lists and build
notes](sources) describe those upstream builds. The build notes were prepared for
the first starter using these same two binaries. [Components, binary hashes and
license notices](licenses/COMPONENTS.md) include a separate link for the optional
3DS engine and its corresponding source.

Dreamcast is optional. In **Dreamcast → Settings**, choose **Download** to get
the separate [Flycast application](https://github.com/flyinghead/flycast/releases/tag/v2.7)
directly from its publisher. The installed player will keep it up to date
with approved versions until you remove it.
