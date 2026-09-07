# Minecraft 26.2 가이드

**속도계**의 기본 릴리스 빌드는 **Minecraft 26.2**를 대상으로 하며, **JDK 25**, **Loom 1.15+**, **Fabric Loader 0.15.0+**로 컴파일되었습니다.

---

## 📋 버전 메타데이터 정보 상자

| Parameter | Specification |
| :--- | :--- |
| **Minecraft Target** | **26.2** |
| **Mod Version Tag** | `1.2.12+26.2` |
| **Jar Naming Convention** | `speedometer-1.2.12+26.2.jar` |
| **Fabric Loader Bounds** | `>=0.15.0` |
| **Minecraft Dependency Bounds** | `>=26.2` |
| **Java Toolchain Target** | **Java 25** |
| **Fabric API Required?** | **No (100% Zero-Dependency)** |

---

## ⚡ Minecraft 26.2 핵심 기능

1. **네이티브 F3 디버그 화면 등록**: `DebugScreenEntries`에 `speedometer`로 등록됨.
2. **동적 단축키 관리 (`F3 + F6`)**: `Always`(항상 표시), `In Overlay`(오버레이 내 표시), `OFF`(꺼짐) 간 전환.
3. **스마트 줄 통합**: 바닐라 `player_speed`와 한 줄로 자동 통합됩니다.

---

## ⚙️ 설치 가이드

1. Minecraft 26.2용 **Fabric Loader**(`0.15.0+`)가 설치되어 있는지 확인합니다.
2. Download `speedometer-1.2.12+26.2.jar`.
3. 생성된 `.jar` 파일을 `.minecraft/mods/` 디렉터리에 넣습니다.
4. 게임을 실행하고 **`F3`**(또는 **`F3 + F6`**)을 누릅니다.

---

## 🔗 관련 페이지

* [[버전 호환성 및 수명 주기|ko_kr-Version-Compatibility]]
* [[스마트 통합 및 레이아웃 설정|ko_kr-Smart-Consolidation-and-Layouts]]
* [[개발자 환경 설정 및 빌드|ko_kr-Developer-Setup-and-Building]]
