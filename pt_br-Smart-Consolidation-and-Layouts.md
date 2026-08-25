# Consolidação Inteligente e Layouts

Esta página explica como o **Velocímetro** gerencia os layouts e a consolidação inteligente de linhas no F3.

---

## 📊 Layout Matrix Infobox

| `player_speed` Status | `speedometer` Status | Rendered F3 Line Output | Mode Name |
| :--- | :--- | :--- | :--- |
| **Enabled** (`Na Sobreposição (In Overlay)`) | **Enabled** (`Na Sobreposição (In Overlay)`) | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` | **Modo de Consolidação Inteligente** |
| **OFF** (`Desativado (OFF)`) | **Enabled** (`Na Sobreposição (In Overlay)`) | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` | **Modo Velocímetro Autônomo** |
| **Enabled** (`Na Sobreposição (In Overlay)`) | **OFF** (`Desativado (OFF)`) | `Speed: 0.215 blocks/tick` | **Modo Vanilla Puro** |
| **OFF** (`Desativado (OFF)`) | **OFF** (`Desativado (OFF)`) | *(Line Hidden)* | **Modo Desativado** |

---

## ⚙️ How to Toggle Options (`F3 + F6`)

1. Press **`F3 + F6`** while in game to open the vanilla **F3 Debug Options Screen**.
2. Scroll to locate `speedometer` and `player_speed`.
3. Click to cycle the display status for each entry:
   - `Sempre (Always)`: Always rendered regardless of general overlay toggles.
   - `Na Sobreposição (In Overlay)`: Rendered whenever F3 debug overlay is active.
   - `Desativado (OFF)`: Completely hidden from the F3 screen.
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

* [[Integração com a Tela de Depuração F3|pt_br-F3-Debug-Integration]]
* [[Formatação Dinâmica do HUD|pt_br-Dynamic-HUD-Formatting]]
* [[Configuração e Opções|pt_br-Configuration]]
