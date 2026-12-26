# Changelog

## 1.0.0 — 2026-12-26

- First public release.
- Rebuilt the Xbox button UI mod for game version **1.1.0** from the original
  v1.1.0 files, fixing the crash of the 1.0.x mod when opening the Echoes menu.
- `GameMain.arc`: swap `ButtonA_00^w` ↔ `ButtonB_00^w`, `ButtonX_00^w` ↔ `ButtonY_00^w` texture data (48×48 ASTC 4x4 sRGB).
- `Keep.arc`: same four textures swapped (HUD).
- `Pictogram.bffnt`: swap A↔B, X↔Y glyphs in sheet 2, re-encoded as BC7 sRGB (gold colors preserved).
- No input-mapping, layout, or controller-picture changes.
- Tested on Ryujinx 1.4.0 (Windows), game 1.1.0.
