# 版本相容性與生命週期

本頁面記錄了 **速度計 (Speedometer)** 的 Minecraft 版本支援矩陣、依賴範圍以及版本演進歷史。

> 📌 **倉庫原始碼聲明**：本 Wiki 中的文件反映了**程式碼倉庫當前的最新原始碼狀態**，可能包含尚未在 CurseForge 和 Modrinth 上發布的開發中功能或最新提交。

---

## 📊 Minecraft 相容性矩陣

| Minecraft 版本 | 速度計版本 | 組建標籤 | 支援狀態 | 主 JDK |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | 舊版釋出 | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | 舊版釋出 | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | 舊版釋出 | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | 初始釋出 | JDK 25 |

---

## 🔒 依賴範圍約束規範 (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 版本演進與遷移備忘

1. **v1.0.0 – 初始釋出**：以每秒方塊數 (b/s) 渲染玩家速度的原生 F3 除錯覆蓋層。
2. **v1.1.0 – 原版引擎對齊**：從自訂物理位移增量計算遷移至 Minecraft 原生 `Entity.getKnownSpeed()` API。
3. **v1.2.1 – 智慧合併**：引入 `DebugEntryPlayerSpeedWrapper` 間諜包裝器模式。
4. **v1.2.12 – 通用在地化**：跨 10 種語言的完整翻譯支援。

---

## 🔗 相關頁面

* [[Minecraft 26.2 指南|zh_tw-Minecraft-26.2-Guide]]
* [[架構與 Mixin 注入|zh_tw-Architecture-and-Mixins]]
