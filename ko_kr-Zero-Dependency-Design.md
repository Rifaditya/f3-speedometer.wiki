# 무의존성 아키텍처 설계

이 문서는 **100% 무의존성** 아키텍처 설계의 기술적 이유와 이점을 설명합니다.

---

## 📊 Dependency Comparison Infobox

| Category | Standard Fabric Mod | Speedometer |
| :--- | :--- | :--- |
| **Fabric Loader Requirement** | `0.15.0+` | `0.15.0+` |
| **Fabric API Requirement** | Required (`fabric-api`) | **Not Required (0 Dependencies)** |
| **GUI Framework Requirement** | Required (`cloth-config` / `yacl`) | **Not Required (Uses Vanilla F3+F6)** |
| **JAR File Size** | $\sim 500\text{ KB} - 2\text{ MB}$ | **$\sim 78\text{ KB}$** |
| **Initialization Overhead** | $\sim 50 - 200\text{ ms}$ | **$< 1\text{ ms}$** |

---

## 💡 Rationale & Benefits

1. **Maximum Portability & Compatibility**: Zero external library breakage risks.
2. **Zero Overhead**: Loads in $< 1\text{ ms}$ at game launch.
3. **Ultra-Lightweight Footprint**: Compiled JAR under $80\text{ KB}$.

---

## 🔗 관련 페이지

* [[성능 및 렌더링 벤치마크|ko_kr-Performance-and-Rendering]]
* [[패키지 아키텍처 및 믹스인|ko_kr-Architecture-and-Mixins]]
