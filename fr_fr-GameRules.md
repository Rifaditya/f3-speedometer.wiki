# Règles de jeu (GameRules)

Cette page documente les règles de jeu (GameRules) – fonctionne à 100% côté client sans modifier le serveur.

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

## 🔗 Pages associées

* [[Configuration et options|fr_fr-Configuration]]
* [[Commandes|fr_fr-Commands]]
* [[Conception sans dépendance externe|fr_fr-Zero-Dependency-Design]]
