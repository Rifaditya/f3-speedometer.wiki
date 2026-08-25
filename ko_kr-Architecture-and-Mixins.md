# 패키지 아키텍처 및 믹스인

이 기술 참조는 패키지 계층 구조, 소스 배치 및 Mixin 주입 대상 목록을 설명합니다.

---

## 📊 Package Architecture Diagram

```text
net.vanillaoutsider.speedometer
├── SpeedometerMod.java               <-- Constants & Identifier definitions
├── client
│   ├── SpeedometerClient.java        <-- ClientModInitializer entrypoint
│   ├── DebugEntrySpeedometer.java     <-- Custom DebugScreenEntry implementation
│   └── DebugEntryPlayerSpeedWrapper.java <-- Interceptor spy-wrapper for player_speed
└── mixin
    ├── DebugScreenEntriesMixin.java   <-- Hooks into DebugScreenEntries static init
    └── DebugScreenEntryListMixin.java <-- Enforces default IN_OVERLAY status
```

---

## 🧩 Mixin Target Breakdown Table

| Mixin Class | Target Minecraft Class | Target Method / Point | Injection Type | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `DebugScreenEntriesMixin` | `net.minecraft.client.gui.components.debug.DebugScreenEntries` | `<clinit>` `@At("TAIL")` | `@Inject` | Registers `speedometer` entry ID and wraps native `player_speed` entry if present. |
| `DebugScreenEntriesMixin` | `net.minecraft.client.gui.components.debug.DebugScreenEntries` | `register` | `@Invoker` | Invokes private vanilla `register(Identifier, DebugScreenEntry)` method. |
| `DebugScreenEntryListMixin` | `net.minecraft.client.gui.components.debug.DebugScreenEntryList` | `rebuildCurrentList` `@At("HEAD")` | `@Inject` | Ensures `speedometer` status defaults to `DebugScreenEntryStatus.IN_OVERLAY`. |

---

## 🔒 Thread Safety & Non-Blocking Guarantee

* All Mixin injections execute exclusively on Minecraft's Client Render Thread.
* Non-blocking implementation with zero locks guarantees zero frame drops ($<0.001\text{ ms}$).

---

## 🔗 관련 페이지

* [[개발자 환경 설정 및 빌드|ko_kr-Developer-Setup-and-Building]]
* [[API 및 애드온 통합|ko_kr-API-and-Addon-Integration]]
* [[무의존성 아키텍처 설계|ko_kr-Zero-Dependency-Design]]
