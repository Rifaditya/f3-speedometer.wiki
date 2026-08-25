# Вывод HUD и диагностика

На этой странице подробно описаны форматы текстового вывода HUD, формируемые **Спидометром** при различных настройках.

---

## 📊 HUD Output Infobox

| Display Mode | Rendered Line Format |
| :--- | :--- |
| **Smart Consolidated** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **Standalone Speedometer** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **Stationary / Rest** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 Line Element Breakdown

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **Total Speed (`Speed: 4.30 b/s`)**: Total 3D movement velocity ($X, Y, Z$) in blocks per second.
2. **Unit Label (`b/s`)**: Blocks per second ($20.0\text{ ticks} = 1.0\text{ second}$).
3. **Horizontal Component (`H: 4.30`)**: Ground velocity across the $X/Z$ plane.
4. **Vertical Component (`V: 0.00`)**: Elevation velocity along the $Y$ axis.

---

## 🔗 Связанные страницы

* [[Умное объединение и макеты|ru_ru-Smart-Consolidation-and-Layouts]]
* [[Математика скорости и векторы|ru_ru-Velocity-Math-and-Vectors]]
* [[Динамическое форматирование HUD|ru_ru-Dynamic-HUD-Formatting]]
