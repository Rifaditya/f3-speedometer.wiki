# 버전 호환성 및 수명 주기

이 페이지에서는 Minecraft 버전 호환성 매트릭스와 버전 진화 역사를 기록합니다.

> 📌 **저장소 소스 코드 면책 조항**: 이 위키의 문서는 CurseForge 및 Modrinth에 아직 공개되지 않은 개발 기능이 포함될 수 있는 **저장소 내 최신 소스 코드 상태**를 반영합니다.

---

## 📊 Minecraft Compatibility Matrix

| Minecraft Version | Speedometer Version | Build Tag | Support Status | Primary JDK |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | Legacy Release | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | Legacy Release | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | Legacy Release | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | Initial Release | JDK 25 |

---

## 🔒 Dependency Bounds Specification (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 Version Evolution & Migration Notes

1. **v1.0.0 – Initial Release**: Native F3 debug overlay rendering player speed in blocks per second (b/s).
2. **v1.1.0 – Vanilla Engine Alignment**: Migrated from custom physics delta calculations to Minecraft's native `Entity.getKnownSpeed()` API.
3. **v1.2.1 – Smart Consolidation**: Introduced `DebugEntryPlayerSpeedWrapper` spy-wrapper pattern.
4. **v1.2.12 – Universal Localization**: Complete translation support across 10 languages.

---

## 🔗 관련 페이지

* [[Minecraft 26.2 가이드|ko_kr-Minecraft-26.2-Guide]]
* [[패키지 아키텍처 및 믹스인|ko_kr-Architecture-and-Mixins]]
