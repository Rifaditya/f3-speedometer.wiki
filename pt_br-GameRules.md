# Regras de Jogo (GameRules)

Esta página documenta as regras de jogo (GameRules) – opera 100% no cliente sem modificar o servidor.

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

* [[Configuração e Opções|pt_br-Configuration]]
* [[Comandos|pt_br-Commands]]
* [[Design com Zero Dependências|pt_br-Zero-Dependency-Design]]
