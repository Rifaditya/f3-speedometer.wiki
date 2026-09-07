# 개발자 환경 설정 및 빌드

이 가이드는 개발자를 위한 환경 설정, 빌드 워크플로 및 자동화된 테스트 지침을 제공합니다.

---

## 📊 개발자 필수 환경 정보 상자

| 개발 도구 | 버전 요구 사항 | 사용 목적 |
| :--- | :--- | :--- |
| **JDK** | **Java 25** (`org.gradle.java.home=E:/JDK25`) | 기본 컴파일 Java 개발 키트 |
| **Gradle** | **9.3+** | 프로젝트 빌드 엔진 |
| **Fabric Loom** | **1.15+** | Minecraft 모드 개발 플러그인 |
| **Fabric Loader** | **0.19.1** | 런타임 로더 |
| **대상 Minecraft** | **26.2** | 디컴파일 소스 매핑 대상 |

---

## 🛠 소스 코드에서 빌드하기

```bash
git clone https://github.com/Rifaditya/f3-speedometer.git
cd f3-speedometer
./gradlew build --no-daemon
```

JAR 출력 경로:
```text
build/libs/speedometer-1.2.12+26.2.jar
```

---

## 🧪 자동화 테스트 프로토콜

```bash
./gradlew test --no-daemon
```

---

## 🔗 관련 페이지

* [[패키지 아키텍처 및 믹스인|ko_kr-Architecture-and-Mixins]]
* [[API 및 애드온 통합|ko_kr-API-and-Addon-Integration]]
* [[버전 호환성 및 수명 주기|ko_kr-Version-Compatibility]]
