# ゲームルール (GameRules)

このページでは、ゲームルールの仕様（クライアント単体動作でサーバーに干渉しない設計）を解説します。

---

## 📊 GameRule System Infobox

| Property | Details |
| :--- | :--- |
| **Namespaced GameRules** | None (Intentionally Omitted by Design) |
| **Server State Modification** | Zero (Pure Client-Side Mod) |
| **Multiplayer Compatibility** | Vanilla Servers, Fabric, Forge, Paper, Spigot |
| **Configuration Interface** | In-Game `F3 + F6` Debug Options Screen |

---

## 💡 System Design & Client-Side Scope

* Speedometer **does not register namespaced GameRules** or modify server-side registries.
* Operates on **any Minecraft server** without requiring server-side mod installation or OP permissions.
* Configuration is handled client-side via `F3 + F6`.

---

## 🔗 関連ページ

* [[設定とオプション|ja_jp-Configuration]]
* [[コマンド統合|ja_jp-Commands]]
* [[ゼロ依存アーキテクチャ設計|ja_jp-Zero-Dependency-Design]]
