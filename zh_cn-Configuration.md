# 配置与选项

本页面记录了如何使用 Minecraft 原生调试屏幕选项配置 **速度计 (Speedometer)**。

---

## 📊 Configuration Infobox

| 配置系统 | 交互途径 |
| :--- | :--- |
| **配置框架** | 原版原生 F3 调试选项界面 (`DebugScreenEntryList`) |
| **Access Keybinding** | **`F3 + F6`** |
| **ConfigFile Location** | Native `options.txt` |
| **外部依赖** | **无** (无需 ModMenu、Cloth Config 或 YACL) |

---

## ⚙️ 如何访问与调整选项

```text
游戏内按 F3 + F6 -> 进入 F3 选项 -> 找到 "speedometer" -> 切换显示状态
```

1. 按下键盘上的 **`F3 + F6`** 打开原版 **F3 调试选项屏幕**。
2. 滚动找到 `speedometer`。
3. 点击循环切换显示模式：
   - **`在覆盖层中 (In Overlay)`**: Rendered whenever F3 debug overlay is active.
   - **`始终显示 (Always)`**: Continuously rendered on screen regardless of general F3 state.
   - **`关闭 (OFF)`**: Completely hidden.
4. 点击 **`Done`**（完成）保存设置。

---

## 🔗 相关页面

* [[智能合并与布局配置|zh_cn-Smart-Consolidation-and-Layouts]]
* [[HUD 输出与诊断|zh_cn-HUD-and-Diagnostics]]
