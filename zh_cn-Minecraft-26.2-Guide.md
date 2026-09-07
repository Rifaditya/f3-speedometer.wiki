# Minecraft 26.2 指南

**速度计 (Speedometer)** 的主要发布版本针对 **Minecraft 26.2**，使用 **JDK 25**、**Loom 1.15+** 和 **Fabric Loader 0.15.0+** 编译。

---

## 📋 版本元数据信息框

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

1. **原生 F3 调试屏幕注册**：在 `DebugScreenEntries` 中注册为 `speedometer`。
2. **动态键位管理 (`F3 + F6`)**：在 `Always`（始终显示）、`In Overlay`（在覆盖层显示）与 `OFF`（关闭）间切换。
3. **智能行合并**：自动与原版 `player_speed` 合并为一行。

---

## ⚙️ 安装配置说明

1. 确保已为 Minecraft 26.2 安装 **Fabric Loader** (`0.15.0+`)。
2. Download `speedometer-1.2.12+26.2.jar`.
3. 将编译好的 `.jar` 文件放入 `.minecraft/mods/` 目录。
4. 启动游戏并按下 **`F3`** (或 **`F3 + F6`** 调整)。

---

## 🔗 相关页面

* [[版本兼容性与生命周期|zh_cn-Version-Compatibility]]
* [[智能合并与布局配置|zh_cn-Smart-Consolidation-and-Layouts]]
* [[开发者环境搭建与编译|zh_cn-Developer-Setup-and-Building]]
