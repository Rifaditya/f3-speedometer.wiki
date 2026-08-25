# 速度計算の数学とベクトル

このページでは、**スピードメーター** がプレイヤーやエンティティの速度を計算するために使用する数学公式、ベクトル力学、および tick-to-second 換算を解説します。

---

## 📊 数学 / Math Infobox

| Property | Formula / Value |
| :--- | :--- |
| **Vanilla Tick Rate** | $20.0\text{ ticks} = 1.0\text{ second}$ |
| **Native Speed Source** | `entity.getKnownSpeed()` ($\text{Vec3}$) |
| **Total 3D Speed ($S$)** | $S = \sqrt{v_x^2 + v_y^2 + v_z^2} \times 20.0$ |
| **Horizontal Speed ($H$)** | $H = \sqrt{v_x^2 + v_z^2} \times 20.0$ |
| **Vertical Speed ($V$)** | $V = |v_y| \times 20.0$ |
| **Unit of Measurement** | ブロック/秒 (b/s) |
| **Display Precision** | `%.2f` (`Locale.ROOT`) |

---

## 🧮 Mathematical Formulas

Minecraft calculates entity movement internally per tick. Let $\vec{v} = (v_x, v_y, v_z)$ represent the velocity vector returned by `entity.getKnownSpeed()` in units of $\text{blocks/tick}$.

### 1. Total 3D Velocity Conversion
$$S_{\text{bps}} = \|\vec{v}\| \times 20.0 = \sqrt{v_x^2 + v_y^2 + v_z^2} \times 20.0$$

### 2. Horizontal Velocity ($H$)
$$H_{\text{bps}} = \sqrt{v_x^2 + v_z^2} \times 20.0$$

### 3. Vertical Velocity ($V$)
$$V_{\text{bps}} = |v_y| \times 20.0$$

---

## 🔄 Tick-to-Second Conversion Matrix

| Movement Action | Raw Velocity ($\text{blocks/tick}$) | Horizontal ($H$) | Vertical ($V$) | Speedometer Output (b/s) |
| :--- | :--- | :--- | :--- | :--- |
| **歩行** | $0.215\text{ b/t}$ | $4.30\text{ b/s}$ | $0.00\text{ b/s}$ | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **ダッシュ** | $0.280\text{ b/t}$ | $5.60\text{ b/s}$ | $0.00\text{ b/s}$ | `Speed: 5.60 b/s (H: 5.60, V: 0.00)` |
| **ダッシュジャンプ** | $0.340\text{ b/t}$ | $6.20\text{ b/s}$ | $2.42\text{ b/s}$ | `Speed: 6.66 b/s (H: 6.20, V: 2.42)` |
| **ボート (青氷)** | $3.500\text{ b/t}$ | $70.00\text{ b/s}$ | $0.00\text{ b/s}$ | `Speed: 70.00 b/s (H: 70.00, V: 0.00)` |
| **エリトラ急降下** | $2.500\text{ b/t}$ | $30.00\text{ b/s}$ | $40.00\text{ b/s}$ | `Speed: 50.00 b/s (H: 30.00, V: 40.00)` |

---

## 🔗 関連ページ

* [[F3 デバッグ画面への統合|ja_jp-F3-Debug-Integration]]
* [[動的 HUD フォーマット|ja_jp-Dynamic-HUD-Formatting]]
* [[静止時速度のアーティファクト修正|ja_jp-Ground-Rest-Fixes]]
