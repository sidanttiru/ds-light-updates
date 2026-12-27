# Snes9x 1.63 for Windows x64

DS Light already includes this engine. No manual installation is needed.
For personal, non-commercial use. See [LICENSE](LICENSE) and the
[NTSC filter license](snes_ntsc-license.txt).

Rebuild from the unmodified [upstream archive](https://github.com/snes9xgit/snes9x/tree/921f9f7b83660eb44ad263022a57a4a029057c37)
included here. Use PowerShell 7 with the bin folder from
[LLVM-MinGW 20261202](https://github.com/mstorsjo/llvm-mingw/releases/tag/20261202)
(UCRT, Windows x86_64) first on PATH in a fresh directory.

    tar -xzf snes9x-1.63.tar.gz
    Set-Location snes9x-921f9f7b83660eb44ad263022a57a4a029057c37
    mingw32-make -C libretro -s -B -j4 platform=win 'GIT_VERSION=" unknown"' CC=clang CXX=clang++ LTO= 'SHARED=-shared -static -s -Wl,--no-insert-timestamp'
    Get-FileHash libretro/snes9x_libretro.dll

## SHA-256

- snes9x-1.63.tar.gz — 5f628a4b4b915fc314cf7918570cc70a27c71e3f00ad66c8554084b84fe73fc4
- snes9x_libretro.dll — 5db4c5b541f2de50e46ddfae2bb6f33ddfd761f7b62936964d1d57ec301530e7
