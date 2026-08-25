# Integración con Pantalla de Depuración F3

Esta página documenta cómo **Velocímetro** se integra en el pipeline de renderizado de depuración F3 usando `DebugScreenEntries` y `DebugScreenEntryList`.

---

## 📊 F3 Debug Integration Infobox

| Property | Value |
| :--- | :--- |
| **Speedometer Registry Key** | `Identifier.withDefaultNamespace("speedometer")` |
| **Native Vanilla Key** | `Identifier.withDefaultNamespace("player_speed")` |
| **Interface Implemented** | `net.minecraft.client.gui.components.debug.DebugScreenEntry` |
| **Mixin Target 1** | `net.minecraft.client.gui.components.debug.DebugScreenEntries` |
| **Mixin Target 2** | `net.minecraft.client.gui.components.debug.DebugScreenEntryList` |
| **Default Display State** | `DebugScreenEntryStatus.IN_OVERLAY` |

---

## 🏗 Architecture Diagram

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
   Speedometer ID                                  Player Speed ID
        |                                               |
 DebugEntrySpeedometer                     DebugEntryPlayerSpeedWrapper
   (Standalone Line)                         (Consolidated Line)
```

---

## ⚙️ Registration Workflow

1. **Static Class Loading Injection (`DebugScreenEntriesMixin`)**:
   During tail initialization (`<clinit>`) of `DebugScreenEntries`, Speedometer invokes the private static `register` method to add `speedometer` to vanilla's entry registry (`ENTRIES_BY_ID`).
2. **Default Status Initialization (`DebugScreenEntryListMixin`)**:
   When `DebugScreenEntryList.rebuildCurrentList()` executes, Speedometer verifies if `speedometer` exists in `allStatuses`. If absent, it automatically registers `speedometer` with `DebugScreenEntryStatus.IN_OVERLAY`.
3. **Spy Wrapper Replacement**:
   If vanilla natively registers `player_speed` (e.g. in Minecraft 26.3+), `DebugScreenEntriesMixin` replaces vanilla's `DebugScreenEntry` object in `ENTRIES_BY_ID` with our `DebugEntryPlayerSpeedWrapper`.

---

## 🔗 Páginas relacionadas

* [[Consolidación Inteligente y Diseños|es_es-Smart-Consolidation-and-Layouts]]
* [[Arquitectura y Mixins|es_es-Architecture-and-Mixins]]
* [[API e Integración de Addons|es_es-API-and-Addon-Integration]]
