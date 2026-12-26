# DS Light components

Windows x86-64 local build. The cores were acquired from the [Libretro Windows build service](https://buildbot.libretro.com/nightly/windows/x86_64/latest/) on December 12, 2026. Both standard DLLs are dated December 11, 2026. They are used unchanged.

| Component | Source and notices | SHA-256 of DLL |
| --- | --- | --- |
| melonDS DS | [JesseTG/melonds-ds](https://github.com/JesseTG/melonds-ds), [melonDS](https://github.com/melonDS-emu/melonDS), see melonDS-DS.txt | 94df4001e7803424a19ed89bf9a010d1c7980d972f6d36f9257afd5b4e976a02 |
| Azahar | [azahar-emu/azahar](https://github.com/azahar-emu/azahar), see Azahar.txt | 3445ef639749a3598807b41e1d5686813c57885a1a35c44c591d025c213acea8 |
| SDL 3.4.22 | [SDL](https://github.com/libsdl-org/SDL/releases/tag/release-3.4.22), see SDL3.txt | acf1f17c5ae86a6b5e4ec0de5ebc2df0a0a578dc1dd0e0fa19d4b559c020adde |

- [libretro API header](https://github.com/libretro/libretro-common/blob/ae22debd425c33fe355ac2e51d9a140d7e8b3fa6/include/libretro.h) · see libretro.txt
- [SQLite 3.50.4](https://www.sqlite.org/) · public domain
- [dr_mp3 0.7.4](https://github.com/mackron/dr_libs/blob/aec2dd20667f54acfdb66031217df6d240f56c52/dr_mp3.h) by David Reid · MIT-0. The embedded menu track is separate from this license.
- [LLVM-MinGW](https://github.com/mstorsjo/llvm-mingw/releases/tag/20261202) · see toolchain notices
- Windows system fonts and graphics, audio and compression libraries are supplied by the OS.

## Optional 3DS engine

The accelerated variant is built separately from [Azahar 2127.1](https://github.com/azahar-emu/azahar/tree/b354888d38e94d3d0df487ffa8be5759b1741ff4) with Dynarmic at `a46601580d5512d324104f985b5f0209dc980ddc`. [Download the engine and corresponding modified source, build instructions and licenses](https://github.com/sidanttiru/ds-light-updates/tree/azahar-ef22f47d91ab1dd8be2e6b3a740aeff1c091e2d9d36c886f9a3d5791c16cf89e). See Azahar.txt for the upstream license.

The current engine has SHA-256 `ef22f47d91ab1dd8be2e6b3a740aeff1c091e2d9d36c886f9a3d5791c16cf89e`. The player also recognizes `84f03a1e8031d3d82563047af90095f93cecbdecea9697ce4c1f05edc3873564` and `914f2825230e075457b4060697aefa6db368511798881cfa8a2e62b3a7e309a5`. An explicit local source build can pin its own output instead.

The public update contains the host, documentation, notices and signed manifest. DS Light verifies the installed update helpers, standard engines, SDL and artwork before reusing them. The optional local engine stays separate. A full migration bundle can also supply the two update helpers.

The Windows starter ZIP includes third-party engine sources and build notes under `Engine sources`. The regular desktop install copies only the runtime and its notices. The optional engine is distributed separately under its own tag on the public update feed.

## Optional Dreamcast application

[Flycast](https://github.com/flyinghead/flycast) runs as a separate, unmodified application. The installer, updates and public feed contain no Flycast binary. At your request DS Light downloads the [Windows x64 release](https://github.com/flyinghead/flycast/releases/download/v2.7/flycast-win64-2.7.zip) from Flycast's GitHub repository. See the [upstream GPL v2 license](https://github.com/flyinghead/flycast/blob/5aa091fde632fb332c8d8c34e280d62dc951954c/LICENSE), [v2.7 sources and dependencies](https://github.com/flyinghead/flycast/tree/5aa091fde632fb332c8d8c34e280d62dc951954c) and [build instructions](https://github.com/flyinghead/flycast/wiki).

| Verified file | SHA-256 |
| --- | --- |
| Flycast 2.7 Windows x64 ZIP | `7edf489ba6b3053703a18ce8233767eb71a2d89e4bda0421b312c2167a739161` |
| Flycast 2.7 executable | `f41c1a4243274caf9a183114bd610407835521a011a48b18326e5e957e6f4e6b` |
| [Flycast 2.6](https://github.com/flyinghead/flycast/tree/v2.6) executable, existing offline fallback only | `03cc45af93e2ccc40a65629b9770b759a045a41fd01bcfe8a8b17ea8d2b7c850` |

## SameBoy 1.0.5

The Windows player incorporates the [SameBoy core](https://github.com/LIJI32/SameBoy/tree/v1.0.5/Core)
and the upstream [replacement boot programs](https://github.com/LIJI32/SameBoy/releases/tag/v1.0.5)
for Game Boy and Game Boy Color. Updates arrive in the signed DS Light player.

Expat License

Copyright (c) 2015-2026 Lior Halphon

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
