# 版本兼容性与生命周期

本页面记录了 **速度计 (Speedometer)** 的 Minecraft 版本支持矩阵、依赖范围以及版本演进历史。

> 📌 **仓库源码声明**：本 Wiki 中的文档反映了**代码仓库当前的最新源码状态**，可能包含尚未在 CurseForge 和 Modrinth 上发布的开发中功能或最新提交。

---

## 📊 Minecraft 兼容性矩阵

| Minecraft 版本 | 速度计版本 | 构建标签 | 支持状态 | 主 JDK |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | 历史发布 | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | 历史发布 | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | 历史发布 | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | 初始发布 | JDK 25 |

---

## 🔒 依赖范围约束规范 (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 版本演进与迁移备忘

1. **v1.0.0 – 初始发布**：以每秒方块数 (b/s) 渲染玩家速度的原生 F3 调试覆盖层。
2. **v1.1.0 – 原版引擎对齐**：从自定义物理位移增量计算迁移至 Minecraft 原生 `Entity.getKnownSpeed()` API。
3. **v1.2.1 – 智能合并**：引入 `DebugEntryPlayerSpeedWrapper` 间谍包装器模式。
4. **v1.2.12 – 通用本地化**：跨 10 种语言的完整翻译支持。

---

## 🔗 相关页面

* [[Minecraft 26.2 指南|zh_cn-Minecraft-26.2-Guide]]
* [[代码架构与 Mixin 注入|zh_cn-Architecture-and-Mixins]]
