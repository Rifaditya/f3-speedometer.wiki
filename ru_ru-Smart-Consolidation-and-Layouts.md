# Умное объединение и макеты

На этой странице объясняется, как **Спидометр** управляет макетами оверлея и механизмом умного объединения строк в экране F3.

---

## 📊 Layout Matrix Infobox

| `player_speed` Status | `speedometer` Status | Rendered F3 Line Output | Mode Name |
| :--- | :--- | :--- | :--- |
| **Enabled** (`В оверлее (In Overlay)`) | **Enabled** (`В оверлее (In Overlay)`) | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` | **Режим умного объединения** |
| **OFF** (`Выкл (OFF)`) | **Enabled** (`В оверлее (In Overlay)`) | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` | **Автономный режим спидометра** |
| **Enabled** (`В оверлее (In Overlay)`) | **OFF** (`Выкл (OFF)`) | `Speed: 0.215 blocks/tick` | **Ванильный режим** |
| **OFF** (`Выкл (OFF)`) | **OFF** (`Выкл (OFF)`) | *(Line Hidden)* | **Отключено** |

---

## ⚙️ How to Toggle Options (`F3 + F6`)

1. Press **`F3 + F6`** while in game to open the vanilla **F3 Debug Options Screen**.
2. Scroll to locate `speedometer` and `player_speed`.
3. Click to cycle the display status for each entry:
   - `Всегда (Always)`: Always rendered regardless of general overlay toggles.
   - `В оверлее (In Overlay)`: Rendered whenever F3 debug overlay is active.
   - `Выкл (OFF)`: Completely hidden from the F3 screen.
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

## 🔗 Связанные страницы

* [[Интеграция с экраном отладки F3|ru_ru-F3-Debug-Integration]]
* [[Динамическое форматирование HUD|ru_ru-Dynamic-HUD-Formatting]]
* [[Настройка и параметры|ru_ru-Configuration]]
