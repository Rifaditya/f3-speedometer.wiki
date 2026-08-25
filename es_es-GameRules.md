# Reglas de Juego (GameRules)

Esta página documenta las reglas de juego (GameRules) para **Velocímetro** (funciona 100% en cliente sin tocar el servidor).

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

## 🔗 Páginas relacionadas

* [[Configuración y Opciones|es_es-Configuration]]
* [[Comandos|es_es-Commands]]
* [[Diseño de Cero Dependencias|es_es-Zero-Dependency-Design]]
