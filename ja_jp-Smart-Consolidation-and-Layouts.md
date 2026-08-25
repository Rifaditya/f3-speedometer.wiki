# スマート統合とレイアウト設定

このページでは、**スピードメーター** が F3 画面のレイアウトと 1 行統合をどのように処理するかを解説します。

---

## 📊 Layout Matrix Infobox

| `player_speed` Status | `speedometer` Status | Rendered F3 Line Output | Mode Name |
| :--- | :--- | :--- | :--- |
| **Enabled** (`オーバーレイ内 (In Overlay)`) | **Enabled** (`オーバーレイ内 (In Overlay)`) | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` | **スマート統合モード** |
| **OFF** (`オフ (OFF)`) | **Enabled** (`オーバーレイ内 (In Overlay)`) | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` | **単独スピードメーターモード** |
| **Enabled** (`オーバーレイ内 (In Overlay)`) | **OFF** (`オフ (OFF)`) | `Speed: 0.215 blocks/tick` | **純粋バニラモード** |
| **OFF** (`オフ (OFF)`) | **OFF** (`オフ (OFF)`) | *(Line Hidden)* | **無効モード** |

---

## ⚙️ How to Toggle Options (`F3 + F6`)

1. Press **`F3 + F6`** while in game to open the vanilla **F3 Debug Options Screen**.
2. Scroll to locate `speedometer` and `player_speed`.
3. Click to cycle the display status for each entry:
   - `常に表示 (Always)`: Always rendered regardless of general overlay toggles.
   - `オーバーレイ内 (In Overlay)`: Rendered whenever F3 debug overlay is active.
   - `オフ (OFF)`: Completely hidden from the F3 screen.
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

## 🔗 関連ページ

* [[F3 デバッグ画面への統合|ja_jp-F3-Debug-Integration]]
* [[動的 HUD フォーマット|ja_jp-Dynamic-HUD-Formatting]]
* [[設定とオプション|ja_jp-Configuration]]
