# Portal Wiki Spidometer

🇮🇩 **Bahasa Indonesia** | [[🇺🇸 English|Home]]

Selamat datang di Wiki resmi **Spidometer (Speedometer)**! Speedometer adalah mod klien Fabric Minecraft yang ringan dengan **100% nol dependensi eksternal**, dirancang untuk menampilkan kecepatan gerak pemain dan entitas secara real-time langsung di layar debug F3 dalam **blok per detik (b/s)**.

> 📌 **Pernyataan Sumber Repositori**: Dokumentasi dalam Wiki ini mencerminkan **kondisi kode sumber terkini dalam repositori**, yang mungkin mencakup komit pengembangan yang belum dirilis di CurseForge dan Modrinth.

---

## 📊 Kotak Informasi Ikhtisar Mod

| Property | Details |
| :--- | :--- |
| **Mod Name** | Spidometer (`Speedometer`) |
| **Mod ID** | `speedometer` |
| **Collection Track** | **Vanilla Outsider Collection** |
| **Target Minecraft Version** | **26.2** (`>=26.2-`) |
| **Environment** | **Client-Side Only** (`client`) |
| **Dependencies** | **Fabric Loader** (`>=0.15.0`) |
| **Lisensi** | **Dasik Source-on-Request License (DSRL v1.0)** |
| **Author / Developer** | **Dasik (Rifaditya)** |

---

## 💡 Filosofi Desain & Tujuan

Dalam Minecraft vanilla, mekanika gerak dihitung per-tick (20 tick = 1 detik). Di Minecraft 26.3+, vanilla memperkenalkan baris `player_speed` dalam `blok/tick`. Namun, pemain dan administrator terbiasa mengukur kecepatan dalam **blok per detik (b/s)**.

**Spidometer (Speedometer)** menjembatani hal ini dengan tetap mempertahankan estetika vanilla:

1. **Zero External Dependencies**: Fabric Loader 以外の追加ライブラリは一切不要です。
2. **Native F3 Registration**: Minecraft 26.2+ の `DebugScreenEntries` エンジンに直接登録されます。
3. **Smart Consolidation**: バニラ 26.3+ の `player_speed` 行と賢く 1 行に統合します。
4. **Detailed Vector Breakdown**: 合計 3D 速度、水平地上速度 (**H**)、垂直速度 (**V**) を分離表示します。

---

## 📦 Versi Minecraft yang Didukung

* [[Panduan Minecraft 26.2|id_id-Minecraft-26.2-Guide]]
* [[Kompatibilitas Versi & Siklus Hidup|id_id-Version-Compatibility]]

---

## 🎮 Panduan Pemain & Fitur

* [[Matematika Kecepatan & Vektor|id_id-Velocity-Math-and-Vectors]]
* [[Integrasi Layar Debug F3|id_id-F3-Debug-Integration]]
* [[Konsolidasi Pintar & Tata Letak|id_id-Smart-Consolidation-and-Layouts]]
* [[Fisika Kendaraan & Tunggangan|id_id-Vehicle-and-Riding-Physics]]
* [[Pemformatan HUD Dinamis|id_id-Dynamic-HUD-Formatting]]
* [[Pelacakan Kamera & Entitas|id_id-Camera-and-Entity-Tracking]]
* [[Perbaikan Kecepatan Saat Diam|id_id-Ground-Rest-Fixes]]
* [[Integrasi Kemajuan (Advancements)|id_id-Advancements]]
* [[Aturan Game (GameRules)|id_id-GameRules]]
* [[Perintah (Commands)|id_id-Commands]]
* [[Konfigurasi & Pengaturan|id_id-Configuration]]
* [[Output HUD & Diagnostik|id_id-HUD-and-Diagnostics]]

---

## 💻 Referensi Pengembang & Teknis

* [[Penyiapan Pengembang & Kompilasi|id_id-Developer-Setup-and-Building]]
* [[Arsitektur Paket & Mixin|id_id-Architecture-and-Mixins]]
* [[API & Integrasi Addon|id_id-API-and-Addon-Integration]]
* [[Desain Tanpa Dependensi Eksternal|id_id-Zero-Dependency-Design]]
* [[Performa & Tolok Ukur Rendering|id_id-Performance-and-Rendering]]
* [[Pemecahan Masalah & Tanya Jawab|id_id-Troubleshooting-and-FAQ]]
