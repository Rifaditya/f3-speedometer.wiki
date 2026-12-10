# スピードメーター Wiki ポータル

🇯🇵 **日本語** | [[🇺🇸 English|Home]]

公式 **スピードメーター (Speedometer)** Wiki へようこそ！Speedometer は、Minecraft の F3 デバッグ画面にプレイヤーやエンティティのリアルタイム移動速度を **ブロック/秒 (b/s)** で直接表示する、軽量で **100% 外部依存関係ゼロ** の Fabric クライアント MOD です。

> 📌 **リポジトリソースコードに関する免責事項**: このWikiのドキュメントは**リポジトリ内の最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されていない開発中機能が含まれる場合があります。

---

## 📊 MOD 概要インフォボックス

| Property | Details |
| :--- | :--- |
| **Mod Name** | スピードメーター (`Speedometer`) |
| **Mod ID** | `speedometer` |
| **Collection Track** | **Vanilla Outsider Collection** |
| **Target Minecraft Version** | **26.2** (`>=26.2-`) |
| **Environment** | **Client-Side Only** (`client`) |
| **Dependencies** | **Fabric Loader** (`>=0.15.0`) |
| **ライセンス** | **Dasik Source-on-Request License (DSRL v1.0)** |
| **Author / Developer** | **Dasik (Rifaditya)** |

---

## 💡 設計理念と目的

バニラの Minecraft では、移動計算は 1 tick 単位で行われます (20 ticks = 1 秒)。Minecraft 26.3+ ではバニラにも `blocks/tick` を表示する `player_speed` が追加されましたが、プレイヤーは通常 **ブロック/秒 (b/s)** を直感的な単位として使用します。

**スピードメーター (Speedometer)** はバニラの美観を保ちながらこのギャップを埋めます：

1. **Zero External Dependencies**: Fabric Loader 以外の追加ライブラリは一切不要です。
2. **Native F3 Registration**: Minecraft 26.2+ の `DebugScreenEntries` エンジンに直接登録されます。
3. **Smart Consolidation**: バニラ 26.3+ の `player_speed` 行と賢く 1 行に統合します。
4. **Detailed Vector Breakdown**: 合計 3D 速度、水平地上速度 (**H**)、垂直速度 (**V**) を分離表示します。

---

## 📦 対応Minecraftバージョン

* [[Minecraft 26.2 ガイド|ja_jp-Minecraft-26.2-Guide]]
* [[バージョン互換性とライフサイクル|ja_jp-Version-Compatibility]]

---

## 🎮 プレイヤー＆機能ガイド

* [[速度計算の数学とベクトル|ja_jp-Velocity-Math-and-Vectors]]
* [[F3 デバッグ画面への統合|ja_jp-F3-Debug-Integration]]
* [[スマート統合とレイアウト設定|ja_jp-Smart-Consolidation-and-Layouts]]
* [[乗り物と騎乗の物理演算|ja_jp-Vehicle-and-Riding-Physics]]
* [[動的 HUD フォーマット|ja_jp-Dynamic-HUD-Formatting]]
* [[カメラとエンティティの追跡|ja_jp-Camera-and-Entity-Tracking]]
* [[静止時速度のアーティファクト修正|ja_jp-Ground-Rest-Fixes]]
* [[進捗システムへの統合|ja_jp-Advancements]]
* [[ゲームルール (GameRules)|ja_jp-GameRules]]
* [[コマンド統合|ja_jp-Commands]]
* [[設定とオプション|ja_jp-Configuration]]
* [[HUD 表示と診断|ja_jp-HUD-and-Diagnostics]]

---

## 💻 開発者＆技術リファレンス

* [[開発環境のセットアップとビルド|ja_jp-Developer-Setup-and-Building]]
* [[パッケージ構成と Mixin|ja_jp-Architecture-and-Mixins]]
* [[API とアドオン統合|ja_jp-API-and-Addon-Integration]]
* [[ゼロ依存アーキテクチャ設計|ja_jp-Zero-Dependency-Design]]
* [[パフォーマンスとレンダリング負荷|ja_jp-Performance-and-Rendering]]
* [[トラブルシューティングとよくある質問|ja_jp-Troubleshooting-and-FAQ]]
