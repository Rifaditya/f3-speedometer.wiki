# Resolución de Problemas y Preguntas Frecuentes

Esta página responde a preguntas frecuentes y proporciona procedimientos de solución de problemas para **Velocímetro**.

---

## 📊 FAQ Infobox

| Question | Short Answer |
| :--- | :--- |
| **Is Speedometer required on the server?** | **No.** 100% client-side. |
| **Does it work on vanilla servers?** | **Yes.** Compatible with Vanilla, Spigot, Paper, Fabric, and Forge. |
| **Why is speed shown as 0.00 b/s when standing still?** | Resolved in v1.1.0+ using native `Entity.getKnownSpeed()`. |
| **How do I toggle the display mode?** | Press **`F3 + F6`** in game. |

---

## ❓ Frequently Asked Questions

### Q1: Why do I see both `blocks/tick` and `b/s` on the same line?
This is **Smart Consolidation Mode**. When both vanilla's `player_speed` and Speedometer's `speedometer` are enabled in `F3 + F6`, they are unified into one clean line.

### Q2: How can I show ONLY blocks per second (`b/s`)?
1. Press **`F3 + F6`** to open Debug Options.
2. Set `player_speed` to **`OFF`**.
3. Set `speedometer` to **`In Overlay`**.

---

## 🔧 Diagnostic Checklist

If Speedometer does not appear in your F3 overlay:
- [ ] Confirm `speedometer-1.2.12+26.2.jar` is in your `.minecraft/mods/` folder.
- [ ] Verify Fabric Loader is updated to version `0.15.0+`.
- [ ] Press `F3 + F6` and verify `speedometer` is NOT set to `OFF`.
- [ ] Ensure `F3` debug screen is active.

---

## 🔗 Páginas relacionadas

* [[Consolidación Inteligente y Diseños|es_es-Smart-Consolidation-and-Layouts]]
* [[Configuración y Opciones|es_es-Configuration]]
* [[Portal Wiki de Velocímetro|es_es-Home]]
