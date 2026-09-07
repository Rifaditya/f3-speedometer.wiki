# Portal Wiki de Velocímetro

🇪🇸 **Español** | [[🇺🇸 English|Home]]

¡Bienvenido a la Wiki oficial de **Velocímetro (Speedometer)**! Speedometer es un mod ligero para Minecraft Fabric del lado del cliente con **100% cero dependencias externas**, diseñado para mostrar la velocidad de movimiento del jugador y entidades en **bloques por segundo (b/s)** directamente en la pantalla de depuración F3.

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir cambios no publicados en CurseForge y Modrinth.

---

## 📊 Infobox de Resumen del Mod

| Property | Details |
| :--- | :--- |
| **Mod Name** | Velocímetro (`Speedometer`) |
| **Mod ID** | `speedometer` |
| **Collection Track** | **Vanilla Outsider Collection** |
| **Target Minecraft Version** | **26.2** (`>=26.2-`) |
| **Environment** | **Client-Side Only** (`client`) |
| **Dependencies** | **Fabric Loader** (`>=0.15.0`) |
| **Licencia** | **Licencia Pública General de GNU v3.0 (GPLv3)** |
| **Author / Developer** | **Dasik (Rifaditya)** |

---

## 💡 Filosofía de Diseño y Propósito

En Minecraft vanilla, las mecánicas de movimiento se calculan por tick (20 ticks = 1 segundo). En Minecraft 26.3+, se introdujo la línea `player_speed` en `bloques/tick`. Sin embargo, los jugadores y administradores miden naturalmente la velocidad en **bloques por segundo (b/s)**.

**Velocímetro (Speedometer)** une estos mundos respetando la estética vanilla:

1. **Zero External Dependencies**: Fabric Loader 以外の追加ライブラリは一切不要です。
2. **Native F3 Registration**: Minecraft 26.2+ の `DebugScreenEntries` エンジンに直接登録されます。
3. **Smart Consolidation**: バニラ 26.3+ の `player_speed` 行と賢く 1 行に統合します。
4. **Detailed Vector Breakdown**: 合計 3D 速度、水平地上速度 (**H**)、垂直速度 (**V**) を分離表示します。

---

## 📦 Versiones de Minecraft Compatibles

* [[Guía de Minecraft 26.2|es_es-Minecraft-26.2-Guide]]
* [[Compatibilidad de Versiones y Ciclo de Vida|es_es-Version-Compatibility]]

---

## 🎮 Guías del Jugador y Características

* [[Matemáticas de Velocidad y Vectores|es_es-Velocity-Math-and-Vectors]]
* [[Integración con Pantalla de Depuración F3|es_es-F3-Debug-Integration]]
* [[Consolidación Inteligente y Diseños|es_es-Smart-Consolidation-and-Layouts]]
* [[Física de Vehículos y Monturas|es_es-Vehicle-and-Riding-Physics]]
* [[Formateo Dinámico de HUD|es_es-Dynamic-HUD-Formatting]]
* [[Seguimiento de Cámara y Entidades|es_es-Camera-and-Entity-Tracking]]
* [[Corrección de Velocidad en Reposo|es_es-Ground-Rest-Fixes]]
* [[Integración de Progresos|es_es-Advancements]]
* [[Reglas de Juego (GameRules)|es_es-GameRules]]
* [[Comandos|es_es-Commands]]
* [[Configuración y Opciones|es_es-Configuration]]
* [[Salida HUD y Diagnósticos|es_es-HUD-and-Diagnostics]]

---

## 💻 Referencia Técnica y para Desarrolladores

* [[Configuración de Desarrollo y Compilación|es_es-Developer-Setup-and-Building]]
* [[Arquitectura y Mixins|es_es-Architecture-and-Mixins]]
* [[API e Integración de Addons|es_es-API-and-Addon-Integration]]
* [[Diseño de Cero Dependencias|es_es-Zero-Dependency-Design]]
* [[Rendimiento y Renderizado|es_es-Performance-and-Rendering]]
* [[Resolución de Problemas y Preguntas Frecuentes|es_es-Troubleshooting-and-FAQ]]
