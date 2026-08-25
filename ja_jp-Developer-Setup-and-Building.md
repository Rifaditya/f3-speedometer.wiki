# 開発環境のセットアップとビルド

このガイドでは、開発者向けの開発環境構築、ビルド手順、自動テスト実行方法を解説します。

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

## 🔗 関連ページ

* [[パッケージ構成と Mixin|ja_jp-Architecture-and-Mixins]]
* [[API とアドオン統合|ja_jp-API-and-Addon-Integration]]
* [[バージョン互換性とライフサイクル|ja_jp-Version-Compatibility]]
