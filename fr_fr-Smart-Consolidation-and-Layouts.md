# Consolidation intelligente et dispositions

Cette page explique comment le **Compteur de vitesse** gère la consolidation intelligente des lignes sur l'écran F3.

---

## 📊 Layout Matrix Infobox

| `player_speed` Status | `speedometer` Status | Rendered F3 Line Output | Mode Name |
| :--- | :--- | :--- | :--- |
| **Enabled** (`Dans l'overlay (In Overlay)`) | **Enabled** (`Dans l'overlay (In Overlay)`) | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` | **Mode de consolidation intelligente** |
| **OFF** (`Désactivé (OFF)`) | **Enabled** (`Dans l'overlay (In Overlay)`) | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` | **Mode Compteur de vitesse autonome** |
| **Enabled** (`Dans l'overlay (In Overlay)`) | **OFF** (`Désactivé (OFF)`) | `Speed: 0.215 blocks/tick` | **Mode Vanilla pur** |
| **OFF** (`Désactivé (OFF)`) | **OFF** (`Désactivé (OFF)`) | *(Line Hidden)* | **Mode désactivé** |

---

## ⚙️ How to Toggle Options (`F3 + F6`)

1. Press **`F3 + F6`** while in game to open the vanilla **F3 Debug Options Screen**.
2. Scroll to locate `speedometer` and `player_speed`.
3. Click to cycle the display status for each entry:
   - `Toujours (Always)`: Always rendered regardless of general overlay toggles.
   - `Dans l'overlay (In Overlay)`: Rendered whenever F3 debug overlay is active.
   - `Désactivé (OFF)`: Completely hidden from the F3 screen.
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

## 🔗 Pages associées

* [[Intégration à l'écran de débogage F3|fr_fr-F3-Debug-Integration]]
* [[Formatage dynamique du HUD|fr_fr-Dynamic-HUD-Formatting]]
* [[Configuration et options|fr_fr-Configuration]]
