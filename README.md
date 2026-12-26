---
title: "Echoes of Wisdom — Xbox Button UI (v1.1.0)"
mod_id: eow-xbox-ui
mod_version: 1.0.0
game: "The Legend of Zelda: Echoes of Wisdom"
game_version: "1.1.0"
title_id: "01008CF01BAAC000"
build_id: "9F221E1AFA65BA54"
emulator_tested: "Ryujinx 1.4.0 (Windows)"
ai_assisted_by: "DeepSeek-V4.1-Flash-1214"
author: "Carlius"
license: "Non-commercial / Nintendo assets — see LICENSE"
machine_readable_metadata: mod.json
---

# Echoes of Wisdom — Xbox Button UI (v1.1.0)

[简体中文](README.zh-CN.md)

Swaps the **in-game displayed** A↔B and X↔Y button icons (Xbox layout) for *The Legend of Zelda: Echoes of Wisdom* **v1.1.0**, rebuilt from the original v1.1.0 files so the Echoes (复制品) menu no longer crashes like the 1.0.x mod does.

**Only the displayed icons are swapped. Input mappings are NOT touched.**

## At a glance

| Field | Value |
|---|---|
| Game | The Legend of Zelda: Echoes of Wisdom |
| Game version | 1.1.0 (Title ID `01008CF01BAAC000`, Build ID `9F221E1AFA65BA54`) |
| Emulator | Ryujinx 1.4.0 (Windows) — tested only on this |
| Mod version | 1.0.0 (2026-12-26) |
| Mod folder | `XBOX UI Standard` |
| Files | `GameMain.arc`, `Keep.arc`, `Pictogram.bffnt` |
| License | Personal / non-commercial, Nintendo assets — see [LICENSE](LICENSE) |

## What it changes

| File | Change |
|---|---|
| `romfs/region_common/ui/GameMain.arc` | `timg/__Combined.bntx`: texture data of `ButtonA_00^w` ↔ `ButtonB_00^w`, `ButtonX_00^w` ↔ `ButtonY_00^w` (48×48 ASTC 4x4 sRGB, 3072 bytes each). All 403 textures, every `bflyt`/`bflan`, structure and offsets stay v1.1.0. |
| `romfs/region_common/ui/Keep.arc` | Same four button textures swapped in its `timg/__Combined.bntx` (HUD prompts). Everything else stays v1.1.0. |
| `romfs/region_common/ui/Pictogram.bffnt` | Embedded BC7 atlas: the A↔B and X↔Y glyphs in sheet 2 are swapped, then re-encoded as BC7 sRGB (original format and gold colors preserved). |

**Not changed:** input mapping, Nintendo confirm/back behavior (B = confirm, A = back), the controller picture in the System menu, game logic, saves, cheats.

## Requirements

- Ryujinx (tested on 1.4.0; other versions untested)
- Game version **1.1.0** — the 1.0.x file layout is different and will crash
- Your own legally dumped game; this repo contains no ROM, keys, or game code

## Install (Ryujinx)

1. Close Ryujinx.
2. Copy the `XBOX UI Standard` folder into the Ryujinx mods directory for the game:

   | OS | Path |
   |---|---|
   | Windows | `%APPDATA%\Ryujinx\mods\contents\01008cf01baac000\` |
   | Linux | `~/.config/Ryujinx/mods/contents/01008cf01baac000/` |
   | macOS | `~/Library/Application Support/Ryujinx/mods/contents/01008cf01baac000/` |

   Right-click the game in Ryujinx → **Open Mods Directory** also works.
3. Result:

   ```
   mods/contents/01008cf01baac000/XBOX UI Standard/romfs/region_common/ui/
     ├── GameMain.arc
     ├── Keep.arc
     └── Pictogram.bffnt
   ```
4. Start the game. To disable, delete or rename the folder.

## Verify the install (SHA-256)

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `GameMain.arc` | 38533521 | `f48fe8020dce6085d327ae970ceddbf688efab304469aff397c7593c55ea611d` |
| `Keep.arc` | 2794220 | `fc29a4d7ca16c1240f6d19ecc735cdcab2e37467d8854a59172219641c474d33` |
| `Pictogram.bffnt` | 4203936 | `329f7a3d9ccc96d354d3404a1e78b2d6f4d31263b68084eeb03af84fa712e32c` |

## Screenshots

| Echoes menu — `Y 添加` / `B 设置` / `A 返回` | System → Basic Controls — `B 互动` / `A 跳跃` / `Y 同步` / `X 再现` |
|---|---|
| <img src="https://github.com/user-attachments/assets/879c7879-6b22-4e2a-8f19-f946b338ae4f" width="800" alt="Echoes menu with swapped button icons"> | <img src="https://github.com/user-attachments/assets/58834a96-cd23-4a19-a714-3b06446e9f7a" width="800" alt="System Basic Controls page with swapped button icons"> |

| In-game quick-select bar — `+ 从图鉴中选择` / `ZR 只显示` / `Y 添加` / `X 排序` | Quick-select bar, show all — `ZL 显示全部` / `Y 添加` / `X 排序` |
|---|---|
| <img src="https://github.com/user-attachments/assets/10e05161-10c8-4c0d-9785-1d59f33b8275" width="800" alt="In-game quick-select bar with swapped button icons"> | <img src="https://github.com/user-attachments/assets/c76247b1-3047-46be-9630-de6c2df88bd1" width="800" alt="Quick-select bar show-all mode with swapped button icons"> |

Captured in-game on Ryujinx 1.4.0, game v1.1.0 (Simplified Chinese). Image files are hosted as GitHub issue attachments; see [`screenshots/README.md`](screenshots/README.md) for the same gallery with descriptions.

## Compatibility / known issues

- **1.1.0 only.** Do not use with 1.0.x (the old 1.0.x files crash when opening the Echoes menu).
- Conflicts with any other mod that replaces the same three files (e.g. Dualshock UI). Enable only one UI icon mod at a time.
- Not tested on Yuzu / Sudachi / Ryujinx forks / real hardware.
- The System menu's controller illustration still shows the Switch layout; only button icons are swapped.

## Credits & provenance

- **Author:** Carlius
- **AI assistance:** DeepSeek-V4.1-Flash-1214 — extracted the original files, swapped textures/glyphs, wrote docs and packaged the repo. Verified in-game by the author.
- **Adapted from:** the 1.0.x "XBOX UI Standard" mod for Echoes of Wisdom (concept and folder naming only). No files from that mod are included; everything here is rebuilt from the original v1.1.0 files.
- **Base files:** original v1.1.0 `GameMain.arc`, `Keep.arc`, `Pictogram.bffnt` (hashes in [docs/TECHNICAL.md](docs/TECHNICAL.md)).

## For AI agents / machine-readable

- [`mod.json`](mod.json) — structured metadata: game/Title ID, file list with sizes and SHA-256, install paths, change list, provenance, license.
- [`docs/TECHNICAL.md`](docs/TECHNICAL.md) — exact byte offsets, texture names, glyph boxes and the rebuild procedure.

## License & disclaimer

- Mod files under `XBOX UI Standard/romfs/` are modified assets derived from *The Legend of Zelda: Echoes of Wisdom* © Nintendo / Grezzo. They are shared for **personal, non-commercial use only**; no game code, keys, or ROM are included.
- Documentation and metadata (`README*`, `mod.json`, `docs/`, `CHANGELOG.md`) are released under **CC0-1.0**.
- If you are a rights holder and want this repository removed, open an issue and it will be taken down.
