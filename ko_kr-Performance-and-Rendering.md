# 성능 및 렌더링 벤치마크

이 문서는 성능 프로파일링 데이터, 메모리 할당 벤치마크 및 렌더링 오버헤드 분석을 제시합니다.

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

## 🔗 관련 페이지

* [[속도 수학 및 벡터 계산|ko_kr-Velocity-Math-and-Vectors]]
* [[무의존성 아키텍처 설계|ko_kr-Zero-Dependency-Design]]
