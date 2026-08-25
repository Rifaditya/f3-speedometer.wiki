# 스마트 통합 및 레이아웃 설정

이 페이지에서는 **속도계**의 F3 오버레이 레이아웃 관리 및 스마트 1줄 통합 메커니즘을 설명합니다.

---

## 📊 Layout Matrix Infobox

| `player_speed` Status | `speedometer` Status | Rendered F3 Line Output | Mode Name |
| :--- | :--- | :--- | :--- |
| **Enabled** (`오버레이 내 (In Overlay)`) | **Enabled** (`오버레이 내 (In Overlay)`) | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` | **스마트 통합 모드** |
| **OFF** (`끄기 (OFF)`) | **Enabled** (`오버레이 내 (In Overlay)`) | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` | **단독 속도계 모드** |
| **Enabled** (`오버레이 내 (In Overlay)`) | **OFF** (`끄기 (OFF)`) | `Speed: 0.215 blocks/tick` | **순수 바닐라 모드** |
| **OFF** (`끄기 (OFF)`) | **OFF** (`끄기 (OFF)`) | *(Line Hidden)* | **비활성화 모드** |

---

## ⚙️ How to Toggle Options (`F3 + F6`)

1. Press **`F3 + F6`** while in game to open the vanilla **F3 Debug Options Screen**.
2. Scroll to locate `speedometer` and `player_speed`.
3. Click to cycle the display status for each entry:
   - `항상 표시 (Always)`: Always rendered regardless of general overlay toggles.
   - `오버레이 내 (In Overlay)`: Rendered whenever F3 debug overlay is active.
   - `끄기 (OFF)`: Completely hidden from the F3 screen.
4. Press `Done` or `Esc` to return to gameplay. Speedometer immediately re-evaluates the layout configuration without needing a game restart.

---

## 🔍 Smart Consolidation Mechanism

When both `player_speed` and `speedometer` are enabled, displaying two separate lines creates visual clutter:
```text
-- Cluttered Unconsolidated Output --
Speed: 0.215 blocks/tick
Speed: 4.30 b/s (H: 4.30, V: 0.00)
```

To solve this, `DebugEntryPlayerSpeedWrapper` intercepts the string line emitted by vanilla's `player_speed` entry and consolidates it:
```text
-- Smart Consolidated Output --
Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)
```

---

## 🔗 관련 페이지

* [[F3 디버그 화면 통합|ko_kr-F3-Debug-Integration]]
* [[동적 HUD 서식 지정|ko_kr-Dynamic-HUD-Formatting]]
* [[구성 및 설정|ko_kr-Configuration]]
