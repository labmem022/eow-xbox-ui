# Technical details — how this mod was rebuilt for v1.1.0

This page records the exact files, offsets and operations so the mod can be
reproduced or audited. All offsets are relative to the start of the file
unless stated otherwise.

## Game / files

| Item | Value |
|---|---|
| Title | The Legend of Zelda: Echoes of Wisdom |
| Title ID | `01008CF01BAAC000` |
| Build ID (v1.1.0) | `9F221E1AFA65BA54` |
| Files modified | `romfs/region_common/ui/GameMain.arc`, `Keep.arc`, `Pictogram.bffnt` |

### Original v1.1.0 base files (SHA-256)

| File | Size | SHA-256 |
|---|---|---|
| `GameMain.arc` | 38533521 | `ddaa03eba3eb114ccdb64279d4e91758531081fd65d275ef86a85d92e41169cf` |
| `Keep.arc` | 2794220 | `b3c79e7c570584f891a95ab59fbbfe1cde38a3e310acd89e8c101e627712b781` |
| `Pictogram.bffnt` | 4203936 | `718f33b8071fce57582f3a64b90137648c02b64d1e13c9b91500318daca6d05a` |

### Modded files (SHA-256)

| File | Size | SHA-256 |
|---|---|---|
| `GameMain.arc` | 38533521 | `f48fe8020dce6085d327ae970ceddbf688efab304469aff397c7593c55ea611d` |
| `Keep.arc` | 2794220 | `fc29a4d7ca16c1240f6d19ecc735cdcab2e37467d8854a59172219641c474d33` |
| `Pictogram.bffnt` | 4203936 | `329f7a3d9ccc96d354d3404a1e78b2d6f4d31263b68084eeb03af84fa712e32c` |

## 1. Extracting the originals (v1.1.0)

1. XCI → HFS0 → secure NCA base + update NCA.
2. The update NCA's RomFS is a BKTR patch section (per-subsection AES-CTR-Ex),
   and the update FS header additionally carries a **compressed storage**
   layer at `0x178` (`CompressedStorage`: BKTR table, entries `<qqBb2xI` =
   virtual offset, physical offset, kind 0=stored / 1=zeros / 3=LZ4, level,
   physical size). The IVFC hashes cover the compressed bytes.
3. Decompress the table, parse the RomFS directory/file tables (v1.1.0 update:
   dir hash `0x1DEF785E0`, dir meta `0x1DEF78C9C`, file hash `0x1DEF7C850`,
   file meta `0x1DEF873C4`; bit 32 of those fields is the offset into the
   decompressed level-5 data) → 10965 files.
4. Extract `romfs/region_common/ui/GameMain.arc`, `Keep.arc`, `Pictogram.bffnt`.

## 2. `GameMain.arc` (SARC)

- SARC, 1347 subfiles, data offset `0x11000`, node array at `0x24`, name-offset
  scale ×4, contains `0xFFFFFFFF` placeholder nodes.
- `timg/__Combined.bntx` sits at `0x8ab000`, size `25694344` bytes
  (403 textures). All other subfiles are identical to v1.1.0.
- BNTX: `BNTX` magic, texture count at `0x24`, pointer array at `0x28`.
  Each BRTI block: `BRTI` magic, tile mode +0x12 (u16), mipmaps +0x16 (u16),
  format +0x1C (u32), width/height/depth/array +0x24, imageSize +0x50,
  nameAddr +0x60, mip pointer table +0x70 (each entry = absolute data offset).
- Button textures: `ButtonA_00^w`, `ButtonB_00^w`, `ButtonX_00^w`,
  `ButtonY_00^w` — 48×48, format `0x2d06` (ASTC 4x4 sRGB), imageSize 3072,
  data offsets `0x304400`, `0x307800`, `0x32ec00`, `0x32f800`.
- Operation: swap the 3072-byte data blobs `A↔B` and `X↔Y`. Names, headers,
  offsets and every other texture are untouched. Write the bntx back at the
  same SARC offset (same length, structure unchanged).

## 3. `Keep.arc` (SARC)

- SARC, 138 subfiles. `timg/__Combined.bntx` contains the same four button
  textures at data offsets `0x11200` (A), `0x14600` (B), `0x38a00` (X),
  `0x39600` (Y), 3072 bytes each.
- Operation: same data swap `A↔B`, `X↔Y`; everything else untouched.

## 4. `Pictogram.bffnt` (font with embedded BNTX)

- `FFNT` header; embedded `BNTX` at `0x1000`; 4 atlas sheets of 1024×1024
  BC7 sRGB (`0x2006`, flags `0x09`) at `0x2000`, each `0x100000` bytes,
  Tegra block-linear (swizzled) with `row_bytes=4096`, `bh=16`.
- Glyphs on sheet 2 (x0–x1, y0–y1, 54×54 each): A `554–608`, B `658–712`,
  X `765–819`, Y `869–923`; y `740–794`.
- Operation: deswizzle → decode BC7 → swap the A↔B and X↔Y glyph boxes →
  re-encode each sheet as BC7 sRGB (etcpak) → swizzle back. Format `0x2006`
  and flags `0x09` are kept; colors (gold) are unchanged.

### Gotchas when re-encoding

- `texture2ddecoder.decode_bc7` / `decode_bc3` return **BGRA**; convert to
  RGBA (swap R/B) before feeding an encoder.
- `etcpak.compress_bc7` expects **RGBA**; its `decompress_bc7` segfaults in
  the Python binding — decode with `texture2ddecoder` instead.
- Do not convert the atlas to BC3 (`0x1c06`): the v1.1.0 file must keep its
  BC7 format to stay compatible with the game's font loader.
