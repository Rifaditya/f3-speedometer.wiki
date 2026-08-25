# F3 디버그 화면 통합

이 페이지에서는 **속도계**가 `DebugScreenEntries` 및 `DebugScreenEntryList`를 통해 F3 디버그 렌더링 파이프라인에 통합되는 방식을 설명합니다.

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

## 🔗 관련 페이지

* [[스마트 통합 및 레이아웃 설정|ko_kr-Smart-Consolidation-and-Layouts]]
* [[패키지 아키텍처 및 믹스인|ko_kr-Architecture-and-Mixins]]
* [[API 및 애드온 통합|ko_kr-API-and-Addon-Integration]]
