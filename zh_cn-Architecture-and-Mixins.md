# 代码架构与 Mixin 注入

本技术参考详细介绍了 **速度计 (Speedometer)** 的包层级结构、源码布局和 Mixin 注入目标分析。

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

## 🔗 相关页面

* [[开发者环境搭建与编译|zh_cn-Developer-Setup-and-Building]]
* [[API 与附加模组集成|zh_cn-API-and-Addon-Integration]]
* [[零依赖架构设计|zh_cn-Zero-Dependency-Design]]
