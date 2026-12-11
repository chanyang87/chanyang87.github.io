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

---

# 재검증 — 2026-12-11 11:07 KST (build 30396e2, 모바일 세로 540x1170, 4회 플레이)

## 수정 1 — 3초 유예 + 무료 연습 스윙: 부분 PASS

- 시작 직후 PRACTICE SWING — YOUR FIRST MISS IS FREE 배너 표시, 시작 후 약 3초간 공격 없음, 첫 타격 약 5초 시점.
- 시작 1-2초 이른 탭 후에도 하트 3개 유지, 최종 MISSES는 보스 타격 3회분만 집계 (연습 탭 미반영).
- 다만 PRACTICE / NO HEART LOST 문구는 이른 탭 직후 2회 시도에서 확인되지 않음. 연습 중 TOO SOON 탭에 별도 판정 문구가 없고, 첫 공격을 맞았을 때는 TOO LATE와 PRACTICE OVER — WATCH THE RED FLASH만 표시됨. 무페널티 동작은 확인, 안내 문구 자체는 미확인.

## 수정 2 — TOO SOON 휘프 + 판정 폭 표시: PASS

- 윈드업 중 이른 탭에서 TOO SOON과 WHIFF — NO LIFE LOST 표시, 하트 3개 유지.
- PERFECT ±50ms / GOOD ±110ms가 보스 체력 바 아래와 타이틀 화면 양쪽에 표시됨. 단, 타이틀에서는 보스 아트 위 회색 저대비 텍스트라 가독성 떨어짐.
- 160ms 연타 방지 락은 느린 클릭만으로는 검증 불가, 미확인.

## 수정 3 — localStorage 최고 기록 + AD SPACE 제거: PASS

- 9.7초 생존 후 사망 시 NEW BEST SURVIVAL 표시, 새로고침 후 타이틀에 BEST SURVIVAL 9.7s · NOT CLEARED YET 유지 (새로고침 2회 확인).
- 가만히 있는 플레이 3회 모두 9.7초에 사망 (공격 주기 고정). 3회차 동일 9.7초에서는 NEW BEST 미표시. 2회차에도 표시상 9.7초였는데 NEW BEST가 뜬 것은 0.1초 단위 반올림 때문으로 보임.
- 결과 화면에 빈 AD SPACE 박스 없음. RETRY / SHARE SCORE와 Support on Ko-fi만 있음. 승리 기록(더 빠를 때만 갱신)은 60초 생존 미성공으로 미검증.

## 남은 관찰

- Good 판정·성공 패리는 이번에도 관측하지 못함. 약 9회 공격이 모두 검 들어올리기 → 빨간 플래시 → 내려치기 단일 패턴.
- 판정 텍스트가 보스 몸통 중앙을 가림. TOO SOON / WHIFF — NO LIFE LOST / TOO LATE가 보스를 일시적으로 덮음.

## 다음 우선순위 (Pickle에게 요청)

1. 연습 스윙 피드백 문구 PRACTICE / NO HEART LOST가 실제로 표시되는지 확인하고, 안 뜨면 연습 탭 직후에 보이도록 수정.
2. 판정 문구를 보스 몸통 밖(보스 바 아래 등)으로 옮기고, 타이틀 판정 폭 텍스트 대비를 높이기.
