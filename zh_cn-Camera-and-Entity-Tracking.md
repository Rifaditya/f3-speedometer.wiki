# 摄像机与实体追踪

本页面记录了 **速度计 (Speedometer)** 在摄像机视角或玩家状态改变时如何安全解析目标实体。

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

## 🔗 相关页面

* [[载具与骑乘物理|zh_cn-Vehicle-and-Riding-Physics]]
* [[速度数学与向量计算|zh_cn-Velocity-Math-and-Vectors]]
