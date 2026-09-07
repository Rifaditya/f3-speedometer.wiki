# 구성 및 설정

이 페이지에서는 Minecraft 기본 디버그 옵션 화면을 사용하여 **속도계**를 설정하는 방법을 설명합니다.

---

## 📊 Configuration Infobox

| 설정 시스템 | 변경 방식 |
| :--- | :--- |
| **설정 프레임워크** | 네이티브 바닐라 F3 옵션 화면 (`DebugScreenEntryList`) |
| **Access Keybinding** | **`F3 + F6`** |
| **ConfigFile Location** | Native `options.txt` |
| **외부 의존성** | **없음** (ModMenu, Cloth Config, YACL 불필요) |

---

## ⚙️ 옵션 접근 및 조정 방법

```text
게임 내 F3 + F6 입력 -> F3 옵션 이동 -> "speedometer" 찾기 -> 표시 상태 전환
```

1. 키보드에서 **`F3 + F6`**을 눌러 바닐라 **F3 디버그 옵션 화면**을 엽니다.
2. 스크롤하여 `speedometer`를 찾습니다.
3. 클릭하여 표시 모드를 차례대로 전환합니다:
   - **`오버레이 내 (In Overlay)`**: Rendered whenever F3 debug overlay is active.
   - **`항상 표시 (Always)`**: Continuously rendered on screen regardless of general F3 state.
   - **`끄기 (OFF)`**: Completely hidden.
4. **`완료`**를 클릭하여 저장합니다.

---

## 🔗 관련 페이지

* [[스마트 통합 및 레이아웃 설정|ko_kr-Smart-Consolidation-and-Layouts]]
* [[HUD 출력 및 진단|ko_kr-HUD-and-Diagnostics]]
