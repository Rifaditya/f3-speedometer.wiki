# Entwickler-Setup & Kompilierung

Dieser Leitfaden enthält Umgebungsvoraussetzungen, Build-Anweisungen und automatisierte Tests für Entwickler.

---

## 📊 Entwickler-Voraussetzungen-Infobox

| Werkzeug | Versionsanforderung | Verwendungszweck |
| :--- | :--- | :--- |
| **JDK** | **Java 25** (`org.gradle.java.home=E:/JDK25`) | Primäres Java Development Kit zur Kompilierung |
| **Gradle** | **9.3+** | Projekt-Build-Engine |
| **Fabric Loom** | **1.15+** | Minecraft-Mod-Entwicklungs-Plugin |
| **Fabric Loader** | **0.19.1** | Laufzeit-Loader |
| **Minecraft-Ziel** | **26.2** | Dekompiliertes Quell-Mapping-Ziel |

---

## 🛠 Erstellen aus dem Quellcode

```bash
git clone https://github.com/Rifaditya/f3-speedometer.git
cd f3-speedometer
./gradlew build --no-daemon
```

JAR-Ausgabepfad:
```text
build/libs/speedometer-1.2.12+26.2.jar
```

---

## 🧪 Automatisiertes Testprotokoll

```bash
./gradlew test --no-daemon
```

---

## 🔗 Verwandte Seiten

* [[Architektur & Mixin-Übersicht|de_de-Architecture-and-Mixins]]
* [[API & Addon-Integration|de_de-API-and-Addon-Integration]]
* [[Versionskompatibilität & Lebenszyklus|de_de-Version-Compatibility]]
