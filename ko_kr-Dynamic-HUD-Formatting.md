# 동적 HUD 서식 지정

이 페이지에서는 HUD 텍스트 상자의 떨림을 방지하는 동적 서식 지정 엔진에 대해 설명합니다.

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

## 🔗 관련 페이지

* [[스마트 통합 및 레이아웃 설정|ko_kr-Smart-Consolidation-and-Layouts]]
* [[지상 정지 상태 속도 수정|ko_kr-Ground-Rest-Fixes]]
