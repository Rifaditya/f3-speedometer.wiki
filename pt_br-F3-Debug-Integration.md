# Integração com a Tela de Depuração F3

Esta página documenta como o **Velocímetro** se integra ao pipeline de renderização F3 via `DebugScreenEntries` e `DebugScreenEntryList`.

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

* [[Consolidação Inteligente e Layouts|pt_br-Smart-Consolidation-and-Layouts]]
* [[Arquitetura e Mixins|pt_br-Architecture-and-Mixins]]
* [[API e Integração de Complementos|pt_br-API-and-Addon-Integration]]
