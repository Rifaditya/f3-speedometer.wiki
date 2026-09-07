# HUD 输出与诊断

本页面详细列出了 **速度计 (Speedometer)** 在不同配置模式下渲染的 HUD 文本输出格式。

---

## 📊 HUD 输出信息框

| 显示模式 | 渲染输出格式 |
| :--- | :--- |
| **智能合并模式** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **独立 Speedometer** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **静止 / 休息** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 HUD 元素行结构分解

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **总速度 (`Speed: 4.30 b/s`)**：每秒方块数 (b/s) 的完整 3D 运动速度 ($X, Y, Z$)。
2. **单位标签 (`b/s`)**：每秒方块数 ($20.0\text{ ticks} = 1.0\text{ 秒}$)。
3. **水平分量 (`H: 4.30`)**：跨越 $X/Z$ 平面的地面速度。
4. **垂直分量 (`V: 0.00`)**：沿 $Y$ 轴的垂直高度速度。

---

## 🔗 相关页面

* [[智能合并与布局配置|zh_cn-Smart-Consolidation-and-Layouts]]
* [[速度数学与向量计算|zh_cn-Velocity-Math-and-Vectors]]
* [[动态 HUD 格式化|zh_cn-Dynamic-HUD-Formatting]]
