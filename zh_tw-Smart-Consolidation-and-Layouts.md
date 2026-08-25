# 智慧合併與佈局配置

本頁面介紹了 **速度計 (Speedometer)** 在 Minecraft F3 除錯螢幕中如何處理覆蓋層佈局以及智慧單行合併機制。

---

## 📊 Layout Matrix Infobox

| `player_speed` Status | `speedometer` Status | Rendered F3 Line Output | Mode Name |
| :--- | :--- | :--- | :--- |
| **Enabled** (`在覆蓋層中 (In Overlay)`) | **Enabled** (`在覆蓋層中 (In Overlay)`) | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` | **智慧合併模式** |
| **OFF** (`關閉 (OFF)`) | **Enabled** (`在覆蓋層中 (In Overlay)`) | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` | **獨立速度計模式** |
| **Enabled** (`在覆蓋層中 (In Overlay)`) | **OFF** (`關閉 (OFF)`) | `Speed: 0.215 blocks/tick` | **原版模式** |
| **OFF** (`關閉 (OFF)`) | **OFF** (`關閉 (OFF)`) | *(Line Hidden)* | **禁用模式** |

---

## ⚙️ How to Toggle Options (`F3 + F6`)

1. Press **`F3 + F6`** while in game to open the vanilla **F3 Debug Options Screen**.
2. Scroll to locate `speedometer` and `player_speed`.
3. Click to cycle the display status for each entry:
   - `始終顯示 (Always)`: Always rendered regardless of general overlay toggles.
   - `在覆蓋層中 (In Overlay)`: Rendered whenever F3 debug overlay is active.
   - `關閉 (OFF)`: Completely hidden from the F3 screen.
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

## 🔗 相關頁面

* [[F3 除錯界面整合|zh_tw-F3-Debug-Integration]]
* [[動態 HUD 格式化|zh_tw-Dynamic-HUD-Formatting]]
* [[配置與選項|zh_tw-Configuration]]
