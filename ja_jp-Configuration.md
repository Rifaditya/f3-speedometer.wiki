# 設定とオプション

このページでは、Minecraft 標準のデバッグオプション画面を用いた設定方法を解説します。

---

## 📊 Configuration Infobox

| 設定システム | 変更方法 |
| :--- | :--- |
| **設定フレームワーク** | バニラ標準 F3 オプション画面 (`DebugScreenEntryList`) |
| **Access Keybinding** | **`F3 + F6`** |
| **ConfigFile Location** | Native `options.txt` |
| **外部依存関係** | **なし** (ModMenu、Cloth Config、YACL すべて不要) |

---

## ⚙️ オプションへのアクセスと調整方法

```text
ゲーム内で F3 + F6 -> F3 オプション -> "speedometer" を探す -> 表示状態を切り替え
```

1. キーボードで **`F3 + F6`** を押し、バニラの **F3 デバッグオプション画面** を開きます。
2. スクロールして `speedometer` を探します。
3. クリックして表示モードを順次切り替えます：
   - **`オーバーレイ内 (In Overlay)`**: Rendered whenever F3 debug overlay is active.
   - **`常に表示 (Always)`**: Continuously rendered on screen regardless of general F3 state.
   - **`オフ (OFF)`**: Completely hidden.
4. **`完了`** をクリックして設定を保存します。

---

## 🔗 関連ページ

* [[スマート統合とレイアウト設定|ja_jp-Smart-Consolidation-and-Layouts]]
* [[HUD 表示と診断|ja_jp-HUD-and-Diagnostics]]
