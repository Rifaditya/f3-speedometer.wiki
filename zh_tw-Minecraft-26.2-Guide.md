# Minecraft 26.2 指南

**速度計 (Speedometer)** 的主要發布版本針對 **Minecraft 26.2**，使用 **JDK 25**、**Loom 1.15+** 與 **Fabric Loader 0.15.0+** 編譯。

---

## 📋 版本元資料資訊框

| Parameter | Specification |
| :--- | :--- |
| **Minecraft Target** | **26.2** |
| **Mod Version Tag** | `1.2.12+26.2` |
| **Jar Naming Convention** | `speedometer-1.2.12+26.2.jar` |
| **Fabric Loader Bounds** | `>=0.15.0` |
| **Minecraft Dependency Bounds** | `>=26.2` |
| **Java Toolchain Target** | **Java 25** |
| **Fabric API Required?** | **No (100% Zero-Dependency)** |

---

## ⚡ Minecraft 26.2 核心特性

1. **原生 F3 除錯螢幕註冊**：在 `DebugScreenEntries` 中註冊為 `speedometer`。
2. **動態鍵位管理 (`F3 + F6`)**：在 `Always`（一律顯示）、`In Overlay`（在覆蓋層顯示）與 `OFF`（關閉）間切換。
3. **智慧行合併**：自動與原版 `player_speed` 合併為一行。

---

## ⚙️ 安裝設定說明

1. 確保已為 Minecraft 26.2 安裝 **Fabric Loader** (`0.15.0+`)。
2. Download `speedometer-1.2.12+26.2.jar`.
3. 將編譯好的 `.jar` 檔案放入 `.minecraft/mods/` 目錄。
4. 啟動遊戲並按下 **`F3`** (或 **`F3 + F6`** 調整)。

---

## 🔗 相關頁面

* [[版本相容性與生命週期|zh_tw-Version-Compatibility]]
* [[智慧合併與佈局配置|zh_tw-Smart-Consolidation-and-Layouts]]
* [[開發者環境建置與編譯|zh_tw-Developer-Setup-and-Building]]
