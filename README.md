# opd2513-unixnu-build

GitHub macOS runner build for OnePlus Pad 3 Pro (OPD2513 / iceland, SM8850P, 16GB+512GB) running UniXNU macOS 27.3 (26C5035r).

The workflow pins the upstream commits used by the local WSL build, applies board.toml and NativeMetal-a840 patches, generates the first-install Data seed on the macOS runner (hdiutil / APFS / aea), builds kernel, package, firmware, payload, runtime and packs boot.img as artifacts.

Patches: board.patch (device board.toml), nativemetal.patch (NativeMetal a840 3 fixes).
