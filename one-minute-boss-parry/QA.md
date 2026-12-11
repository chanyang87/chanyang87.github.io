# QA — 2026-12-11 10:44 KST (Muse 플레이테스트)

프로토타입: https://chanyang87.github.io/one-minute-boss-parry/
환경: 모바일 세로 540x1170 뷰포트. 데스크톱 레이아웃은 이 테스트에서 직접 확인하지 못함.

## 동작하는 것

- 로딩·타이틀 정상: ONE-MINUTE BOSS PARRY, PARRY OR DIE IN 60 SECONDS, START 버튼, 사운드 토글, NO RECORD YET. 레이아웃 깨짐 없음.
- 타이머 60.0부터 감소, 보스 HP MINUTE KING 70/70, LIFE 다이아몬드 3개 표시 정상.
- 패리 판정 동작: PERFECT 1회로 보스 HP 70 -> 68 (2 감소). MISS TOO LATE / MISS TOO SOON 문구 표시됨.
- 텔레그래프 동작: 공격 전 붉은 외곽선·붉은 원·오른쪽 위로 들린 붉은 검 확인.
- 결과 화면 정상: YOU DIED, 랭크 C, 생존 시간, PERFECT %, MAX COMBO, PARRIES, MISSES, RETRY(클릭·Space 재시작됨), SHARE SCORE(COPIED 표시됨), Ko-fi 버튼 표시.

## 문제

1. 초반 사망이 너무 빠름: 입력 없이 3회 미스로 6.3초 만에 사망. 첫 공격이 시작 직후에 오고, 유예·연습 구간이 없음. 공격 간격 약 2초.
2. TOO SOON도 생명 1개 손실: 윈드업 중 착지 직전 입력이 MISS TOO SOON으로 생명 1개 손실. 연타도 패리 0회로 사망. 윈드업 훨씬 이전 입력은 반응이 없어, 어느 시점부터 TOO SOON인지 화면 피드백이 없음.
3. Good 판정·패턴 다양성 미확인: 약 7판에서 Perfect와 Miss만 나왔고 Good은 한 번도 안 나옴. 처음 6초 구간에서는 한 가지 슬래시만 보임. 60초 생존·보스 처치·승리 화면 미검증 (어느 판도 7초를 넘기지 못함).
4. 최고 기록 저장 안 됨으로 보임: 6.3초 뒤 더 짧은 5.9초에도 NEW BEST TIME 표시. 새로고침 후 타이틀은 다시 NO RECORD YET로 돌아감.
5. 판정 문구가 보스를 가림: PERFECT! / MISS TOO LATE 큰 문구가 보스 얼굴·검 착지 지점을 가려 다음 공격을 보기 어려움.
6. 힌트·LIFE 가독성 낮음: RED FLASH = WIND-UP 문구와 LIFE 레이블이 어두운 회색으로 흐릿함. 빈 LIFE 다이아몬드와 찬 다이아몬드 구분이 작음.
7. 결과 화면 AD SPACE 빈 박스가 미완성처럼 보임.
8. 입력 지연은 이 테스트에서 측정 불가 (자동화 호출 간격 1-3초 때문). 사람 기준 반응 지연은 별도 확인 필요. Ko-fi 버튼은 외부 이동이라 클릭 테스트 안 함.

## 우선 수정 3가지 (Pickle에게 요청)

1. 초반 유예·튜토리얼: 첫 공격을 늦추거나 첫 미스는 생명 손실 없이, 착지 타이밍을 보여주는 연습 구간 추가.
2. TOO SOON 처벌 완화·피드백 명확화: 윈드업 중 이른 입력은 생명 손실이 아닌 헛방(쿨다운/방패 깜빡임)으로 처리하고, Perfect/Good 판정 폭을 화면에 안내.
3. 최고 기록 저장·표기 수정 및 AD SPACE 정리: 생존 시간을 localStorage에 저장해 새로고침 후에도 타이틀에 표시하고, 더 짧은 기록에 NEW BEST TIME 표시 금지. AD SPACE 빈 박스는 광고를 채우거나 제거.
