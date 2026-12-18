════════════════════════════════════════════════════════════════
 텐아르(TEN-AR) v362 · 변경사항  (kosis_graph.html v235 → v236)
════════════════════════════════════════════════════════════════
■ 기준 : tenar_v361
■ 작업(KST) : 2026-12-19 05:55 (파일 첫 줄에 표기)
■ 변경 파일 : kosis_graph.html 만.

 [변경] 생산량 조회 그래프의 데이터 백엔드를
        Cloudflare Worker → AWS Lambda(Function URL)로 전환.

   · 전:  var API_BASE_URL = "https://tenar-kosis.ubaldos.workers.dev/api";
   · 후:  var API_BASE_URL = "https://7fhtcjsawy5cwbxszhpuabppzq0hdoao.lambda-url.ap-northeast-2.on.aws/api";

   · 교체는 API_BASE_URL 한 줄만. 호출 경로(/kosis/regions)·응답 형식 동일이라
     화면·계산·차트 코드 무변경.
   · 기존 Worker 주소는 롤백용 주석으로 보존(문제 시 그 줄로 되돌리면 즉시 폴백).
     NAS(gdpiano.synology.me) 백업 주석도 유지.

 ■ 배포 Lambda 검증(실호출, Function URL):
   · /api/health  → success:true
   · /api/diag    → hasApiKey:true · kosisReachable:true (경북 논벼 2026 10a=550.0011)
   · /api/kosis/regions?crop=ricePaddy&item=yield10a&startYear=2021&endYear=2025
                  → 전 시도 5년치 정상
   · CORS: https://ubaldos00-ship-it.github.io 출처에 코드레벨 헤더 정상 반환.

 ■ 참고
   · 실측(tonghab)·청취(chungchi) 조사표는 이미 tenar_v359에서 같은 Lambda로
     실시간 연동됨. 이번 v362로 생산량 조회 그래프까지 Lambda로 통일.
   · 가축 마릿수(KOSIS 가축동향조사)는 별도 트랙(항목 스키마 일반화 필요),
     추후 진행.

 ■ 검증 : 변경 2곳만(헤더 1줄 + API_BASE_URL 블록). 다른 코드 무변경(diff 확인).
   폰 라이브 최종 확인 권장(그래프 조회 시 🟢 데이터 표시).
