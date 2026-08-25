# 零依賴架構設計

本文件詳細闡述了 **速度計 (Speedometer)** 採用 **100% 零依賴** 設計架構的工程考量與優勢。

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

## 🔗 相關頁面

* [[效能開銷與渲染基準|zh_tw-Performance-and-Rendering]]
* [[架構與 Mixin 注入|zh_tw-Architecture-and-Mixins]]
