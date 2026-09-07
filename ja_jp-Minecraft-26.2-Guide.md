# Minecraft 26.2 ガイド

**スピードメーター** の主要リリースは **Minecraft 26.2** を対象とし、**JDK 25**、**Loom 1.15+**、**Fabric Loader 0.15.0+** でコンパイルされています。

---

## 📋 バージョンメタデータインフォボックス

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

## ⚡ Minecraft 26.2 におけるコア機能

1. **ネイティブ F3 デバッグ画面登録**：`DebugScreenEntries` に `speedometer` として登録。
2. **動的キーバインド管理 (`F3 + F6`)**：`Always`（常時表示）、`In Overlay`（オーバーレイ内表示）、`OFF`（無効）を切り替え。
3. **スマート行統合**：バニラの `player_speed` と自動で 1 行に統合。

---

## ⚙️ インストール手順

1. Minecraft 26.2 用の **Fabric Loader** (`0.15.0+`) がインストールされていることを確認します。
2. Download `speedometer-1.2.12+26.2.jar`.
3. 作成された `.jar` ファイルを `.minecraft/mods/` ディレクトリに配置します。
4. ゲームを起動し、**`F3`** (または **`F3 + F6`**) を押します。

---

## 🔗 関連ページ

* [[バージョン互換性とライフサイクル|ja_jp-Version-Compatibility]]
* [[スマート統合とレイアウト設定|ja_jp-Smart-Consolidation-and-Layouts]]
* [[開発環境のセットアップとビルド|ja_jp-Developer-Setup-and-Building]]
