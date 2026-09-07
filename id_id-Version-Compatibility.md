# Kompatibilitas Versi & Siklus Hidup

Halaman ini mendokumentasikan matriks kompatibilitas Minecraft dan riwayat evolusi versi.

> 📌 **Pernyataan Sumber Repositori**: Dokumentasi dalam Wiki ini mencerminkan **kondisi kode sumber terkini dalam repositori**, yang mungkin mencakup komit pengembangan yang belum dirilis di CurseForge dan Modrinth.

---

## 📊 Matriks Kompatibilitas Minecraft

| Versi Minecraft | Versi Speedometer | Tag Build | Status Dukungan | JDK Utama |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | Rilis Sebelumnya | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | Rilis Sebelumnya | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | Rilis Sebelumnya | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | Rilis Perdana | JDK 25 |

---

## 🔒 Spesifikasi Batasan Ketergantungan (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 Evolusi Versi & Catatan Migrasi

1. **v1.0.0 – Rilis Perdana**: Tampilan overlay debug F3 bawaan yang menampilkan kecepatan pemain dalam blok per detik (b/s).
2. **v1.1.0 – Penyelarasan Engine Vanilla**: Beralih dari perhitungan delta fisika kustom ke API bawaan `Entity.getKnownSpeed()`.
3. **v1.2.1 – Penggabungan Cerdas**: Memperkenalkan pola pembungkus `DebugEntryPlayerSpeedWrapper`.
4. **v1.2.12 – Lokalisasi Universal**: Dukungan terjemahan lengkap di 10 bahasa.

---

## 🔗 Halaman Terkait

* [[Panduan Minecraft 26.2|id_id-Minecraft-26.2-Guide]]
* [[Arsitektur Paket & Mixin|id_id-Architecture-and-Mixins]]
