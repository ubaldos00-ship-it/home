tenar_v376 변경사항 · 저장: 2026-12-23 18:19 KST

[대상] map_libre v288 → v289 (1파일)

[변경] 날씨 칩 가로 길이 수정 (PC)
- PC(넓은 화면)에서 날씨 칩이 가로로 길게 늘어났다.
- 원인: 부모 flex가 칩을 교차축으로 늘렸다(stretch).
- 수정: align-self:flex-start + width:fit-content로 내용만큼만 보이게.
- 상한 min(70vw, 360px).

[무변경]
- CSS 1곳만 바꿨다. 다른 기능·계산·데이터 무변경.

[올릴 파일] (이 README는 올리지 않는다)
- map_libre.html  → 저장소 home
