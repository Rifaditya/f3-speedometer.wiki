# Null-Abhängigkeiten-Design

Dieses Dokument erläutert die technischen Gründe für das **100% abhängigkeitsfreie** Design.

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

## 🔗 Verwandte Seiten

* [[Leistung & Rendering-Benchmarks|de_de-Performance-and-Rendering]]
* [[Architektur & Mixin-Übersicht|de_de-Architecture-and-Mixins]]
