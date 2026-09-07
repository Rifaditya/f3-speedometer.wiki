# HUD-Ausgabe & Diagnose

Diese Seite schlüsselt die gerenderten HUD-Textausgabeformate detailliert auf.

---

## 📊 HUD-Ausgabe Infobox

| Anzeigemodus | Gerendertes Zeilenformat |
| :--- | :--- |
| **Intelligente Zusammenführung** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **Einzelnes Speedometer** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **Stillstand / Ruhe** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 Zeilenelement-Aufschlüsselung

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **Gesamtgeschwindigkeit (`Speed: 4.30 b/s`)**: Vollständige 3D-Geschwindigkeit ($X, Y, Z$) in Blöcken pro Sekunde.
2. **Einheitenbeschriftung (`b/s`)**: Blöcke pro Sekunde ($20.0\text{ Ticks} = 1.0\text{ Sekunde}$).
3. **Horizontale Komponente (`H: 4.30`)**: Bodengeschwindigkeit auf der $X/Z$-Ebene.
4. **Vertikale Komponente (`V: 0.00`)**: Vertikale Geschwindigkeit entlang der $Y$-Achse.

---

## 🔗 Verwandte Seiten

* [[Intelligente Konsolidierung & Layouts|de_de-Smart-Consolidation-and-Layouts]]
* [[Geschwindigkeitsmathematik & Vektoren|de_de-Velocity-Math-and-Vectors]]
* [[Dynamische HUD-Formatierung|de_de-Dynamic-HUD-Formatting]]
