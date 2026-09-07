# F3 デバッグ画面への統合

このページでは、**スピードメーター** が `DebugScreenEntries` と `DebugScreenEntryList` を介して F3 レンダリングパイプラインに統合する仕組みを解説します。

---

## 📊 F3 デバッグ統合情報ボックス

| Property | Value |
| :--- | :--- |
| **Speedometer Registry Key** | `Identifier.withDefaultNamespace("speedometer")` |
| **Native Vanilla Key** | `Identifier.withDefaultNamespace("player_speed")` |
| **Interface Implemented** | `net.minecraft.client.gui.components.debug.DebugScreenEntry` |
| **Mixin Target 1** | `net.minecraft.client.gui.components.debug.DebugScreenEntries` |
| **Mixin Target 2** | `net.minecraft.client.gui.components.debug.DebugScreenEntryList` |
| **Default Display State** | `DebugScreenEntryStatus.IN_OVERLAY` |

---

## 🏗 アーキテクチャ図解

```
+----------------------------------------------------------------+
|                     Minecraft F3 Debug Screen                   |
+----------------------------------------------------------------+
                               |
                   DebugScreenEntries.<clinit>()
                               |
                      DebugScreenEntriesMixin
                               |
        +-----------------------+-----------------------+
        |                                               |
   register()                                      put()
   Speedometer 識別子                              プレイヤー速度識別子
        |                                               |
 DebugEntrySpeedometer                     DebugEntryPlayerSpeedWrapper
   (単独行)                                     (統合行)
```

---

## ⚙️ 登録ワークフロー

1. **静的クラスロード注入 (`DebugScreenEntriesMixin`)**：
   `DebugScreenEntries` の静的初期化尾部 (`<clinit>`) で、Speedometer はプライベートな `register` を呼び出して `speedometer` をバニラの一覧 (`ENTRIES_BY_ID`) に登録します。
2. **デフォルト状態初期化 (`DebugScreenEntryListMixin`)**：
   `DebugScreenEntryList.rebuildCurrentList()` が実行される際、Speedometer は `allStatuses` 内の存在を確認し、なければ自動で `IN_OVERLAY` として登録します。
3. **Spy Wrapper Replacement**:
   バニラが `player_speed` をネイティブに登録している場合（Minecraft 26.3+ など）、`DebugScreenEntriesMixin` はバニラのエントリを `DebugEntryPlayerSpeedWrapper` に差し替えます。

---

## 🔗 関連ページ

* [[スマート統合とレイアウト設定|ja_jp-Smart-Consolidation-and-Layouts]]
* [[パッケージ構成と Mixin|ja_jp-Architecture-and-Mixins]]
* [[API とアドオン統合|ja_jp-API-and-Addon-Integration]]
