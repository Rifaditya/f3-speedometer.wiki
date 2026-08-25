# 지상 정지 상태 속도 수정

이 페이지에서는 블록 위 정지 상태에서 발생하던 `1.57 m/s` 잔류 중력 표시 오류 해결 과정을 설명합니다.

---

## 📊 Ground Rest Fix Infobox

| Aspect | Legacy Implementation (v1.0.0) | Modern Implementation (v1.1.0+) |
| :--- | :--- | :--- |
| **Physics Method** | Custom position delta ($\Delta p = p_t - p_{t-1}$) | Vanilla `Entity.getKnownSpeed()` API |
| **Resting Speed Issue** | Showed $1.57\text{ m/s}$ due to gravity resets | Shows $0.00\text{ b/s}$ cleanly when stationary |
| **Ground Detection** | Ad-hoc block collision checks | Native Minecraft velocity vector management |
| **Accuracy** | Prone to tick rounding errors | 100% precision aligned with vanilla physics |

---

## 🛠 Problem & Solution Analysis

### The Legacy Resting Artifact
In early releases (v1.0.0), calculating velocity by subtracting coordinates between consecutive frames caused a bug: when standing on solid ground, Minecraft continuously resets downward velocity ($v_y \approx -0.0784$). This was recorded as movement ($1.57\text{ m/s}$).

### The Fix: Native `getKnownSpeed()` Integration
Starting in v1.1.0, Speedometer eliminated custom position delta calculations in favor of Minecraft's native `Entity.getKnownSpeed()` API:

```java
Vec3 knownSpeed = entity.getKnownSpeed();
```

Stationary players cleanly report $(0.00, 0.00, 0.00)$, yielding $0.00\text{ b/s}$.

---

## 🔗 관련 페이지

* [[속도 수학 및 벡터 계산|ko_kr-Velocity-Math-and-Vectors]]
* [[버전 호환성 및 수명 주기|ko_kr-Version-Compatibility]]
