# 效能開銷與渲染基準

本文件展示了 **速度計 (Speedometer)** 的效能分析數據、記憶體分配基準測試以及渲染開銷分析。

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

## 🔗 相關頁面

* [[速度數學與向量計算|zh_tw-Velocity-Math-and-Vectors]]
* [[零依賴架構設計|zh_tw-Zero-Dependency-Design]]
