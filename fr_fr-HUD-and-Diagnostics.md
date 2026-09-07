# Affichage HUD et diagnostics

Cette page détaille les formats d'affichage du texte HUD générés par le **Compteur de vitesse**.

---

## 📊 Fiche d'affichage à l'écran (HUD)

| Mode d'affichage | Format de ligne affiché |
| :--- | :--- |
| **Ligne fusionnée intelligente** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **Speedometer autonome** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **Immobile / Au repos** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 Décomposition des éléments de ligne

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **Vitesse totale (`Speed: 4.30 b/s`)** : Vitesse 3D complète ($X, Y, Z$) en blocs par seconde.
2. **Unité (`b/s`)** : Blocs par seconde ($20.0\text{ ticks} = 1.0\text{ seconde}$).
3. **Composante horizontale (`H: 4.30`)** : Vitesse au sol sur le plan $X/Z$.
4. **Composante verticale (`V: 0.00`)** : Vitesse de déplacement sur l'axe vertical $Y$.

---

## 🔗 Pages associées

* [[Consolidation intelligente et dispositions|fr_fr-Smart-Consolidation-and-Layouts]]
* [[Mathématiques de vitesse et vecteurs|fr_fr-Velocity-Math-and-Vectors]]
* [[Formatage dynamique du HUD|fr_fr-Dynamic-HUD-Formatting]]
