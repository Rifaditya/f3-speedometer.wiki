# Pemecahan Masalah & Tanya Jawab

Halaman ini menjawab pertanyaan yang sering diajukan dan langkah-langkah pemecahan masalah.

---

## 📊 Infobox FAQ

| Pertanyaan | Jawaban Singkat |
| :--- | :--- |
| **Apakah Speedometer diperlukan di server?** | **Tidak.** 100% berada di sisi klien. |
| **Apakah ini berfungsi di server vanilla?** | **Ya.** Kompatibel dengan Vanilla, Spigot, Paper, Fabric, dan Forge. |
| **Mengapa kecepatan tampil 0.00 b/s saat diam?** | Terselesaikan di v1.1.0+ menggunakan `Entity.getKnownSpeed()` asli. |
| **Bagaimana cara beralih mode tampilan?** | Tekan **`F3 + F6`** di dalam game. |

---

## ❓ Pertanyaan yang Sering Diajukan

### Q1: Mengapa saya melihat `blocks/tick` dan `b/s` pada baris yang sama?
Ini adalah **Mode Konsolidasi Pintar**. Saat `player_speed` vanilla dan `speedometer` diaktifkan di `F3 + F6`, keduanya digabungkan menjadi satu baris bersih.

### Q2: Bagaimana cara HANYA menampilkan blok per detik (`b/s`)?
1. Tekan **`F3 + F6`** untuk membuka Opsi Debug.
2. Atur `player_speed` ke **`OFF`**.
3. Atur `speedometer` ke **`In Overlay`**.

---

## 🔧 Daftar Periksa Diagnostik

Jika Speedometer tidak muncul di overlay F3 Anda:
- [ ] Pastikan `speedometer-1.2.12+26.2.jar` ada di folder `.minecraft/mods/` Anda.
- [ ] Verifikasi Fabric Loader diperbarui ke versi `0.15.0+`.
- [ ] Tekan `F3 + F6` dan verifikasi bahwa `speedometer` TIDAK disetel ke `OFF`.
- [ ] Pastikan layar debug `F3` aktif.

---

## 🔗 Halaman Terkait

* [[Konsolidasi Pintar & Tata Letak|id_id-Smart-Consolidation-and-Layouts]]
* [[Konfigurasi & Pengaturan|id_id-Configuration]]
* [[Portal Wiki Spidometer|id_id-Home]]
