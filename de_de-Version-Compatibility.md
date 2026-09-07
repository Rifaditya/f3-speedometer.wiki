# Versionskompatibilität & Lebenszyklus

Diese Seite dokumentiert die Kompatibilitätsmatrix für Minecraft-Versionen und die Versionshistorie.

> 📌 **Quellcode-Haftungsausschluss**: Die Dokumentation in diesem Wiki spiegelt den **aktuellen Quellcode-Status im Repository** wider, der noch unveröffentlichte Entwicklungsfunktionen enthalten kann.

---

## 📊 Minecraft-Kompatibilitätsmatrix

| Minecraft-Version | Speedometer-Version | Build-Tag | Support-Status | Primäres JDK |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | Frühere Version | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | Frühere Version | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | Frühere Version | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | Erstveröffentlichung | JDK 25 |

---

## 🔒 Spezifikation der Abhängigkeitsgrenzen (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 Versionsentwicklung & Migrationshinweise

1. **v1.0.0 – Erstveröffentlichung**: Natives F3-Debug-Overlay zur Anzeige der Spielergeschwindigkeit in Blöcken pro Sekunde (b/s).
2. **v1.1.0 – Vanilla-Engine-Ausrichtung**: Umstellung von benutzerdefinierten Delta-Berechnungen auf die native `Entity.getKnownSpeed()`-API.
3. **v1.2.1 – Intelligente Zeilenzusammenführung**: Einführung des `DebugEntryPlayerSpeedWrapper`-Musters.
4. **v1.2.12 – Universelle Lokalisierung**: Vollständige Übersetzungsunterstützung für 10 Sprachen.

---

## 🔗 Verwandte Seiten

* [[Minecraft 26.2 Leitfaden|de_de-Minecraft-26.2-Guide]]
* [[Architektur & Mixin-Übersicht|de_de-Architecture-and-Mixins]]
