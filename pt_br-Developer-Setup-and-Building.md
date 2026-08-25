# Configuração de Desenvolvimento e Compilação

Este guia fornece pré-requisitos, configuração do repositório, compilação e testes automatizados para desenvolvedores.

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

* [[Arquitetura e Mixins|pt_br-Architecture-and-Mixins]]
* [[API e Integração de Complementos|pt_br-API-and-Addon-Integration]]
* [[Compatibilidade de Versões e Ciclo de Vida|pt_br-Version-Compatibility]]
