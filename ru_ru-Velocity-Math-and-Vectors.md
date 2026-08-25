# Математика скорости и векторы

На этой странице подробно описаны математические формулы, векторная механика и коэффициенты преобразования тиков в секунды, используемые в **Спидометре**.

---

## 📊 数学 / Math Infobox

| Property | Formula / Value |
| :--- | :--- |
| **Vanilla Tick Rate** | $20.0\text{ ticks} = 1.0\text{ second}$ |
| **Native Speed Source** | `entity.getKnownSpeed()` ($\text{Vec3}$) |
| **Total 3D Speed ($S$)** | $S = \sqrt{v_x^2 + v_y^2 + v_z^2} \times 20.0$ |
| **Horizontal Speed ($H$)** | $H = \sqrt{v_x^2 + v_z^2} \times 20.0$ |
| **Vertical Speed ($V$)** | $V = |v_y| \times 20.0$ |
| **Unit of Measurement** | блоков в секунду (б/с) |
| **Display Precision** | `%.2f` (`Locale.ROOT`) |

---

## 🧮 Mathematical Formulas

Minecraft calculates entity movement internally per tick. Let $\vec{v} = (v_x, v_y, v_z)$ represent the velocity vector returned by `entity.getKnownSpeed()` in units of $\text{blocks/tick}$.

### 1. Total 3D Velocity Conversion
$$S_{\text{bps}} = \|\vec{v}\| \times 20.0 = \sqrt{v_x^2 + v_y^2 + v_z^2} \times 20.0$$

### 2. Horizontal Velocity ($H$)
$$H_{\text{bps}} = \sqrt{v_x^2 + v_z^2} \times 20.0$$

### 3. Vertical Velocity ($V$)
$$V_{\text{bps}} = |v_y| \times 20.0$$

---

## 🔄 Tick-to-Second Conversion Matrix

| Movement Action | Raw Velocity ($\text{blocks/tick}$) | Horizontal ($H$) | Vertical ($V$) | Speedometer Output (b/s) |
| :--- | :--- | :--- | :--- | :--- |
| **Ходьба** | $0.215\text{ b/t}$ | $4.30\text{ b/s}$ | $0.00\text{ b/s}$ | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Бег** | $0.280\text{ b/t}$ | $5.60\text{ b/s}$ | $0.00\text{ b/s}$ | `Speed: 5.60 b/s (H: 5.60, V: 0.00)` |
| **Бег с прыжками** | $0.340\text{ b/t}$ | $6.20\text{ b/s}$ | $2.42\text{ b/s}$ | `Speed: 6.66 b/s (H: 6.20, V: 2.42)` |
| **Лодка (Синий лёд)** | $3.500\text{ b/t}$ | $70.00\text{ b/s}$ | $0.00\text{ b/s}$ | `Speed: 70.00 b/s (H: 70.00, V: 0.00)` |
| **Пикирование на элитрах** | $2.500\text{ b/t}$ | $30.00\text{ b/s}$ | $40.00\text{ b/s}$ | `Speed: 50.00 b/s (H: 30.00, V: 40.00)` |

---

## 🔗 Связанные страницы

* [[Интеграция с экраном отладки F3|ru_ru-F3-Debug-Integration]]
* [[Динамическое форматирование HUD|ru_ru-Dynamic-HUD-Formatting]]
* [[Исправление скорости в состоянии покоя|ru_ru-Ground-Rest-Fixes]]
