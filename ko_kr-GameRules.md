# 게임 규칙 (GameRules)

이 페이지에서는 게임 규칙(GameRules) 상태(서버 규칙을 수정하지 않고 클라이언트에서 100% 동작)를 설명합니다.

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

## 🔗 관련 페이지

* [[구성 및 설정|ko_kr-Configuration]]
* [[명령어 통합|ko_kr-Commands]]
* [[무의존성 아키텍처 설계|ko_kr-Zero-Dependency-Design]]
