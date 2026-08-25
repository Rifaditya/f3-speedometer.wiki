# Игровые правила (GameRules)

На этой странице описан статус игровых правил (GameRules) для **Спидометра** (работает исключительно на стороне клиента).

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

## 🔗 Связанные страницы

* [[Настройка и параметры|ru_ru-Configuration]]
* [[Команды|ru_ru-Commands]]
* [[Архитектура с нулевыми зависимостями|ru_ru-Zero-Dependency-Design]]
