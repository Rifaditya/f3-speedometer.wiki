# Consolidación Inteligente y Diseños

Esta página explica cómo **Velocímetro** gestiona los diseños de overlay y la consolidación inteligente de líneas en la pantalla F3.

---

## 📊 Layout Matrix Infobox

| `player_speed` Status | `speedometer` Status | Rendered F3 Line Output | Mode Name |
| :--- | :--- | :--- | :--- |
| **Enabled** (`En Overlay (In Overlay)`) | **Enabled** (`En Overlay (In Overlay)`) | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` | **Modo de Consolidación Inteligente** |
| **OFF** (`Desactivado (OFF)`) | **Enabled** (`En Overlay (In Overlay)`) | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` | **Modo Velocímetro Independiente** |
| **Enabled** (`En Overlay (In Overlay)`) | **OFF** (`Desactivado (OFF)`) | `Speed: 0.215 blocks/tick` | **Modo Vanilla Puro** |
| **OFF** (`Desactivado (OFF)`) | **OFF** (`Desactivado (OFF)`) | *(Line Hidden)* | **Modo Desactivado** |

---

## ⚙️ How to Toggle Options (`F3 + F6`)

1. Press **`F3 + F6`** while in game to open the vanilla **F3 Debug Options Screen**.
2. Scroll to locate `speedometer` and `player_speed`.
3. Click to cycle the display status for each entry:
   - `Siempre (Always)`: Always rendered regardless of general overlay toggles.
   - `En Overlay (In Overlay)`: Rendered whenever F3 debug overlay is active.
   - `Desactivado (OFF)`: Completely hidden from the F3 screen.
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

## 🔗 Páginas relacionadas

* [[Integración con Pantalla de Depuración F3|es_es-F3-Debug-Integration]]
* [[Formateo Dinámico de HUD|es_es-Dynamic-HUD-Formatting]]
* [[Configuración y Opciones|es_es-Configuration]]
