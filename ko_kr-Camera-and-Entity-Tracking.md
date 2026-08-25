# 카메라 및 엔티티 추적

이 페이지에서는 카메라 시점 전환 시 측정 대상 엔티티를 안전하게 확인하는 논리를 설명합니다.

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

## 🔗 관련 페이지

* [[탈것 및 탑승 물리|ko_kr-Vehicle-and-Riding-Physics]]
* [[속도 수학 및 벡터 계산|ko_kr-Velocity-Math-and-Vectors]]
