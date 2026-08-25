# Minecraft 26.2 ガイド

**スピードメーター** の主要リリースは **Minecraft 26.2** を対象とし、**JDK 25**、**Loom 1.15+**、**Fabric Loader 0.15.0+** でコンパイルされています。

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

## 🔗 関連ページ

* [[バージョン互換性とライフサイクル|ja_jp-Version-Compatibility]]
* [[スマート統合とレイアウト設定|ja_jp-Smart-Consolidation-and-Layouts]]
* [[開発環境のセットアップとビルド|ja_jp-Developer-Setup-and-Building]]
