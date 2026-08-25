# Aturan Game (GameRules)

Halaman ini mendokumentasikan aturan game (GameRules) – beroperasi 100% di sisi klien tanpa mengubah aturan server.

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

## 🔗 Halaman Terkait

* [[Konfigurasi & Pengaturan|id_id-Configuration]]
* [[Perintah (Commands)|id_id-Commands]]
* [[Desain Tanpa Dependensi Eksternal|id_id-Zero-Dependency-Design]]
