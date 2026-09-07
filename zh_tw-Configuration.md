# 配置與選項

本頁面記錄了如何使用 Minecraft 原生除錯螢幕選項配置 **速度計 (Speedometer)**。

---

## 📊 Configuration Infobox

| 設定系統 | 互動途徑 |
| :--- | :--- |
| **設定架構** | 原版原生 F3 調試選項介面 (`DebugScreenEntryList`) |
| **Access Keybinding** | **`F3 + F6`** |
| **ConfigFile Location** | Native `options.txt` |
| **外部依賴** | **無** (無需 ModMenu、Cloth Config 或 YACL) |

---

## ⚙️ 如何存取與調整選項

```text
遊戲內按 F3 + F6 -> 進入 F3 選項 -> 找到 "speedometer" -> 切換顯示狀態
```

1. 按下鍵盤上的 **`F3 + F6`** 開啟原版 **F3 除錯選項螢幕**。
2. 捲動找到 `speedometer`。
3. 點選循環切換顯示模式：
   - **`在覆蓋層中 (In Overlay)`**: Rendered whenever F3 debug overlay is active.
   - **`始終顯示 (Always)`**: Continuously rendered on screen regardless of general F3 state.
   - **`關閉 (OFF)`**: Completely hidden.
4. 點選 **`Done`**（完成）儲存設定。

---

## 🔗 相關頁面

* [[智慧合併與佈局配置|zh_tw-Smart-Consolidation-and-Layouts]]
* [[HUD 輸出與診斷|zh_tw-HUD-and-Diagnostics]]
