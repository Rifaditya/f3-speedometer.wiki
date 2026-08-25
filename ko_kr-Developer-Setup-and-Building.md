# 개발자 환경 설정 및 빌드

이 가이드는 개발자를 위한 환경 설정, 빌드 워크플로 및 자동화된 테스트 지침을 제공합니다.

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

## 🔗 관련 페이지

* [[패키지 아키텍처 및 믹스인|ko_kr-Architecture-and-Mixins]]
* [[API 및 애드온 통합|ko_kr-API-and-Addon-Integration]]
* [[버전 호환성 및 수명 주기|ko_kr-Version-Compatibility]]
