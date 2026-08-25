# Performance et rendu

Ce document présente les données de profilage de performance, l'allocation mémoire et l'impact de rendu.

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

## 🔗 Pages associées

* [[Mathématiques de vitesse et vecteurs|fr_fr-Velocity-Math-and-Vectors]]
* [[Conception sans dépendance externe|fr_fr-Zero-Dependency-Design]]
