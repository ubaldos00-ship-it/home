tenar_v366 변경사항 · 저장: 2026-12-20 00:32 KST

[주제] 기기 자동암호화 열쇠 보관 방식 전환 (보안)
localStorage 평문 Base64 → IndexedDB(__tenar_keyvault) 비추출 CryptoKey 금고

[대상 파일 4개]
- map_libre.html : v280 → v281
- tonghab.html   : v187 → v188
- chungchi.html  : v151 → v152
- jusu.html      : v116 → v117
※ 4파일은 같은 origin에서 열쇠 1개(__tenar_secure_device_key_v1)를 공유한다.
  한 파일만 바꾸면 안 바꾼 파일의 저장자료 복호화가 깨지므로 4파일을 함께 교체한다.

[무엇을 바꿨나]
getDeviceKey 함수 1곳만 교체. 암복호 호출부·공유 JSON(PBKDF2)·계산·저장/불러오기는 무변경.

동작 순서:
1) IndexedDB 금고에 비추출 열쇠가 있으면 그것을 사용한다.
2) 없으면 기존 localStorage 평문 Base64를 비추출 CryptoKey로 import한다(없으면 신규 생성).
   열쇠 "값"은 그대로 유지하므로 기존 암호화 자료는 그대로 복호화된다.
3) 금고에 저장한 뒤 자가검증을 한다.
   - 금고에서 열쇠를 다시 읽는다.
   - 그 열쇠로 암복호 왕복(encrypt→decrypt)이 맞는지 확인한다.
   - 통과하면 그때만 localStorage 평문 열쇠를 삭제한다.
4) 금고 저장·자가검증이 실패하면(IndexedDB 미지원·사생활모드 등) 기존 localStorage 방식을 유지한다.
   → 어느 경우에도 자료 손실 0.

[효과]
- 열쇠가 기기 밖으로 안 나간다. localStorage를 통째 복사해 가도 다른 기기에서 복호화 불가.
- 비추출(extractable:false) 설정이 실제로 의미를 갖는다.

[영향 없는 것]
- 공유/백업 JSON은 사용자 비밀번호 PBKDF2(210,000)+AES-GCM 그대로.
- 사진(tenarPhotoDB) 원본 Blob은 device key 암호화 대상 아님 → 무관.
- 답례품·조사구 등 암호화 자료는 localStorage에 그대로 남고 열쇠만 금고로 이동 → 그대로 복호화.

[주의]
- iOS 7일 미사용 자동삭제는 IndexedDB·localStorage 동시에 비운다. 금고 전환과 무관하게
  그 기기 로컬 자료·열쇠가 사라질 수 있다(지금과 동일, 더 나빠지지 않음).
  대비는 홈화면 추가 + 비밀번호 JSON 백업이다.

[검증]
- 4파일 인라인 스크립트 node --check 전부 통과(map 6·tonghab 23·chungchi 14·jusu 8).
- 로직 시뮬레이션 통과:
  · 기존 열쇠로 암호화한 자료를 재import 열쇠로 복호화 → 일치.
  · 비추출 CryptoKey structuredClone(=IndexedDB 저장) 생존, type='secret'.
  · 자가검증 왕복 통과.
- 폰 실기기 동작(마이그레이션·삭제·폴백)은 미검증 → 배포 후 폰 확인 필요.
