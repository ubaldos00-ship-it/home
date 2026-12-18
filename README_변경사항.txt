tenar_v359 업로드 — 2026-12-18 17:51 KST

변경 파일 (2개)
- tonghab.html (v186 → v187)
- chungchi.html (v150 → v151)

요청
실측(tonghab)·청취(chungchi)의 KOSIS 비교자료를 내장(수동 업로드)에서
KOSIS 실시간으로 바꾼다. 작물을 전년 자료와 비교하고, 5년 평균도 비교한다.
연도는 매년 전진한다.

연도 규칙
- 올해 Y면 전년 = Y-1, 평년 = (Y-5)~(Y-1) 5년 평균.
- 2026년 → 전년 2025, 평년 2021~2025.
- 2027년 → 전년 2026, 평년 2022~2026.
- 매년 한 해씩 앞으로 간다.
- 현재연도는 당기지 않는다(아직 공표 전이라 제외).

백엔드
- AWS Lambda Function URL 사용.
- 엔드포인트: https://7fhtcjsawy5cwbxszhpuabppzq0hdoao.lambda-url.ap-northeast-2.on.aws/api
- 호출: /kosis/regions?crop=<작물키>&item=yield10a&startYear=<Y-5>&endYear=<Y-1>
- 응답: { success, years:[...], regions:{ 시도명:[연도별 값] } }
- 기존 Cloudflare Worker(tenar-kosis)와 응답형식 동일. 화면의 API 주소 한 줄만 바꾸면 전환 가능.

동작
- 작물(또는 품종) 선택 시 Lambda에서 그 작물의 시도별 10a당 생산량을 당겨온다.
- 받은 값으로 내장 비교자료를 덮어쓴다.
  · chungchi: KD[작물][지역] 배열 교체.
  · tonghab: PROD_HISTORY[키]·PROD_STATS[키](prev=전년, mean5=평년) 교체.
- 전년 = 받은 연도 중 최신 실값, 평년 = 5년 평균.
- 호출 실패 또는 매핑 없는 작물은 내장 자료로 자동 폴백(화면 안 깨짐).
- 표 연도 헤더·그래프 x축은 받은 연도(폴백 시 2021~2025)로 동적 표시.
- 시도 full명(경상북도)을 short명(경북)·영문키(gyeongbuk)로 변환해 기존 코드에 맞춤.
- 출처 배지 표시: 🟢 KOSIS 실시간 / 🟡 내장 참고자료.

작물 매핑 (내장 전년값과 대조해 확인)
- chungchi: 사과=apple, 배=pear, 고추=redPepper, 참깨=sesame, 고구마=sweetPotato,
  가을감자=가을감자, 겉보리=hullBarley, 쌀보리=riceBarley, 밀=wheat,
  노지봄무=노지봄무, 노지봄배추=노지봄배추, 시설봄무=시설무, 시설봄배추=시설배추.
- tonghab: 마늘=garlic, 양파=onion, 봄감자=일반봄감자, 고랭지감자=고랭지감자,
  가을배추=노지가을배추, 노지봄배추=노지봄배추, 시설봄배추=시설배추,
  가을무=노지가을무, 노지봄무=노지봄무, 시설봄무=시설무, 총각무=가을총각무, 콩=soybean.

이번 범위 밖
- tonghab 논벼 시군별 비교(nbCompare)는 내장(2021~2025) 그대로 둔다. 시군 단위 라이브는 다음 단계.

검증
- node --check: tonghab 23블록·chungchi 14블록 문법 오류 0.
- Lambda 실호출 검증: health·diag(키·KOSIS연결)·regions(5년 매트릭스)·CORS 헤더 정상.
- 라이브 변환 로직을 node로 Lambda에 붙여 확인: 사과·노지봄배추·고추(chungchi),
  마늘·양파·감자·배추·무·총각무·콩 등(tonghab) 전년값이 내장과 일치(봄 변종은 라이브가 2025까지 있어 더 최신).
- 브라우저 폰 실측 동작은 미검증. 폰에서 작물·지역 선택 후 비교 표시·배지 확인 필요.

주의
- 앱 처음 로드 후 작물 선택 직후 몇백 ms 안에 바로 계산하면 그 1회는 내장값일 수 있다.
  이후 계산부터는 라이브(작물별 1회 로드 후 캐시).
