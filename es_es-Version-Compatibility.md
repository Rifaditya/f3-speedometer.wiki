# Compatibilidad de Versiones y Ciclo de Vida

Esta página documenta la matriz de compatibilidad de Minecraft, límites de dependencias e historial de versiones.

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir cambios no publicados en CurseForge y Modrinth.

---

## 📊 Matriz de compatibilidad de Minecraft

| Versión de Minecraft | Versión de Speedometer | Etiqueta de compilación | Estado de soporte | JDK principal |
| :--- | :--- | :--- | :--- | :--- |
| **MC 26.3** | **1.2.12+26.3** | `speedometer-1.2.12+26.3.jar` | **Active / Latest** | **JDK 25** |
| **MC 26.2** | **1.2.12+26.2** | `speedometer-1.2.12+26.2.jar` | **Active / Stable** | **JDK 25** |
| **MC 26.2** | **1.2.2-26.2** | `speedometer-1.2.2-26.2.jar` | Versión anterior | JDK 25 |
| **MC 26.2** | **1.2.1-26.2** | `speedometer-1.2.1-26.2.jar` | Versión anterior | JDK 25 |
| **MC 26.2** | **1.1.0-26.2** | `f3-speedometer-1.1.0-26.2.jar` | Versión anterior | JDK 25 |
| **MC 26.2** | **1.0.0-26.2** | `f3-speedometer-1.0.0-26.2.jar` | Versión inicial | JDK 25 |

---

## 🔒 Especificación de límites de dependencia (`fabric.mod.json`)

```json
"depends": {
  "fabricloader": ">=0.15.0",
  "minecraft": ">=26.2"
}
```

---

## 📜 Evolución de versiones y notas de migración

1. **v1.0.0 – Versión inicial**: Superposición nativa en pantalla F3 mostrando la velocidad del jugador en bloques por segundo (b/s).
2. **v1.1.0 – Alineación con motor vanilla**: Migración del cálculo físico delta personalizado a la API nativa `Entity.getKnownSpeed()`.
3. **v1.2.1 – Consolidación inteligente**: Introducción del patrón contenedor `DebugEntryPlayerSpeedWrapper`.
4. **v1.2.12 – Localización universal**: Soporte completo de traducción en 10 idiomas.

---

## 🔗 Páginas relacionadas

* [[Guía de Minecraft 26.2|es_es-Minecraft-26.2-Guide]]
* [[Arquitectura y Mixins|es_es-Architecture-and-Mixins]]
