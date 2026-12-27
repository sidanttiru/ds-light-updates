# Azahar 2127.1 for Windows x64

Optional libretro component for DS Light. The signed Windows player pins
the SHA-256 of azahar_libretro.dll and checks it before use. The player
downloads just the DLL when it needs this version. The restore fix reclaims
unused memory tables and removes duplicate scheduled cheat callbacks.
Existing snapshots remain readable.

| File | SHA-256 |
| --- | --- |
| azahar_libretro.dll | e1484b9a42cd18824294f284e9c7b670b4da6dfb972e3f50e28f956a20fe71f4 |
| [Azahar-2127.1-source.tar.gz](Azahar-2127.1-source.tar.gz) | 4d84d818bf911c5702f0febd02e0978a3d744f1d22d5149ce1da3dea23a0bdf1 |

The source archive contains the modified [Azahar](https://github.com/azahar-emu/azahar/tree/b354888d38e94d3d0df487ffa8be5759b1741ff4)
tree, dependencies and licenses. See azahar/ENGINE-BUILD.md for changes
and Windows build instructions. Azahar is distributed under GPL-3.0-or-later.
The notices supplied with the dependencies apply to those dependencies.
