# Compatibilité des versions et cycle de vie

Cette page documente la matrice de compatibilité des versions de Minecraft et l'historique des versions.

> 📌 **Avertissement sur le code source du dépôt** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, qui peut inclure des fonctionnalités non publiées sur CurseForge et Modrinth.

---

## 📊 Tableau de compatibilité Minecraft

| Version de Minecraft | Version de Speedometer | Tag de build | Statut du support | JDK principal |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | Ancienne version | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | Ancienne version | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | Ancienne version | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | Version initiale | JDK 25 |

---

## 🔒 Spécification des limites de dépendances (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 Évolution des versions et notes de migration

1. **v1.0.0 – Version initiale** : Affichage natif de la vitesse du joueur en blocs par seconde (b/s) dans l'écran F3.
2. **v1.1.0 – Alignement sur le moteur vanilla** : Passage des calculs de delta personnalisés à l'API native `Entity.getKnownSpeed()`.
3. **v1.2.1 – Fusion intelligente** : Implémentation du modèle d'encapsulation `DebugEntryPlayerSpeedWrapper`.
4. **v1.2.12 – Localisation universelle** : Prise en charge intégrale de la traduction en 10 langues.

---

## 🔗 Pages associées

* [[Guide Minecraft 26.2|fr_fr-Minecraft-26.2-Guide]]
* [[Architecture et Mixins|fr_fr-Architecture-and-Mixins]]
