# Minecraft 26.2 가이드

**속도계**의 기본 릴리스 빌드는 **Minecraft 26.2**를 대상으로 하며, **JDK 25**, **Loom 1.15+**, **Fabric Loader 0.15.0+**로 컴파일되었습니다.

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

## 🔗 관련 페이지

* [[버전 호환성 및 수명 주기|ko_kr-Version-Compatibility]]
* [[스마트 통합 및 레이아웃 설정|ko_kr-Smart-Consolidation-and-Layouts]]
* [[개발자 환경 설정 및 빌드|ko_kr-Developer-Setup-and-Building]]
