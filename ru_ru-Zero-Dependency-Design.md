# Архитектура с нулевыми зависимостями

В этом документе подробно описаны инженерные причины и преимущества архитектуры **со 100% нулевыми зависимостями**.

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

## 🔗 Связанные страницы

* [[Производительность и рендеринг|ru_ru-Performance-and-Rendering]]
* [[Архитектура пакетов и миксины|ru_ru-Architecture-and-Mixins]]
