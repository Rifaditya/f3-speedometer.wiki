# Penyiapan Pengembang & Kompilasi

Panduan ini menyediakan prasyarat lingkungan, pengaturan repositori, kompilasi, dan pengujian otomatis untuk pengembang.

---

## 📊 Infobox Prasyarat Pengembang

| Alat | Persyaratan Versi | Tujuan |
| :--- | :--- | :--- |
| **JDK** | **Java 25** (`org.gradle.java.home=E:/JDK25`) | Kit Pengembangan Java kompilasi utama |
| **Gradle** | **9.3+** | Mesin build proyek |
| **Fabric Loom** | **1.15+** | Plugin pengembangan mod Minecraft |
| **Fabric Loader** | **0.19.1** | Loader runtime |
| **Target Minecraft** | **26.2** | Target pemetaan sumber yang didekompilasi |

---

## 🛠 Membangun dari Sumber

```bash
git clone https://github.com/Rifaditya/f3-speedometer.git
cd f3-speedometer
./gradlew build --no-daemon
```

Jalur keluaran JAR:
```text
build/libs/speedometer-1.2.12+26.2.jar
```

---

## 🧪 Protokol Pengujian Otomatis

```bash
./gradlew test --no-daemon
```

---

## 🔗 Halaman Terkait

* [[Arsitektur Paket & Mixin|id_id-Architecture-and-Mixins]]
* [[API & Integrasi Addon|id_id-API-and-Addon-Integration]]
* [[Kompatibilitas Versi & Siklus Hidup|id_id-Version-Compatibility]]
