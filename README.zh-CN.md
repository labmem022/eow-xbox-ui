---
title: "塞尔达传说：智慧的再现 1.1.0 — Xbox 按键 UI 模组"
mod_id: eow-xbox-ui
mod_version: 1.0.0
game: "The Legend of Zelda: Echoes of Wisdom"
game_version: "1.1.0"
title_id: "01008CF01BAAC000"
build_id: "9F221E1AFA65BA54"
emulator_tested: "Ryujinx 1.4.0 (Windows)"
ai_assisted_by: "DeepSeek-V4.1-Flash-1214"
author: "Carlius"
license: "非商业 / 任天堂素材 — 见 LICENSE"
machine_readable_metadata: mod.json
---

# 塞尔达传说：智慧的再现 1.1.0 — Xbox 按键 UI 模组

[English](README.md)

仅互换**游戏内显示的** A↔B、X↔Y 按键图标（Xbox 布局）。基于 1.1.0 原版文件重新制作，不会像 1.0.x 旧模组那样在打开复制品菜单时闪退。

**只换显示图标，不改模拟器按键映射。**

## 一眼看懂

| 项目 | 内容 |
|---|---|
| 游戏 | 塞尔达传说：智慧的再现 |
| 游戏版本 | 1.1.0（Title ID `01008CF01BAAC000`，Build ID `9F221E1AFA65BA54`） |
| 模拟器 | Ryujinx 1.4.0（Windows）— 仅在此环境测试 |
| 模组版本 | 1.0.0（2026-12-26） |
| 模组文件夹 | `XBOX UI Standard` |
| 文件 | `GameMain.arc`、`Keep.arc`、`Pictogram.bffnt` |
| 许可 | 个人非商业用途，素材版权归任天堂 — 见 [LICENSE](LICENSE) |

## 改动内容

| 文件 | 改动 |
|---|---|
| `romfs/region_common/ui/GameMain.arc` | `timg/__Combined.bntx`：互换 `ButtonA_00^w` ↔ `ButtonB_00^w`、`ButtonX_00^w` ↔ `ButtonY_00^w` 的贴图数据（48×48 ASTC 4x4 sRGB，各 3072 字节）。403 张纹理、所有 `bflyt`/`bflan`、文件结构与偏移均保持 1.1.0 原样。 |
| `romfs/region_common/ui/Keep.arc` | 同样互换其 `timg/__Combined.bntx` 中这四张按键贴图（HUD 提示用），其余保持 1.1.0 原样。 |
| `romfs/region_common/ui/Pictogram.bffnt` | 内嵌 BC7 图集：交换图集 2 中 A↔B、X↔Y 字形，再以 BC7 sRGB 重编码（保持原格式与金色配色）。 |

**不改变：** 按键映射、任天堂确认/返回逻辑（B 确认、A 返回）、系统菜单里的手柄示意图、游戏逻辑、存档、金手指。

## 前置条件

- Ryujinx（测试于 1.4.0，其他版本未测）
- 游戏版本 **1.1.0**（1.0.x 文件结构不同，会闪退）
- 需自备正版游戏；本仓库不含 ROM、密钥或游戏代码

## 安装（Ryujinx）

