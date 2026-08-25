# バージョン互換性とライフサイクル

このページでは、対応 Minecraft バージョンとバージョンの進化履歴を解説します。

> 📌 **リポジトリソースコードに関する免責事項**: このWikiのドキュメントは**リポジトリ内の最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されていない開発中機能が含まれる場合があります。

---

## 📊 Minecraft Compatibility Matrix

| Minecraft Version | Speedometer Version | Build Tag | Support Status | Primary JDK |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | Legacy Release | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | Legacy Release | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | Legacy Release | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | Initial Release | JDK 25 |

---

## 🔒 Dependency Bounds Specification (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 Version Evolution & Migration Notes

1. **v1.0.0 – Initial Release**: Native F3 debug overlay rendering player speed in blocks per second (b/s).
2. **v1.1.0 – Vanilla Engine Alignment**: Migrated from custom physics delta calculations to Minecraft's native `Entity.getKnownSpeed()` API.
3. **v1.2.1 – Smart Consolidation**: Introduced `DebugEntryPlayerSpeedWrapper` spy-wrapper pattern.
4. **v1.2.12 – Universal Localization**: Complete translation support across 10 languages.

---

## 🔗 関連ページ

* [[Minecraft 26.2 ガイド|ja_jp-Minecraft-26.2-Guide]]
* [[パッケージ構成と Mixin|ja_jp-Architecture-and-Mixins]]
