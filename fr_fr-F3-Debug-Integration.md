# Intégration à l'écran de débogage F3

Cette page documente comment le **Compteur de vitesse** s'intègre au pipeline de débogage F3 via `DebugScreenEntries` et `DebugScreenEntryList`.

---

## 📊 Fiche d'intégration au menu F3

| Property | Value |
| :--- | :--- |
| **Speedometer Registry Key** | `Identifier.withDefaultNamespace("speedometer")` |
| **Native Vanilla Key** | `Identifier.withDefaultNamespace("player_speed")` |
| **Interface Implemented** | `net.minecraft.client.gui.components.debug.DebugScreenEntry` |
| **Mixin Target 1** | `net.minecraft.client.gui.components.debug.DebugScreenEntries` |
| **Mixin Target 2** | `net.minecraft.client.gui.components.debug.DebugScreenEntryList` |
| **Default Display State** | `DebugScreenEntryStatus.IN_OVERLAY` |

---

## 🏗 Diagramme d'architecture

```
+----------------------------------------------------------------+
|                     Minecraft F3 Debug Screen                   |
+----------------------------------------------------------------+
                               |
                   DebugScreenEntries.<clinit>()
                               |
                      DebugScreenEntriesMixin
                               |
        +-----------------------+-----------------------+
        |                                               |
   register()                                      put()
   ID Speedometer                                  ID de vitesse du joueur
        |                                               |
 DebugEntrySpeedometer                     DebugEntryPlayerSpeedWrapper
   (Ligne autonome)                          (Ligne fusionnée)
```

---

## ⚙️ Flux de travail d'enregistrement

1. **Injection au chargement de classe statique (`DebugScreenEntriesMixin`)** :
   Lors de l'initialisation (`<clinit>`) de `DebugScreenEntries`, Speedometer appelle la méthode privée `register` pour ajouter `speedometer` au registre (`ENTRIES_BY_ID`).
2. **Initialisation de l'état par défaut (`DebugScreenEntryListMixin`)** :
   Lorsque `DebugScreenEntryList.rebuildCurrentList()` s'exécute, Speedometer vérifie la présence de `speedometer` et l'enregistre par défaut en `IN_OVERLAY`.
3. **Spy Wrapper Replacement**:
   Si vanilla enregistre nativement `player_speed` (ex. Minecraft 26.3+), `DebugScreenEntriesMixin` remplace l'objet vanilla par notre `DebugEntryPlayerSpeedWrapper`.

---

## 🔗 Pages associées

* [[Consolidation intelligente et dispositions|fr_fr-Smart-Consolidation-and-Layouts]]
* [[Architecture et Mixins|fr_fr-Architecture-and-Mixins]]
* [[API et intégration d'addons|fr_fr-API-and-Addon-Integration]]
