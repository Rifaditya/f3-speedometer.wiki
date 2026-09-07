# 開発環境のセットアップとビルド

このガイドでは、開発者向けの開発環境構築、ビルド手順、自動テスト実行方法を解説します。

---

## 📊 開発環境前提条件インフォボックス

| 開発ツール | 必要バージョン | 用途 |
| :--- | :--- | :--- |
| **JDK** | **Java 25** (`org.gradle.java.home=E:/JDK25`) | メインコンパイル用 Java 開発キット |
| **Gradle** | **9.3+** | プロジェクトビルドエンジン |
| **Fabric Loom** | **1.15+** | Minecraft Mod 開発用プラグイン |
| **Fabric Loader** | **0.19.1** | 実行時ローダー |
| **対象 Minecraft** | **26.2** | 逆コンパイルソースマッピング対象 |

---

## 🛠 ソースコードからのビルド手順

```bash
git clone https://github.com/Rifaditya/f3-speedometer.git
cd f3-speedometer
./gradlew build --no-daemon
```

JAR 出力パス：
```text
build/libs/speedometer-1.2.12+26.2.jar
```

---

## 🧪 自動テストプロトコル

```bash
./gradlew test --no-daemon
```

---

## 🔗 関連ページ

* [[パッケージ構成と Mixin|ja_jp-Architecture-and-Mixins]]
* [[API とアドオン統合|ja_jp-API-and-Addon-Integration]]
* [[バージョン互換性とライフサイクル|ja_jp-Version-Compatibility]]
