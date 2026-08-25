# 开发者环境搭建与编译

本指南为参与 **速度计 (Speedometer)** 开发的技术贡献者提供了环境准备、仓库配置、构建工作流和自动化测试说明。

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

## 🔗 相关页面

* [[代码架构与 Mixin 注入|zh_cn-Architecture-and-Mixins]]
* [[API 与附加模组集成|zh_cn-API-and-Addon-Integration]]
* [[版本兼容性与生命周期|zh_cn-Version-Compatibility]]
