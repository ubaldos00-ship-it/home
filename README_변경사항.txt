tenar_v367 변경사항 · 저장: 2026-12-20 KST

[주제] 홈 카톡/링크 공유 미리보기(OG) 정리
대상: index.html (v126), og_preview.png(신규)

[변경 내용]
1) 제목·og:title·twitter:title 에서 "v1.8" 버전 제거.
   → 「농작물생산조사 현장지원 · 텐아르」
2) 전용 미리보기 이미지 og_preview.png (1200x630) 신설.
   - 흰 배경에 QR + 제목 + 전체 주소 배치.
   - QR 내용 = https://m.site.naver.com/26ZBJ (네이버 단축링크, 인페이지 QR모달과 동일).
   - 표시 주소 텍스트 = https://ubaldos00-ship-it.github.io/home
   - 카톡 표준 비율(1200x630)이라 크롭돼도 QR 전부 보임.
3) 메타 추가: og:image, og:image:width(1200)/height(630), og:image:alt, twitter:image.
   twitter:card summary → summary_large_image.
4) og:url = https://ubaldos00-ship-it.github.io/home/ (유지, 정상 확인).
5) 본문·기능·다른 메타 무변경.

[업로드]
- index.html 과 og_preview.png 를 같은 폴더(/home/)에 함께 올릴 것.
- 캐시 무효화 쿼리 ?v=367 적용(og:image·twitter:image).
- 카톡이 옛 미리보기 캐시하면 카카오 디버거에서 강제 초기화:
  https://developers.kakao.com/tool/clear/og
  (주소 https://ubaldos00-ship-it.github.io/home/ 입력 후 초기화)

[검증]
- index.html 인라인 스크립트 node --check 12블록 통과.
- og_preview.png QR 픽셀 대조: 네이버 단축링크 QR과 일치 확인.
