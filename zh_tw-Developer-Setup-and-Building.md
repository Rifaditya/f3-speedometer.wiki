# 開發者環境建置與編譯

本指南為參與 **速度計 (Speedometer)** 開發的技術貢獻者提供了環境準備、倉庫配置、建置工作流程與自動化測試說明。

---

## 📊 Developer Prerequisites Infobox

| Tool | Version Requirement | Purpose |
| :--- | :--- | :--- |
| **JDK** | **Java 25** (`org.gradle.java.home=E:/JDK25`) | Primary compilation Java Development Kit |
| **Gradle** | **9.3+** | Project build engine |
| **Fabric Loom** | **1.15+** | Minecraft mod development plugin |
| **Fabric Loader** | **0.19.1** | Runtime loader |
| **Minecraft Target** | **26.2** | Decompiled source mapping target |

---

## 🛠 Building from Source

```bash
git clone https://github.com/Rifaditya/f3-speedometer.git
cd f3-speedometer
./gradlew build --no-daemon
```

JAR output path:
```text
build/libs/speedometer-1.2.12+26.2.jar
```

---

## 🧪 Automated Testing Protocol

```bash
./gradlew test --no-daemon
```

---

## 🔗 相關頁面

* [[架構與 Mixin 注入|zh_tw-Architecture-and-Mixins]]
* [[API 與附加模組整合|zh_tw-API-and-Addon-Integration]]
* [[版本相容性與生命週期|zh_tw-Version-Compatibility]]
