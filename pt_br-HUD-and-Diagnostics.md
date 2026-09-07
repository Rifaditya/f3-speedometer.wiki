# Saída HUD e Diagnósticos

Esta página detalha os formatos de saída de texto do HUD renderizados pelo **Velocímetro**.

---

## 📊 Ficha de exibição no HUD

| Modo de exibição | Formato da linha renderizada |
| :--- | :--- |
| **Consolidação inteligente** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **Speedometer independente** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **Parado / Em repouso** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 Detalhamento dos elementos da linha

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **Velocidade total (`Speed: 4.30 b/s`)**: Velocidade 3D total ($X, Y, Z$) em blocos por segundo.
2. **Rótulo de unidade (`b/s`)**: Blocos por segundo ($20.0\text{ ticks} = 1.0\text{ segundo}$).
3. **Componente horizontal (`H: 4.30`)**: Velocidade terrestre no plano $X/Z$.
4. **Componente vertical (`V: 0.00`)**: Velocidade de elevação no eixo $Y$.

---

## 🔗 Páginas relacionadas

* [[Consolidação Inteligente e Layouts|pt_br-Smart-Consolidation-and-Layouts]]
* [[Matemática de Velocidade e Vetores|pt_br-Velocity-Math-and-Vectors]]
* [[Formatação Dinâmica do HUD|pt_br-Dynamic-HUD-Formatting]]
