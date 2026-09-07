# 遊戲規則 (GameRules)

本頁面記錄了 **速度計 (Speedometer)** 的遊戲規則 (GameRules) 狀態（純客戶端運行，不修改伺服器規則）。

---

## 📊 遊戲規則系統資訊框

| Property | Details |
| :--- | :--- |
| **命名空間 GameRules** | 無 (架構設計有意省略) |
| **伺服端狀態變動** | 零變動 (純客戶端模組) |
| **多人連線相容性** | 原版伺服器、Fabric、Forge、Paper、Spigot 等通用 |
| **設定操作介面** | 遊戲內 `F3 + F6` 調試選項介面 |

---

## 💡 系統設計與純客戶端定位

* 速度計**不註冊任何命名空間 GameRules**，亦不改動伺服端註冊表。
* 可在**任何 Minecraft 伺服器**上順暢使用，無需在伺服端安裝模組或申請 OP 權限。
* 所有設定均在客戶端透過 `F3 + F6` 便捷完成。

---

## 🔗 相關頁面

* [[配置與選項|zh_tw-Configuration]]
* [[指令整合|zh_tw-Commands]]
* [[零依賴架構設計|zh_tw-Zero-Dependency-Design]]
