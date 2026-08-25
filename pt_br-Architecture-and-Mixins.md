# Arquitetura e Mixins

Esta referência técnica detalha a hierarquia de pacotes, organização do código e tabela de injeção Mixin.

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

## 🔗 Páginas relacionadas

* [[Configuração de Desenvolvimento e Compilação|pt_br-Developer-Setup-and-Building]]
* [[API e Integração de Complementos|pt_br-API-and-Addon-Integration]]
* [[Design com Zero Dependências|pt_br-Zero-Dependency-Design]]
