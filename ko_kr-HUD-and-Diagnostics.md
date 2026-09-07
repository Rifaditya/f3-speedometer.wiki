# HUD 출력 및 진단

이 페이지에서는 각 모드별 HUD 텍스트 출력 서식을 자세히 분석합니다.

---

## 📊 HUD 출력 정보 상자

| 표시 모드 | 렌더링 행 형식 |
| :--- | :--- |
| **스마트 통합 표시** | `Speed: 0.215 blocks/tick, 4.30 b/s (H: 4.30, V: 0.00)` |
| **단독 Speedometer** | `Speed: 4.30 b/s (H: 4.30, V: 0.00)` |
| **Pure Vanilla** | `Speed: 0.215 blocks/tick` |
| **정지 / 휴식** | `Speed: 0.00 b/s (H: 0.00, V: 0.00)` |

---

## 🔍 행 요소 상세 분석

```text
Speed: 4.30 b/s (H: 4.30, V: 0.00)
|---1---| |-2--|      |-3--|   |-4--|
```

1. **총 속도 (`Speed: 4.30 b/s`)**: 초당 블록 수(b/s) 단위의 전체 3D 이동 속도 ($X, Y, Z$).
2. **단위 레이블 (`b/s`)**: 초당 블록 수 ($20.0\text{ 틱} = 1.0\text{ 초}$).
3. **수평 성분 (`H: 4.30`)**: $X/Z$ 평면상의 지상 이동 속도.
4. **수직 성분 (`V: 0.00`)** : $Y$ 축을 따른 수직 고도 속도.

---

## 🔗 관련 페이지

* [[스마트 통합 및 레이아웃 설정|ko_kr-Smart-Consolidation-and-Layouts]]
* [[속도 수학 및 벡터 계산|ko_kr-Velocity-Math-and-Vectors]]
* [[동적 HUD 서식 지정|ko_kr-Dynamic-HUD-Formatting]]
