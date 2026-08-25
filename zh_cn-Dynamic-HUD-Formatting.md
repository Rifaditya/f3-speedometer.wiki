# 动态 HUD 格式化

本页面记录了 **速度计 (Speedometer)** 用于消除 HUD 抖动和文本框大小突变问题的动态字符串格式化引擎。

---

## 📊 Formatting Specification Infobox

| Property | Details |
| :--- | :--- |
| **Locale System** | `Locale.ROOT` (Guarantees `.` decimal separator worldwide) |
| **Format Specifier** | `%.2f` (Dynamic floating point conversion) |
| **Legacy Rigid Pattern (Banned)** | `%6.2f` (Fixed 6-char width with space padding) |
| **Current Pattern** | `String.format(Locale.ROOT, "Speed: %.2f b/s (H: %.2f, V: %.2f)", targetSpeed, targetHoriz, targetVert)` |

---

## 🛠 Solving String Jitter & Padding Issues

### Legacy Fixed Width Bug (`%6.2f`)
```text
"Speed:   4.30 b/s (H:   4.30, V:   0.00)"  <-- Unnecessary space gaps
```

### Modern Dynamic Specifier (`%.2f`)
```text
"Speed: 4.30 b/s (H: 4.30, V: 0.00)"
"Speed: 70.00 b/s (H: 70.00, V: 0.00)"
```
This ensures smooth text box resizing, zero horizontal jitter, and consistent decimal separation regardless of system language settings.

---

## 🔗 相关页面

* [[智能合并与布局配置|zh_cn-Smart-Consolidation-and-Layouts]]
* [[地面静止速度修复|zh_cn-Ground-Rest-Fixes]]
