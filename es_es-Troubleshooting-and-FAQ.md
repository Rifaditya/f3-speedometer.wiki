# Resolución de Problemas y Preguntas Frecuentes

Esta página responde a preguntas frecuentes y proporciona procedimientos de solución de problemas para **Velocímetro**.

---

## 📊 Cuadro de preguntas frecuentes (FAQ)

| Pregunta | Respuesta corta |
| :--- | :--- |
| **¿Se requiere Speedometer en el servidor?** | **No.** 100% lado del cliente. |
| **¿Funciona en servidores vainilla?** | **Sí.** Compatible con Vanilla, Spigot, Paper, Fabric y Forge. |
| **¿Por qué la velocidad muestra 0.00 b/s al estar quieto?** | Resuelto en v1.1.0+ usando `Entity.getKnownSpeed()` nativo. |
| **¿Cómo cambio el modo de visualización?** | Presiona **`F3 + F6`** dentro del juego. |

---

## ❓ Preguntas frecuentes detalladas

### P1: ¿Por qué veo tanto `blocks/tick` como `b/s` en la misma línea?
Este es el **Modo de consolidación inteligente**. Cuando se activan en `F3 + F6` tanto `player_speed` vainilla como `speedometer`, se unifican en una sola línea limpia.

### P2: ¿Cómo puedo mostrar ÚNICAMENTE bloques por segundo (`b/s`)?
1. Presiona **`F3 + F6`** para abrir las opciones de depuración.
2. Establece `player_speed` en **`OFF`**.
3. Establece `speedometer` en **`In Overlay`**.

---

## 🔧 Lista de verificación diagnóstica

Si Speedometer no aparece en tu superposición F3:
- [ ] Confirma que `speedometer-1.2.12+26.2.jar` está en tu carpeta `.minecraft/mods/`.
- [ ] Verifica que Fabric Loader esté actualizado a la versión `0.15.0+`.
- [ ] Presiona `F3 + F6` y verifica que `speedometer` NO esté en `OFF`.
- [ ] Asegúrate de que la pantalla de depuración `F3` esté activa.

---

## 🔗 Páginas relacionadas

* [[Consolidación Inteligente y Diseños|es_es-Smart-Consolidation-and-Layouts]]
* [[Configuración y Opciones|es_es-Configuration]]
* [[Portal Wiki de Velocímetro|es_es-Home]]
