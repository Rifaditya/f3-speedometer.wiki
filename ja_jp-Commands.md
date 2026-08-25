# コマンド統合

このページでは、コマンドの仕様（チャット欄を汚さず `F3 + F6` で完結する設計）を解説します。

---

## 📊 Command System Infobox

| Property | Details |
| :--- | :--- |
| **Brigadier Commands** | None (Intentionally Omitted by Design) |
| **Configuration Interface** | Keybinding (`F3 + F6` Debug Menu) |
| **Permission Level Required** | None (Available to all players) |
| **Server Command Dependencies** | Zero |

---

## 💡 System Design & Keybinding Administration

* Speedometer does not implement chat commands (`/speedometer`).
* All overlay toggles are handled via the native **`F3 + F6` Debug Options Screen**.
* Eliminates chat command clutter and multiplayer permission conflicts.

---

## 🔗 関連ページ

* [[スマート統合とレイアウト設定|ja_jp-Smart-Consolidation-and-Layouts]]
* [[設定とオプション|ja_jp-Configuration]]
* [[ゲームルール (GameRules)|ja_jp-GameRules]]
