# 進捗システムへの統合

このページでは、進捗システムへの統合方針（純粋なクライアント MOD として不要な進捗は追加しない設計）を解説します。

---

## 📊 Advancement System Infobox

| Property | Details |
| :--- | :--- |
| **Custom Advancements** | None (Intentionally Omitted by Design) |
| **Advancement Framework** | Vanilla Minecraft Advancement System |
| **Mod Category** | Pure Client-Side Diagnostic Utility |
| **Data Pack Hooks** | None Required |

---

## 💡 System Design & Vanilla Reliance

* Speedometer **does not add custom advancement JSONs** or achievement trees.
* Relies entirely on vanilla achievements without altering gameplay progression.
* Runs purely on the client side without affecting server world saves.

---

## 🔗 関連ページ

* [[ゲームルール (GameRules)|ja_jp-GameRules]]
* [[コマンド統合|ja_jp-Commands]]
* [[スピードメーター Wiki ポータル|ja_jp-Home]]
