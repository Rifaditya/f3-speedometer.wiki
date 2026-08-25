# Environnement développeur et compilation

Ce guide fournit les prérequis d'environnement, la configuration du dépôt, la compilation et les tests automatisés.

---

## 📊 Developer Prerequisites Infobox

| Tool | Version Requirement | Purpose |
| :--- | :--- | :--- |
| **JDK** | **Java 25** (`org.gradle.java.home=E:/JDK25`) | Primary compilation Java Development Kit |
| **Gradle** | **9.3+** | Project build engine |
| **Fabric Loom** | **1.15+** | Minecraft mod development plugin |
| **Fabric Loader** | **0.19.1** | Runtime loader |
| **Minecraft Target** | **26.2** | Decompiled source mapping target |

---

## 🛠 Building from Source

```bash
git clone https://github.com/Rifaditya/f3-speedometer.git
cd f3-speedometer
./gradlew build --no-daemon
```

JAR output path:
```text
build/libs/speedometer-1.2.12+26.2.jar
```

---

## 🧪 Automated Testing Protocol

```bash
./gradlew test --no-daemon
```

---

## 🔗 Pages associées

* [[Architecture et Mixins|fr_fr-Architecture-and-Mixins]]
* [[API et intégration d'addons|fr_fr-API-and-Addon-Integration]]
* [[Compatibilité des versions et cycle de vie|fr_fr-Version-Compatibility]]
