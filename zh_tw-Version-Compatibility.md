# 版本相容性與生命週期

本頁面記錄了 **速度計 (Speedometer)** 的 Minecraft 版本支援矩陣、依賴範圍以及版本演進歷史。

> 📌 **倉庫原始碼聲明**：本 Wiki 中的文件反映了**程式碼倉庫當前的最新原始碼狀態**，可能包含尚未在 CurseForge 和 Modrinth 上發布的開發中功能或最新提交。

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

## 🔗 相關頁面

* [[Minecraft 26.2 指南|zh_tw-Minecraft-26.2-Guide]]
* [[架構與 Mixin 注入|zh_tw-Architecture-and-Mixins]]
