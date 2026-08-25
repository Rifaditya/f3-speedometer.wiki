# Intelligente Konsolidierung & Layouts

Diese Seite erklärt, wie der **Geschwindigkeitsmesser** Overlay-Layouts und die intelligente einzeilige Konsolidierung handhabt.

---

## 📊 Layout Matrix Infobox

| `player_speed` Status | `speedometer` Status | Rendered F3 Line Output | Mode Name |
| :--- | :--- | :--- | :--- |
| **Enabled** (`Im Overlay (In Overlay)`) | **Enabled** (`Im Overlay (In Overlay)`) | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` | **Intelligenter Konsolidierungsmodus** |
| **OFF** (`Aus (OFF)`) | **Enabled** (`Im Overlay (In Overlay)`) | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` | **Eigenständiger Geschwindigkeitsmesser-Modus** |
| **Enabled** (`Im Overlay (In Overlay)`) | **OFF** (`Aus (OFF)`) | `Speed: 0.215 blocks/tick` | **Reiner Vanilla-Modus** |
| **OFF** (`Aus (OFF)`) | **OFF** (`Aus (OFF)`) | *(Line Hidden)* | **Deaktivierter Modus** |

---

## ⚙️ How to Toggle Options (`F3 + F6`)

1. Press **`F3 + F6`** while in game to open the vanilla **F3 Debug Options Screen**.
2. Scroll to locate `speedometer` and `player_speed`.
3. Click to cycle the display status for each entry:
   - `Immer (Always)`: Always rendered regardless of general overlay toggles.
   - `Im Overlay (In Overlay)`: Rendered whenever F3 debug overlay is active.
   - `Aus (OFF)`: Completely hidden from the F3 screen.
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

## 🔗 Verwandte Seiten

* [[F3-Debug-Bildschirm Integration|de_de-F3-Debug-Integration]]
* [[Dynamische HUD-Formatierung|de_de-Dynamic-HUD-Formatting]]
* [[Konfiguration & Optionen|de_de-Configuration]]
