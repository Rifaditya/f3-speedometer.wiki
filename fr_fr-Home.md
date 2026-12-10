# Portail Wiki du Compteur de vitesse

🇫🇷 **Français** | [[🇺🇸 English|Home]]

Bienvenue sur le Wiki officiel du **Compteur de vitesse (Speedometer)** ! Speedometer est un mod client léger pour Minecraft Fabric avec **100% zéro dépendance externe**, conçu pour afficher la vitesse en **blocs par seconde (b/s)** directement dans l'écran de débogage F3.

> 📌 **Avertissement sur le code source du dépôt** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, qui peut inclure des fonctionnalités non publiées sur CurseForge et Modrinth.

---

## 📊 Infobox récapitulative du mod

| Property | Details |
| :--- | :--- |
| **Mod Name** | Compteur de vitesse (`Speedometer`) |
| **Mod ID** | `speedometer` |
| **Collection Track** | **Vanilla Outsider Collection** |
| **Target Minecraft Version** | **26.2** (`>=26.2-`) |
| **Environment** | **Client-Side Only** (`client`) |
| **Dependencies** | **Fabric Loader** (`>=0.15.0`) |
| **Licence** | **Dasik Source-on-Request License (DSRL v1.0)** |
| **Author / Developer** | **Dasik (Rifaditya)** |

---

## 💡 Philosophie de conception et objectif

Dans Minecraft vanilla, les déplacements sont calculés par tick (20 ticks = 1 seconde). En 26.3+, la ligne `player_speed` a été introduite en `blocs/tick`. Cependant, les joueurs mesurent naturellement la vitesse en **blocs par seconde (b/s)**.

Le **Compteur de vitesse (Speedometer)** comble cet écart tout en respectant l'esthétique vanilla :

1. **Zero External Dependencies**: Fabric Loader 以外の追加ライブラリは一切不要です。
2. **Native F3 Registration**: Minecraft 26.2+ の `DebugScreenEntries` エンジンに直接登録されます。
3. **Smart Consolidation**: バニラ 26.3+ の `player_speed` 行と賢く 1 行に統合します。
4. **Detailed Vector Breakdown**: 合計 3D 速度、水平地上速度 (**H**)、垂直速度 (**V**) を分離表示します。

---

## 📦 Versions Minecraft supportées

* [[Guide Minecraft 26.2|fr_fr-Minecraft-26.2-Guide]]
* [[Compatibilité des versions et cycle de vie|fr_fr-Version-Compatibility]]

---

## 🎮 Guides du joueur et fonctionnalités

* [[Mathématiques de vitesse et vecteurs|fr_fr-Velocity-Math-and-Vectors]]
* [[Intégration à l'écran de débogage F3|fr_fr-F3-Debug-Integration]]
* [[Consolidation intelligente et dispositions|fr_fr-Smart-Consolidation-and-Layouts]]
* [[Physique des véhicules et montures|fr_fr-Vehicle-and-Riding-Physics]]
* [[Formatage dynamique du HUD|fr_fr-Dynamic-HUD-Formatting]]
* [[Suivi de caméra et d'entités|fr_fr-Camera-and-Entity-Tracking]]
* [[Correction de vitesse à l'arrêt|fr_fr-Ground-Rest-Fixes]]
* [[Intégration des progrès|fr_fr-Advancements]]
* [[Règles de jeu (GameRules)|fr_fr-GameRules]]
* [[Commandes|fr_fr-Commands]]
* [[Configuration et options|fr_fr-Configuration]]
* [[Affichage HUD et diagnostics|fr_fr-HUD-and-Diagnostics]]

---

## 💻 Référence technique et développeur

* [[Environnement développeur et compilation|fr_fr-Developer-Setup-and-Building]]
* [[Architecture et Mixins|fr_fr-Architecture-and-Mixins]]
* [[API et intégration d'addons|fr_fr-API-and-Addon-Integration]]
* [[Conception sans dépendance externe|fr_fr-Zero-Dependency-Design]]
* [[Performance et rendu|fr_fr-Performance-and-Rendering]]
* [[Dépannage et FAQ|fr_fr-Troubleshooting-and-FAQ]]
