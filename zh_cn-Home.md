# 速度计 Wiki 门户

🇨🇳 **简体中文** | [[🇺🇸 English|Home]]

欢迎查阅官方 **速度计 (Speedometer)** Wiki！Speedometer 是一款轻量级、**100% 外部零依赖** 的客户端 Minecraft Fabric 模组，旨在将玩家与实体的实时移动速度以 **每秒方块数 (b/s)** 直接显示在原生 F3 调试屏幕中。

> 📌 **仓库源码声明**：本 Wiki 中的文档反映了**代码仓库当前的最新源码状态**，可能包含尚未在 CurseForge 和 Modrinth 上发布的开发中功能或最新提交。

---

## 📊 模组概览信息框

| Property | Details |
| :--- | :--- |
| **Mod Name** | 速度计 (`Speedometer`) |
| **Mod ID** | `speedometer` |
| **Collection Track** | **Vanilla Outsider Collection** |
| **Target Minecraft Version** | **26.2** (`>=26.2-`) |
| **Environment** | **Client-Side Only** (`client`) |
| **Dependencies** | **Fabric Loader** (`>=0.15.0`) |
| **授权许可证** | **Dasik Source-on-Request License (DSRL v1.0)** |
| **Author / Developer** | **Dasik (Rifaditya)** |

---

## 💡 设计理念与目的

在原版 Minecraft 中，移动机制是基于每 tick 计算的 (20 tick = 1 秒)。在 Minecraft 26.3+ 中，原版引入了以 `blocks/tick` 显示原始速度的 `player_speed`。然而，玩家和服务器管理员通常习惯以 **每秒方块数 (b/s)** 来衡量移动速度。

**速度计 (Speedometer)** 在尊重原版美学的同时架起了这一桥梁：

1. **Zero External Dependencies**: Fabric Loader 以外の追加ライブラリは一切不要です。
2. **Native F3 Registration**: Minecraft 26.2+ の `DebugScreenEntries` エンジンに直接登録されます。
3. **Smart Consolidation**: バニラ 26.3+ の `player_speed` 行と賢く 1 行に統合します。
4. **Detailed Vector Breakdown**: 合計 3D 速度、水平地上速度 (**H**)、垂直速度 (**V**) を分離表示します。

---

## 📦 支持的 Minecraft 版本

* [[Minecraft 26.2 指南|zh_cn-Minecraft-26.2-Guide]]
* [[版本兼容性与生命周期|zh_cn-Version-Compatibility]]

---

## 🎮 玩家与功能指南

* [[速度数学与向量计算|zh_cn-Velocity-Math-and-Vectors]]
* [[F3 调试界面集成|zh_cn-F3-Debug-Integration]]
* [[智能合并与布局配置|zh_cn-Smart-Consolidation-and-Layouts]]
* [[载具与骑乘物理|zh_cn-Vehicle-and-Riding-Physics]]
* [[动态 HUD 格式化|zh_cn-Dynamic-HUD-Formatting]]
* [[摄像机与实体追踪|zh_cn-Camera-and-Entity-Tracking]]
* [[地面静止速度修复|zh_cn-Ground-Rest-Fixes]]
* [[进度系统集成|zh_cn-Advancements]]
* [[游戏规则 (GameRules)|zh_cn-GameRules]]
* [[命令集成|zh_cn-Commands]]
* [[配置与选项|zh_cn-Configuration]]
* [[HUD 输出与诊断|zh_cn-HUD-and-Diagnostics]]

---

## 💻 开发者与技术参考

* [[开发者环境搭建与编译|zh_cn-Developer-Setup-and-Building]]
* [[代码架构与 Mixin 注入|zh_cn-Architecture-and-Mixins]]
* [[API 与附加模组集成|zh_cn-API-and-Addon-Integration]]
* [[零依赖架构设计|zh_cn-Zero-Dependency-Design]]
* [[性能开销与渲染基准|zh_cn-Performance-and-Rendering]]
* [[故障排除与常见问题|zh_cn-Troubleshooting-and-FAQ]]