1. 完全退出 Ryujinx。
2. 把 `XBOX UI Standard` 文件夹复制到对应游戏的 mods 目录：

   | 系统 | 路径 |
   |---|---|
   | Windows | `%APPDATA%\Ryujinx\mods\contents\01008cf01baac000\` |
   | Linux | `~/.config/Ryujinx/mods/contents/01008cf01baac000/` |
   | macOS | `~/Library/Application Support/Ryujinx/mods/contents/01008cf01baac000/` |

   也可以在 Ryujinx 里右键游戏 →「打开 Mods 目录」。
3. 最终结构：

   ```
   mods/contents/01008cf01baac000/XBOX UI Standard/romfs/region_common/ui/
     ├── GameMain.arc
     ├── Keep.arc
     └── Pictogram.bffnt
   ```
4. 启动游戏。要停用就删除或重命名该文件夹。

## 校验安装（SHA-256）

| 文件 | 大小（字节） | SHA-256 |
|---|---|---|
| `GameMain.arc` | 38533521 | `f48fe8020dce6085d327ae970ceddbf688efab304469aff397c7593c55ea611d` |
| `Keep.arc` | 2794220 | `fc29a4d7ca16c1240f6d19ecc735cdcab2e37467d8854a59172219641c474d33` |
| `Pictogram.bffnt` | 4203936 | `329f7a3d9ccc96d354d3404a1e78b2d6f4d31263b68084eeb03af84fa712e32c` |

## 截图

| 复制品菜单 — `Y 添加` / `B 设置` / `A 返回` | 系统 → 基本操作 — `B 互动` / `A 跳跃` / `Y 同步` / `X 再现` |
|---|---|
| <img src="https://github.com/user-attachments/assets/879c7879-6b22-4e2a-8f19-f946b338ae4f" width="800" alt="复制品菜单（按键图标已互换）"> | <img src="https://github.com/user-attachments/assets/58834a96-cd23-4a19-a714-3b06446e9f7a" width="800" alt="系统 基本操作页面（按键图标已互换）"> |

| 游戏内快捷选择栏 — `+ 从图鉴中选择` / `ZR 只显示` / `Y 添加` / `X 排序` | 快捷选择栏（显示全部）— `ZL 显示全部` / `Y 添加` / `X 排序` |
|---|---|
| <img src="https://github.com/user-attachments/assets/10e05161-10c8-4c0d-9785-1d59f33b8275" width="800" alt="游戏内快捷选择栏（按键图标已互换）"> | <img src="https://github.com/user-attachments/assets/c76247b1-3047-46be-9630-de6c2df88bd1" width="800" alt="快捷选择栏 显示全部（按键图标已互换）"> |

实机截图：Ryujinx 1.4.0、游戏 v1.1.0（简体中文）。图片托管在 GitHub 附件；同款图库与说明见 [`screenshots/README.md`](screenshots/README.md)。

## 兼容性 / 已知问题

- **仅支持 1.1.0。** 不要用于 1.0.x（旧 1.0.x 文件打开复制品菜单会闪退）。
- 与替换同样三个文件的模组（如 Dualshock UI）冲突，一次只启用一个 UI 图标模组。
- 未在 Yuzu / Sudachi / Ryujinx 衍生版 / 实机上测试。
- 系统菜单的手柄示意图仍是 Switch 布局，只换了按键图标。

## 致谢与来源

- **作者：** Carlius
- **AI 协助：** DeepSeek-V4.1-Flash-1214 — 提取原版文件、互换贴图与字形、编写文档与打包；实机验证由作者完成。
- **改编自：** Echoes of Wisdom 的 1.0.x「XBOX UI Standard」模组（仅沿用思路与文件夹命名）。未包含该模组的任何文件，本仓库内容全部基于 1.1.0 原版文件重做。
- **基底文件：** 1.1.0 原版 `GameMain.arc`、`Keep.arc`、`Pictogram.bffnt`（哈希见 [docs/TECHNICAL.md](docs/TECHNICAL.md)）。

## 给 AI / 机器可读

- [`mod.json`](mod.json) — 结构化元数据：游戏/Title ID、文件清单（大小 + SHA-256）、安装路径、改动列表、来源、许可。
- [`docs/TECHNICAL.md`](docs/TECHNICAL.md) — 精确字节偏移、纹理名、字形坐标与重建步骤。

## 许可与免责声明

- `XBOX UI Standard/romfs/` 下的文件是《塞尔达传说：智慧的再现》© 任天堂 / Grezzo 素材的修改版，**仅供个人非商业使用**；不含游戏代码、密钥或 ROM。
- 文档与元数据（`README*`、`mod.json`、`docs/`、`CHANGELOG.md`）以 **CC0-1.0** 发布。
- 权利方如希望下架本仓库，请开 issue，会及时处理。
