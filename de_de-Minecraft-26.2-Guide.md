# Minecraft 26.2 Leitfaden

Der Haupt-Release-Build des **Geschwindigkeitsmessers** zielt auf **Minecraft 26.2** ab, kompiliert mit **JDK 25**, **Loom 1.15+** und **Fabric Loader 0.15.0+**.

---

## 📋 Versions-Metadaten-Infobox

| Parameter | Specification |
| :--- | :--- |
| **Minecraft Target** | **26.2** |
| **Mod Version Tag** | `1.2.12+26.2` |
| **Jar Naming Convention** | `speedometer-1.2.12+26.2.jar` |
| **Fabric Loader Bounds** | `>=0.15.0` |
| **Minecraft Dependency Bounds** | `>=26.2` |
| **Java Toolchain Target** | **Java 25** |
| **Fabric API Required?** | **No (100% Zero-Dependency)** |

---

## ⚡ Kernfunktionen in Minecraft 26.2

1. **Native F3-Debug-Bildschirmregistrierung**: Registriert als `speedometer` in `DebugScreenEntries`.
2. **Dynamische Tastenbelegungsverwaltung (`F3 + F6`)**: Umschalten zwischen `Always`, `In Overlay` und `OFF`.
3. **Intelligente Zeilenzusammenführung**: Fügt sich automatisch mit der Vanilla-Zeile `player_speed` zusammen.

---

## ⚙️ Installationsanleitung

1. Stellen Sie sicher, dass **Fabric Loader** (`0.15.0+`) für Minecraft 26.2 installiert ist.
2. Download `speedometer-1.2.12+26.2.jar`.
3. Platzieren Sie die `.jar`-Datei in Ihrem Ordner `.minecraft/mods/`.
4. Starten Sie das Spiel und drücken Sie **`F3`** (oder **`F3 + F6`**).

---

## 🔗 Verwandte Seiten

* [[Versionskompatibilität & Lebenszyklus|de_de-Version-Compatibility]]
* [[Intelligente Konsolidierung & Layouts|de_de-Smart-Consolidation-and-Layouts]]
* [[Entwickler-Setup & Kompilierung|de_de-Developer-Setup-and-Building]]
