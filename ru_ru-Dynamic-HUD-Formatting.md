# Динамическое форматирование HUD

На этой странице описан движок динамического форматирования строк в **Спидометре**, предотвращающий дрожание интерфейса.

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

## 🔗 Связанные страницы

* [[Умное объединение и макеты|ru_ru-Smart-Consolidation-and-Layouts]]
* [[Исправление скорости в состоянии покоя|ru_ru-Ground-Rest-Fixes]]
