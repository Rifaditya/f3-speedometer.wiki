# Minecraft 26.2 指南

**速度计 (Speedometer)** 的主要发布版本针对 **Minecraft 26.2**，使用 **JDK 25**、**Loom 1.15+** 和 **Fabric Loader 0.15.0+** 编译。

---

## 📋 Version Metadata Infobox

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

## ⚡ Core Features in Minecraft 26.2

1. **Native F3 Debug Screen Registration**: Registered as `speedometer` in `DebugScreenEntries`.
2. **Dynamic Keybinding Administration (`F3 + F6`)**: Toggle between `Always`, `In Overlay`, and `OFF`.
3. **Smart Line Consolidation**: Automatically unifies with vanilla `player_speed`.

---

## ⚙️ Installation Instructions

1. Ensure **Fabric Loader** (`0.15.0+`) is installed for Minecraft 26.2.
2. Download `speedometer-1.2.12+26.2.jar`.
3. Place the `.jar` file into your `.minecraft/mods/` directory.
4. Launch the game and press **`F3`** (or **`F3 + F6`**).

---

## 🔗 相关页面

* [[版本兼容性与生命周期|zh_cn-Version-Compatibility]]
* [[智能合并与布局配置|zh_cn-Smart-Consolidation-and-Layouts]]
* [[开发者环境搭建与编译|zh_cn-Developer-Setup-and-Building]]
