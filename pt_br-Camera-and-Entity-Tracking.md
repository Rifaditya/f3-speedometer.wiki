# Rastreamento de Câmera e Entidades

Esta página documenta a resolução segura de entidades ao alternar a perspectiva da câmera.

---

## 📊 Entity Tracking Infobox

| Camera Context | Evaluated Target | Speed Source |
| :--- | :--- | :--- |
| **Normal First/Third Person** | Player Entity (`client.player`) | `entity.getKnownSpeed()` |
| **Spectator Mode (Free Fly)** | Spectator Camera Entity | `entity.getKnownSpeed()` |
| **Spectator Mode (Mounted/Possessing Mob)** | Target Mob / Player | `entity.getKnownSpeed()` |
| **Mounted on Boat / Horse / Minecart** | Vehicle Entity | `entity.getKnownSpeed()` |
| **Null Entity Safety** | Fallback zero string | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔄 Entity Resolution Logic

```java
Entity entity = client.getCameraEntity();
if (entity == null) {
    entity = client.player;
}

if (entity == null) {
    displayer.addLine("Speed: 0.00 b/s (H: 0.00, V: 0.00)");
    return;
}
```

1. **`client.getCameraEntity()`**: Primary lookup that checks the current active rendering viewpoint.
2. **`entity == null` Fallback**: If the camera entity returns null, the code falls back to `client.player`.
3. **Null-Safety Guard**: If both camera entity and player are null, Speedometer safely outputs zero speed without causing crashes.

---

## 🔗 Páginas relacionadas

* [[Física de Veículos e Montarias|pt_br-Vehicle-and-Riding-Physics]]
* [[Matemática de Velocidade e Vetores|pt_br-Velocity-Math-and-Vectors]]
