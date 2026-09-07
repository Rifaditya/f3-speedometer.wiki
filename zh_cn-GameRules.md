# 游戏规则 (GameRules)

本页面记录了 **速度计 (Speedometer)** 的游戏规则 (GameRules) 状态（纯客户端运行，不修改服务器规则）。

---

## 📊 游戏规则系统信息框

| Property | Details |
| :--- | :--- |
| **命名空间 GameRules** | 无 (架构设计有意省略) |
| **服务端状态变动** | 零变动 (纯客户端模组) |
| **多人联机兼容性** | 原版服务器、Fabric、Forge、Paper、Spigot 等通用 |
| **配置操作界面** | 游戏内 `F3 + F6` 调试选项界面 |

---

## 💡 系统设计与纯客户端定位

* 速度计**不注册任何命名空间 GameRules**，亦不改动服务端注册表。
* 可在**任何 Minecraft 服务器**上顺畅使用，无需在服务端安装模组或申请 OP 权限。
* 所有配置均在客户端通过 `F3 + F6` 便捷完成。

---

## 🔗 相关页面

* [[配置与选项|zh_cn-Configuration]]
* [[命令集成|zh_cn-Commands]]
* [[零依赖架构设计|zh_cn-Zero-Dependency-Design]]
