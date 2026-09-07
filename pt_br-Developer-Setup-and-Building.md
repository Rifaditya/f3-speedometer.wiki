# Configuração de Desenvolvimento e Compilação

Este guia fornece pré-requisitos, configuração do repositório, compilação e testes automatizados para desenvolvedores.

---

## 📊 Infobox de pré-requisitos do desenvolvedor

| Ferramenta | Requisito de versão | Finalidade |
| :--- | :--- | :--- |
| **JDK** | **Java 25** (`org.gradle.java.home=E:/JDK25`) | Kit de desenvolvimento Java principal de compilação |
| **Gradle** | **9.3+** | Motor de build do projeto |
| **Fabric Loom** | **1.15+** | Plugin de desenvolvimento de mods para Minecraft |
| **Fabric Loader** | **0.19.1** | Carregador de runtime |
| **Alvo do Minecraft** | **26.2** | Destino de mapeamento de código descompilado |

---

## 🛠 Compilação a partir da fonte

```bash
git clone https://github.com/Rifaditya/f3-speedometer.git
cd f3-speedometer
./gradlew build --no-daemon
```

Caminho de saída do JAR:
```text
build/libs/speedometer-1.2.12+26.2.jar
```

---

## 🧪 Protocolo de testes automatizados

```bash
./gradlew test --no-daemon
```

---

## 🔗 Páginas relacionadas

* [[Arquitetura e Mixins|pt_br-Architecture-and-Mixins]]
* [[API e Integração de Complementos|pt_br-API-and-Addon-Integration]]
* [[Compatibilidade de Versões e Ciclo de Vida|pt_br-Version-Compatibility]]
