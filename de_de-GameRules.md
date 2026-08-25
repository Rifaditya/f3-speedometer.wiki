# Spielregeln (GameRules)

Diese Seite dokumentiert die Spielregeln (GameRules) – arbeitet rein clientseitig ohne Server-Eingriffe.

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

## 🔗 Verwandte Seiten

* [[Konfiguration & Optionen|de_de-Configuration]]
* [[Befehle|de_de-Commands]]
* [[Null-Abhängigkeiten-Design|de_de-Zero-Dependency-Design]]
