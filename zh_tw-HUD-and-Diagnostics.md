# HUD 輸出與診斷

本頁面詳細列出了 **速度計 (Speedometer)** 在不同配置模式下渲染的 HUD 文字輸出格式。

---

## 📊 HUD 輸出資訊框

| 顯示模式 | 渲染輸出格式 |
| :--- | :--- |
| **智慧合併模式** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **獨立 Speedometer** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **靜止 / 休息** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 HUD 元素行結構分解

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **總速度 (`Speed: 4.30 b/s`)**：每秒方塊數 (b/s) 的完整 3D 運動速度 ($X, Y, Z$)。
2. **單位標籤 (`b/s`)**：每秒方塊數 ($20.0\text{ ticks} = 1.0\text{ 秒}$)。
3. **水平分量 (`H: 4.30`)**：跨越 $X/Z$ 平面的地面速度。
4. **垂直分量 (`V: 0.00`)**：沿 $Y$ 軸的垂直高度速度。

---

## 🔗 相關頁面

* [[智慧合併與佈局配置|zh_tw-Smart-Consolidation-and-Layouts]]
* [[速度數學與向量計算|zh_tw-Velocity-Math-and-Vectors]]
* [[動態 HUD 格式化|zh_tw-Dynamic-HUD-Formatting]]
