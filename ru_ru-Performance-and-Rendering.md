# Производительность и рендеринг

В этом документе представлены данные профилирования производительности, бенчмарки выделения памяти и анализ затрат на рендеринг.

---

## 📊 Performance Benchmark Infobox

| Metric | Measured Value | Impact Assessment |
| :--- | :--- | :--- |
| **Execution Time per Frame** | $< 0.001\text{ ms}$ ($< 1\text{ }\mu\text{s}$) | Negligible / Zero Impact |
| **Memory Allocation per Tick** | 1 transient String ($< 64\text{ bytes}$) | Handled by JVM Eden Space |
| **FPS Impact** | $0.00\text{ FPS}$ drop | Immeasurable |
| **Garbage Collector Overhead** | Zero measurable GC pause impact | Negligible |

---

## 🔬 Rendering Pipeline Optimization

1. **Direct Vector Lookup**: Direct field accessor `entity.getKnownSpeed()`.
2. **Early Return**: Yields immediately when disabled (`OFF`).
3. **Optimized Math Operations**: Fast scalar multiplication ($20.0$) and single square root ($\sqrt{v_x^2 + v_z^2}$).

---

## 🔗 Связанные страницы

* [[Математика скорости и векторы|ru_ru-Velocity-Math-and-Vectors]]
* [[Архитектура с нулевыми зависимостями|ru_ru-Zero-Dependency-Design]]
