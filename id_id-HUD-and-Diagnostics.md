# Output HUD & Diagnostik

Halaman ini merinci format teks HUD yang dirender oleh **Spidometer** di berbagai mode.

---

## 📊 Kotak Info Tampilan HUD

| Mode Tampilan | Format Garis yang Dirender |
| :--- | :--- |
| **Tergabung Cerdas** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **Speedometer Terpisah** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **Diam / Istirahat** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 Uraian Elemen Garis HUD

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **Kecepatan Total (`Speed: 4.30 b/s`)**: Kecepatan gerak 3D penuh ($X, Y, Z$) dalam blok per detik.
2. **Label Satuan (`b/s`)**: Blok per detik ($20.0\text{ tick} = 1.0\text{ detik}$).
3. **Komponen Horisontal (`H: 4.30`)**: Kecepatan di atas tanah melintasi bidang $X/Z$.
4. **Komponen Vertikal (`V: 0.00`)**: Kecepatan elevasi vertikal sepanjang sumbu $Y$.

---

## 🔗 Halaman Terkait

* [[Konsolidasi Pintar & Tata Letak|id_id-Smart-Consolidation-and-Layouts]]
* [[Matematika Kecepatan & Vektor|id_id-Velocity-Math-and-Vectors]]
* [[Pemformatan HUD Dinamis|id_id-Dynamic-HUD-Formatting]]
