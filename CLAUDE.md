# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is not a source-code project or Unreal Editor project. It is a reverse-engineering/debugging workspace for an unpacked Black Myth: Wukong skin mod. There is no build system, linter, or automated test suite. Validation consists of Pak structural checks, game logs, and controlled in-game tests.

The target game installation used by this workspace is:

```text
F:/SteamLibrary/steamapps/common/BlackMythWukong
```

Game logs and crash reports are under:

```text
C:/Users/huang/AppData/Local/b1/Saved/Logs
C:/Users/huang/AppData/Local/b1/Saved/Crashes
```

## Asset layout

- `b1/Content/00MainHZ/Characters/` is the original 167-file unpacked TFD Hailey mod payload.
- `_unpack_info.txt` is authoritative for the original Pak format, member paths, sizes, and SHA1 hashes: Pak V11, mount `../../../`, path hash seed 0, Store-only compression, plus Black Myth: Wukong's custom footer `int16 16` after the version field.
- Unreal cooked assets are split across `.uasset`, `.uexp`, and for textures `.ubulk`; treat all files sharing a stem as one asset.
- `sfw_unpacked/` contains the six body-mesh files extracted from the supplemental `zTFD_Hailey_SFW_P.pak`.
- `test_*` directories and `TFD_Hailey_*_P.pak` files are experimental isolation builds, not source assets.
- `tools/repak.exe` is repak v0.2.3. Its normal V11 reader cannot directly read Wukong's custom footer until the two-byte `int16 16` field is removed.

The mod overrides original `/Game/00MainHZ/Characters/...` packages rather than adding an independent character. Load order therefore matters when two Paks contain the same path.

## Pak commands

Run commands from this repository root. Quote Windows paths in Bash.

Inspect a standard Pak:

```bash
./tools/repak.exe info path/to/mod.pak
./tools/repak.exe list path/to/mod.pak
./tools/repak.exe hash-list path/to/mod.pak
```

Pack a staging directory. The staging root must contain `b1/Content/...`; do not introduce `b1/b1` or `Content/Content`:

```bash
./tools/repak.exe pack --version V11 -m ../../../ staging output-standard.pak
```

A standard repak V11 output is not yet Wukong-compatible. Insert little-endian `int16(16)` immediately after the footer magic and V11 version:

```bash
python - <<'PY'
from pathlib import Path
src = Path('output-standard.pak')
dst = Path('output_P.pak')
b = src.read_bytes()
magic = bytes.fromhex('e1126f5a')
pos = b.rfind(magic)
assert pos >= 0
assert int.from_bytes(b[pos + 4:pos + 8], 'little') == 11
dst.write_bytes(b[:pos + 8] + (16).to_bytes(2, 'little') + b[pos + 8:])
PY
```

To inspect an existing Wukong Pak with repak, make a disposable normalized copy by removing those same two bytes; never alter the original in place:

```bash
python - <<'PY'
from pathlib import Path
src = Path('input_P.pak')
dst = Path('input-readable.pak')
b = src.read_bytes()
pos = b.rfind(bytes.fromhex('e1126f5a'))
assert int.from_bytes(b[pos + 4:pos + 8], 'little') == 11
assert int.from_bytes(b[pos + 8:pos + 10], 'little') == 16
dst.write_bytes(b[:pos + 8] + b[pos + 10:])
PY
./tools/repak.exe list input-readable.pak
```

Verify the original unpacked payload against `_unpack_info.txt` before changing it. The expected totals are 167 files: 65 `.uasset`, 65 `.uexp`, and 37 `.ubulk`.

## Runtime testing

The game recursively scans Pak files below `b1/Content/Paks`, not only `~mods`. A renamed `.pak.disabled` or a backup `.pak` in a subdirectory may still load. Put inactive test Paks outside the entire `Content/Paks` tree, currently:

```text
F:/SteamLibrary/steamapps/common/BlackMythWukong/b1/mod_test_quarantine
```

Install exactly one test build at a time under:

```text
F:/SteamLibrary/steamapps/common/BlackMythWukong/b1/Content/Paks/~mods
```

Launch the game:

```bash
cmd.exe /c start "" "F:\SteamLibrary\steamapps\common\BlackMythWukong\b1\Binaries\Win64\b1-Win64-Shipping.exe"
```

A meaningful test is: reach the title screen, click Continue, wait for the save to finish loading, inspect the player model, exit normally, then inspect the newly generated `b1.log`. Search for `LoadErrors`, `package summary`, `Missing shader`, `Fatal error`, and `FAsyncLoadingThread`. Merely reaching the title screen does not validate a character override.

## Established compatibility findings

These findings are from controlled tests against game version `1.0.21.23831`:

- The original `TFD_Hailey_P.pak` crashes while loading a save on `FAsyncLoadingThread`.
- Repacking all 167 payload files with a fresh V11 index and Wukong footer prevents that crash, proving the original Pak index/footer is problematic.
- The repacked full payload is still not a working skin: the current game reports many older cooked packages as `The summary for the package ... is invalid`, including the mod head mesh, body meshes, clothing materials, and textures.
- `zTFD_Hailey_SFW_P.pak` contains only three body mesh `.uasset/.uexp` pairs. On its own it loads without fatal or invalid-summary errors and displays a body, but uses mismatched original materials/textures and the original game head.
- Adding the old TFD texture packages to the SFW body causes invalid-summary errors and a loading crash. Adding only their `.ubulk` payloads also crashes. Do not retry these combinations as if they were untested.
- Without the Unreal source project or original FBX/PSK models and texture sources, the incompatible cooked head/material/texture packages cannot be reliably migrated to the current game version. The stable installed configuration is SFW-only, not a complete repaired Hailey skin.

Do not infer that a test Pak is correct solely because its member hashes match the unpacked input: cooked package version compatibility and Pak container integrity are separate concerns.
