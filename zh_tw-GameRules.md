# 遊戲規則 (GameRules)

本頁面記錄了 **速度計 (Speedometer)** 的遊戲規則 (GameRules) 狀態（純客戶端運行，不修改伺服器規則）。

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

## 🔗 相關頁面

* [[配置與選項|zh_tw-Configuration]]
* [[指令整合|zh_tw-Commands]]
* [[零依賴架構設計|zh_tw-Zero-Dependency-Design]]
