# Reglas de Juego (GameRules)

Esta página documenta las reglas de juego (GameRules) para **Velocímetro** (funciona 100% en cliente sin tocar el servidor).

---

## 📊 Cuadro del sistema GameRule

| Property | Details |
| :--- | :--- |
| **GameRules con espacio de nombres** | Ninguna (omitido intencionalmente) |
| **Modificación de estado del servidor** | Cero (mod puramente del lado del cliente) |
| **Compatibilidad multijugador** | Servidores vainilla, Fabric, Forge, Paper, Spigot |
| **Interfaz de configuración** | Pantalla de opciones de depuración `F3 + F6` en el juego |

---

## 💡 Diseño del sistema y alcance del lado del cliente

* Speedometer **no registra GameRules con espacio de nombres** ni modifica registros del servidor.
* Funciona en **cualquier servidor de Minecraft** sin requerir instalación del mod en el servidor ni permisos de OP.
* La configuración se maneja en el cliente mediante `F3 + F6`.

---

## 🔗 Páginas relacionadas

* [[Configuración y Opciones|es_es-Configuration]]
* [[Comandos|es_es-Commands]]
* [[Diseño de Cero Dependencias|es_es-Zero-Dependency-Design]]
