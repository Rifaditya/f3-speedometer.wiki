# バージョン互換性とライフサイクル

このページでは、対応 Minecraft バージョンとバージョンの進化履歴を解説します。

> 📌 **リポジトリソースコードに関する免責事項**: このWikiのドキュメントは**リポジトリ内の最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されていない開発中機能が含まれる場合があります。

---

## 📊 Minecraft 互換性マトリクス

| Minecraft バージョン | Speedometer バージョン | ビルドタグ | サポート状態 | 主要 JDK |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | 過去のリリース | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | 過去のリリース | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | 過去のリリース | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | 初回リリース | JDK 25 |

---

## 🔒 依存関係境界の仕様 (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 バージョン進化と移行ノート

1. **v1.0.0 – 初回リリース**：秒あたりブロック数 (b/s) でプレイヤー速度を描画するネイティブ F3 デバッグオーバーレイ。
2. **v1.1.0 – バニラエンジン準拠**：独自の物理デルタ計算から Minecraft ネイティブの `Entity.getKnownSpeed()` API へ移行。
3. **v1.2.1 – スマート統合**：`DebugEntryPlayerSpeedWrapper` ラッパーパターンを導入。
4. **v1.2.12 – ユニバーサルローカライゼーション**：10 言語にわたる完全な翻訳サポート。

---

## 🔗 関連ページ

* [[Minecraft 26.2 ガイド|ja_jp-Minecraft-26.2-Guide]]
* [[パッケージ構成と Mixin|ja_jp-Architecture-and-Mixins]]
