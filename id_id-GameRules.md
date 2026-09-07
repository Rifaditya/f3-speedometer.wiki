# Aturan Game (GameRules)

Halaman ini mendokumentasikan aturan game (GameRules) – beroperasi 100% di sisi klien tanpa mengubah aturan server.

---

## 📊 Infobox Sistem GameRule

| Property | Details |
| :--- | :--- |
| **GameRules Bernamespace** | Tidak ada (Sengaja Ditiadakan) |
| **Modifikasi Status Server** | Nol (Mod Sisi Klien Murni) |
| **Kompatibilitas Multipemain** | Server Vanilla, Fabric, Forge, Paper, Spigot |
| **Antarmuka Konfigurasi** | Layar Opsi Debug `F3 + F6` Dalam Game |

---

## 💡 Desain Sistem & Cakupan Sisi Klien

* Speedometer **tidak mendaftarkan GameRules bernamespace** atau mengubah registri sisi server.
* Beroperasi di **server Minecraft mana pun** tanpa memerlukan instalasi mod sisi server atau izin OP.
* Konfigurasi ditangani di sisi klien melalui `F3 + F6`.

---

## 🔗 Halaman Terkait

* [[Konfigurasi & Pengaturan|id_id-Configuration]]
* [[Perintah (Commands)|id_id-Commands]]
* [[Desain Tanpa Dependensi Eksternal|id_id-Zero-Dependency-Design]]
