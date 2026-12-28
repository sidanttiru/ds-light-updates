# Beetle VB 1.31.0 for Windows x64

This is the optional Virtual Boy engine used by DS Light. It is a separate
unmodified build of the Mednafen Virtual Boy core by its upstream authors
and Libretro contributors. See [COPYING](COPYING) for the GNU GPL version 2.

- [Original engine ZIP](mednafen_vb_libretro.dll.zip) from the [Libretro build service](https://buildbot.libretro.com/nightly/windows/x86_64/latest/)
- [Complete matching source, makefiles and credits](Beetle-VB-3d8052c-source.tar.gz)
- [Upstream revision](https://github.com/libretro/beetle-vb-libretro/tree/3d8052cfee21bf3987545edc684c37f150155d4f)

For an offline installation, open Virtual Boy settings in DS Light and choose
**Import file**. Select the original ZIP or the DLL inside. No game is included.

To build the core from the included sources, extract the source archive into
an empty directory. From its top-level folder in a Windows x64 MinGW-w64 shell
with GCC, G++ and GNU Make installed, run **make platform=win**. A build from
an archive lacks Git metadata and may report an unknown revision. Compiler
and linker versions can also affect binary hashes. DS Light accepts the
exact upstream binary verified for this release.

| File | SHA-256 |
| --- | --- |
| Engine ZIP | cfa4432d0d8689c5ae9e8bde9eb6d6e431d63c983e61bf28c5a65c268bba5847 |
| DLL | 551db713cfbec3833bb88a7d0477a505e0a1c1c4287c5b2e0d319c168adc72c3 |
| Source | 8e6aeab637ed74b395e3dbd02b66031dd6f0c00cdacd2cc975b06b50111977d1 |
