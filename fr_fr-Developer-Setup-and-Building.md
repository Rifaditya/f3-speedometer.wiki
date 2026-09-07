# Environnement développeur et compilation

Ce guide fournit les prérequis d'environnement, la configuration du dépôt, la compilation et les tests automatisés.

---

## 📊 Infobox des prérequis développeur

| Outil | Version requise | Utilité |
| :--- | :--- | :--- |
| **JDK** | **Java 25** (`org.gradle.java.home=E:/JDK25`) | Kit de développement Java principal pour la compilation |
| **Gradle** | **9.3+** | Moteur de compilation du projet |
| **Fabric Loom** | **1.15+** | Plugin de développement de mods Minecraft |
| **Fabric Loader** | **0.19.1** | Chargeur d'exécution |
| **Cible Minecraft** | **26.2** | Cible de mappage des sources décompilées |

---

## 🛠 Compilation depuis les sources

```bash
git clone https://github.com/Rifaditya/f3-speedometer.git
cd f3-speedometer
./gradlew build --no-daemon
```

Chemin de sortie du JAR :
```text
build/libs/speedometer-1.2.12+26.2.jar
```

---

## 🧪 Protocole de tests automatisés

```bash
./gradlew test --no-daemon
```

---

## 🔗 Pages associées

* [[Architecture et Mixins|fr_fr-Architecture-and-Mixins]]
* [[API et intégration d'addons|fr_fr-API-and-Addon-Integration]]
* [[Compatibilité des versions et cycle de vie|fr_fr-Version-Compatibility]]
