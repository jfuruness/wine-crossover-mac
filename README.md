# wine-crossover for macOS (Apple Silicon)

A mirror of the last published **wine-crossover 23.7.1-1** build
(`wine-8.0.1`, CrossOver 23.7.1's FOSS portion), kept alive here
because the upstream distribution channels went away:

- The `Gcenx/winecx` repository that hosted the release tarballs is no
  longer public (returns HTTP 404).
- The `wine-crossover` cask was removed from `gcenx/homebrew-wine` in
  commit [`f201026`](https://github.com/gcenx/homebrew-wine/commit/f201026),
  which means `brew install --cask gcenx/wine/wine-crossover` no
  longer works either.

The binary itself is unchanged — this release asset is byte-for-byte
the tarball that `gcenx/homebrew-wine`'s cask used to fetch (see the
SHA-256 below, matching the old cask's checksum).

## Who this is for

[`FAForever/downlords-faf-client` PR #3504](https://github.com/FAForever/downlords-faf-client/pull/3504)
(macOS Apple Silicon support) was soak-tested against this exact
wine build — 50+ multiplayer games without desync. The alternatives
that remain publicly installable today (Apple's Game Porting Toolkit,
upstream WineHQ 11.x) either don't run Supreme Commander FA at all
or exhibit intermittent crashes, so this mirror keeps the tested
path reachable.

## Install

```sh
WINECX_VER=23.7.1-1
curl -L -o /tmp/wine-crossover.tar.xz \
  "https://github.com/jfuruness/wine-crossover-mac/releases/download/${WINECX_VER}/wine-crossover-${WINECX_VER}-osx64.tar.xz"
sudo tar -xf /tmp/wine-crossover.tar.xz -C /Applications
sudo xattr -drs com.apple.quarantine "/Applications/Wine Crossover.app"
sudo codesign --force --deep -s - "/Applications/Wine Crossover.app"
export PATH="/Applications/Wine Crossover.app/Contents/Resources/wine/bin:$PATH"

wine --version
# wine-8.0.1 (CrossOverFOSS 23.7.1)
```

### Verify integrity

```sh
shasum -a 256 /tmp/wine-crossover.tar.xz
# e24ba084737c8823e8439f7cb75d436a917fd92fc34b832bcaa0c0037eb33d03
```

## License

Wine is licensed under the **GNU Lesser General Public License
version 2.1 or later** (LGPL-2.1+). This repository redistributes
binaries built from CodeWeavers' Wine fork, whose corresponding
source code is published at
<https://github.com/CodeWeavers/wine> and
<https://github.com/Gcenx/winecx> (the latter now private, but the
2023-era source commits are preserved in CodeWeavers' public tree).

Per LGPL §6, the corresponding source for this binary is available
from the upstream links above. If that becomes unavailable please
open an issue — a local mirror can be added on request.

The tarball does not contain CodeWeavers' proprietary CrossOver
additions; it's the FOSS subset only (hence "CrossOverFOSS" in the
version string).
