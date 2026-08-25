# 智能合并与布局配置

本页面介绍了 **速度计 (Speedometer)** 在 Minecraft F3 调试屏幕中如何处理覆盖层布局以及智能单行合并机制。

---

## 📊 Layout Matrix Infobox

| `player_speed` Status | `speedometer` Status | Rendered F3 Line Output | Mode Name |
| :--- | :--- | :--- | :--- |
| **Enabled** (`在覆盖层中 (In Overlay)`) | **Enabled** (`在覆盖层中 (In Overlay)`) | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` | **智能合并模式** |
| **OFF** (`关闭 (OFF)`) | **Enabled** (`在覆盖层中 (In Overlay)`) | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` | **独立速度计模式** |
| **Enabled** (`在覆盖层中 (In Overlay)`) | **OFF** (`关闭 (OFF)`) | `Speed: 0.215 blocks/tick` | **原版模式** |
| **OFF** (`关闭 (OFF)`) | **OFF** (`关闭 (OFF)`) | *(Line Hidden)* | **禁用模式** |

---

## ⚙️ How to Toggle Options (`F3 + F6`)

1. Press **`F3 + F6`** while in game to open the vanilla **F3 Debug Options Screen**.
2. Scroll to locate `speedometer` and `player_speed`.
3. Click to cycle the display status for each entry:
   - `始终显示 (Always)`: Always rendered regardless of general overlay toggles.
   - `在覆盖层中 (In Overlay)`: Rendered whenever F3 debug overlay is active.
   - `关闭 (OFF)`: Completely hidden from the F3 screen.
4. Press `Done` or `Esc` to return to gameplay. Speedometer immediately re-evaluates the layout configuration without needing a game restart.

---

## 🔍 Smart Consolidation Mechanism

When both `player_speed` and `speedometer` are enabled, displaying two separate lines creates visual clutter:
```text
-- Cluttered Unconsolidated Output --
Speed: 0.215 blocks/tick
Speed: 4.30 b/s (H: 4.30, V: 0.00)
```

To solve this, `DebugEntryPlayerSpeedWrapper` intercepts the string line emitted by vanilla's `player_speed` entry and consolidates it:
```text
-- Smart Consolidated Output --
Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)
```

---

## 🔗 相关页面

* [[F3 调试界面集成|zh_cn-F3-Debug-Integration]]
* [[动态 HUD 格式化|zh_cn-Dynamic-HUD-Formatting]]
* [[配置与选项|zh_cn-Configuration]]
