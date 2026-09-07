# F3-Debug-Bildschirm Integration

Diese Seite dokumentiert, wie sich der **Geschwindigkeitsmesser** über `DebugScreenEntries` und `DebugScreenEntryList` in die F3-Rendering-Pipeline integriert.

---

## 📊 F3-Debug-Integration Infobox

| Property | Value |
| :--- | :--- |
| **Speedometer Registry Key** | `Identifier.withDefaultNamespace("speedometer")` |
| **Native Vanilla Key** | `Identifier.withDefaultNamespace("player_speed")` |
| **Interface Implemented** | `net.minecraft.client.gui.components.debug.DebugScreenEntry` |
| **Mixin Target 1** | `net.minecraft.client.gui.components.debug.DebugScreenEntries` |
| **Mixin Target 2** | `net.minecraft.client.gui.components.debug.DebugScreenEntryList` |
| **Default Display State** | `DebugScreenEntryStatus.IN_OVERLAY` |

---

## 🏗 Architekturdiagramm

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
   Speedometer-ID                                  Spielergeschwindigkeits-ID
        |                                               |
 DebugEntrySpeedometer                     DebugEntryPlayerSpeedWrapper
   (Separate Zeile)                           (Zusammengefasste Zeile)
```

---

## ⚙️ Registrierungsablauf

1. **Statische Klassenlade-Injektion (`DebugScreenEntriesMixin`)**:
   Während der Initialisierung (`<clinit>`) von `DebugScreenEntries` ruft Speedometer die private Methode `register` auf, um `speedometer` zur Vanilla-Registry hinzuzufügen.
2. **Standardstatus-Initialisierung (`DebugScreenEntryListMixin`)**:
   Beim Ausführen von `DebugScreenEntryList.rebuildCurrentList()` prüft Speedometer, ob `speedometer` vorhanden ist, und registriert es andernfalls als `IN_OVERLAY`.
3. **Spy Wrapper Replacement**:
   Falls Vanilla `player_speed` nativ registriert (z. B. ab Minecraft 26.3+), ersetzt `DebugScreenEntriesMixin` das Vanilla-Objekt durch unseren `DebugEntryPlayerSpeedWrapper`.

---

## 🔗 Verwandte Seiten

* [[Intelligente Konsolidierung & Layouts|de_de-Smart-Consolidation-and-Layouts]]
* [[Architektur & Mixin-Übersicht|de_de-Architecture-and-Mixins]]
* [[API & Addon-Integration|de_de-API-and-Addon-Integration]]
