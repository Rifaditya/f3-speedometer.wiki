# Configuración de Desarrollo y Compilación

Esta guía documenta los prerrequisitos del entorno, configuración del repositorio, compilación y pruebas automatizadas para desarrolladores.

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

## 🔗 Páginas relacionadas

* [[Arquitectura y Mixins|es_es-Architecture-and-Mixins]]
* [[API e Integración de Addons|es_es-API-and-Addon-Integration]]
* [[Compatibilidad de Versiones y Ciclo de Vida|es_es-Version-Compatibility]]
