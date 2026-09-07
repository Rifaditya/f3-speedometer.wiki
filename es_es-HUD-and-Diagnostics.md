# Salida HUD y Diagnósticos

Esta página detalla los formatos de salida de texto del HUD renderizados por **Velocímetro** en diferentes configuraciones.

---

## 📊 Cuadro informativo de visualización en pantalla (HUD)

| Modo de visualización | Formato de línea renderizada |
| :--- | :--- |
| **Consolidado inteligente** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **Speedometer independiente** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **Inmóvil / En reposo** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 Desglose de elementos de línea

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **Velocidad total (`Speed: 4.30 b/s`)**: Velocidad 3D completa ($X, Y, Z$) en bloques por segundo.
2. **Etiqueta de unidad (`b/s`)**: Bloques por segundo ($20.0\text{ ticks} = 1.0\text{ segundo}$).
3. **Componente horizontal (`H: 4.30`)**: Velocidad terrestre en el plano $X/Z$.
4. **Componente vertical (`V: 0.00`)**: Velocidad de elevación en el eje $Y$.

---

## 🔗 Páginas relacionadas

* [[Consolidación Inteligente y Diseños|es_es-Smart-Consolidation-and-Layouts]]
* [[Matemáticas de Velocidad y Vectores|es_es-Velocity-Math-and-Vectors]]
* [[Formateo Dinámico de HUD|es_es-Dynamic-HUD-Formatting]]
