# 游戏规则 (GameRules)

本页面记录了 **速度计 (Speedometer)** 的游戏规则 (GameRules) 状态（纯客户端运行，不修改服务器规则）。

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

## 🔗 相关页面

* [[配置与选项|zh_cn-Configuration]]
* [[命令集成|zh_cn-Commands]]
* [[零依赖架构设计|zh_cn-Zero-Dependency-Design]]
