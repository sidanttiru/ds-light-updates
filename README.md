# PokeMini v0.60 r1 for Windows x64

An optional standalone Libretro core for Pokémon mini, derived from
[JustBurn and Libretro contributors' PokeMini](https://github.com/libretro/PokeMini/tree/132111b76343559860532a1ccc094f93f1ed5650).
See [COPYING](COPYING) for GPL version 3 and the source archive for credits and individual file licenses.

- [Windows DLL in ZIP format](pokemini_libretro.dll.zip)
- [Complete modified source, included free BIOS, notices and build script](PokeMini-0.60-r1-source.tar.gz)

In DS Light, open **F7 → Pokémon mini → Settings → Install**.
For offline installation, select **Import file** and choose the ZIP or extracted DLL.

## Changes in r1

Modified by the DS Light project on 2026-12-27. This build exposes 8 KiB EEPROM
as Libretro save RAM, makes simulated power-off and clock sync callable by the
frontend, uses the included free BIOS, rejects invalid ROM sizes and leaves
save storage to the frontend. Changes are in `libretro/libretro.c`.
The added `Build.ps1` is only for building this standalone engine.

## Build the DLL

Extract the source archive into a new directory on Windows. Put the bin directory
of LLVM-MinGW 20261202 x86_64 UCRT on PATH. In PowerShell 7, run
`./Build.ps1` from the extracted directory. The build reads the sources listed in
`build/Makefile.common` and writes `pokemini_libretro.dll`. No ROM is required.

| File | SHA-256 |
| --- | --- |
| ZIP | `bf3a7fd10cbc105ca3b195c6319ed267e530a737376f1b989f05e3c641d4dc74` |
| DLL | `508e3c2d2026e4680c6e709d608a47e08c7ee60c38beceff21747f57c28aaf60` |
| Source | `08e1be1e389dd62545eef71a5934e0faaf9e24bab7001b1cf5cd0476c4957981` |
