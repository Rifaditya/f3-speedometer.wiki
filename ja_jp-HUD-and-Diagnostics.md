# HUD 表示と診断

このページでは、各モードにおける HUD テキストの出力フォーマットを詳細に解説します。

---

## 📊 HUD Output Infobox

| Display Mode | Rendered Line Format |
| :--- | :--- |
| **Smart Consolidated** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **Standalone Speedometer** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **Stationary / Rest** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 Line Element Breakdown

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **Total Speed (`Speed: 4.30 b/s`)**: Total 3D movement velocity ($X, Y, Z$) in blocks per second.
2. **Unit Label (`b/s`)**: Blocks per second ($20.0\text{ ticks} = 1.0\text{ second}$).
3. **Horizontal Component (`H: 4.30`)**: Ground velocity across the $X/Z$ plane.
4. **Vertical Component (`V: 0.00`)**: Elevation velocity along the $Y$ axis.

---

## 🔗 関連ページ

* [[スマート統合とレイアウト設定|ja_jp-Smart-Consolidation-and-Layouts]]
* [[速度計算の数学とベクトル|ja_jp-Velocity-Math-and-Vectors]]
* [[動的 HUD フォーマット|ja_jp-Dynamic-HUD-Formatting]]
