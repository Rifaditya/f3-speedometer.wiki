# Compatibilité des versions et cycle de vie

Cette page documente la matrice de compatibilité des versions de Minecraft et l'historique des versions.

> 📌 **Avertissement sur le code source du dépôt** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, qui peut inclure des fonctionnalités non publiées sur CurseForge et Modrinth.

---

## 📊 Minecraft Compatibility Matrix

| Minecraft Version | Speedometer Version | Build Tag | Support Status | Primary JDK |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | Legacy Release | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | Legacy Release | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | Legacy Release | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | Initial Release | JDK 25 |

---

## 🔒 Dependency Bounds Specification (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 Version Evolution & Migration Notes

1. **v1.0.0 – Initial Release**: Native F3 debug overlay rendering player speed in blocks per second (b/s).
2. **v1.1.0 – Vanilla Engine Alignment**: Migrated from custom physics delta calculations to Minecraft's native `Entity.getKnownSpeed()` API.
3. **v1.2.1 – Smart Consolidation**: Introduced `DebugEntryPlayerSpeedWrapper` spy-wrapper pattern.
4. **v1.2.12 – Universal Localization**: Complete translation support across 10 languages.

---

## 🔗 Pages associées

* [[Guide Minecraft 26.2|fr_fr-Minecraft-26.2-Guide]]
* [[Architecture et Mixins|fr_fr-Architecture-and-Mixins]]
