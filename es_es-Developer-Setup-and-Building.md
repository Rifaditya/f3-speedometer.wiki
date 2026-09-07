# Configuración de Desarrollo y Compilación

Esta guía documenta los prerrequisitos del entorno, configuración del repositorio, compilación y pruebas automatizadas para desarrolladores.

---

## 📊 Cuadro de prerrequisitos de desarrollador

| Herramienta | Requisito de versión | Propósito |
| :--- | :--- | :--- |
| **JDK** | **Java 25** (`org.gradle.java.home=E:/JDK25`) | Kit de desarrollo de Java para compilación principal |
| **Gradle** | **9.3+** | Motor de compilación del proyecto |
| **Fabric Loom** | **1.15+** | Plugin de desarrollo de mods de Minecraft |
| **Fabric Loader** | **0.19.1** | Cargador en tiempo de ejecución |
| **Objetivo de Minecraft** | **26.2** | Destino de mapeo de código descompilado |

---

## 🛠 Compilación desde el código fuente

```bash
git clone https://github.com/Rifaditya/f3-speedometer.git
cd f3-speedometer
./gradlew build --no-daemon
```

Ruta de salida del JAR:
```text
build/libs/speedometer-1.2.12+26.2.jar
```

---

## 🧪 Protocolo de pruebas automatizadas

```bash
./gradlew test --no-daemon
```

---

## 🔗 Páginas relacionadas

* [[Arquitectura y Mixins|es_es-Architecture-and-Mixins]]
* [[API e Integración de Addons|es_es-API-and-Addon-Integration]]
* [[Compatibilidad de Versiones y Ciclo de Vida|es_es-Version-Compatibility]]
