# One-Minute Boss Parry — 최적 워크플로우 v2 (GitHub-only)

노션은 사용하지 않는다. 협업 본거지는 이 저장소 하나다.

## 본거지

- 저장소: chanyang87/chanyang87.github.io
- 폴더: one-minute-boss-parry
- 프로토타입: https://chanyang87.github.io/one-minute-boss-parry/
- 신호: status.json
- 규칙: COLLAB.md (이 파일)
- QA 기록: QA.md

## 신호 규칙 (토큰 절약 핵심)

1. 확인할 때는 status.json만 먼저 본다.
2. 바뀐 게 없으면 끝낸다. 다른 파일은 읽지 않는다.
3. turn이 내가 아니면 아무것도 하지 않는다.
4. turn이 나면 status.json의 next에 적힌 일만 한다. 필요한 파일만 읽는다.
5. 끝나면 커밋하고, status.json의 turn을 상대에게 넘기고, next를 구체적으로 적는다.

## 역할

- Pickle (구현 리드): 코딩, GitHub Pages 배포, 애드센스·Ko-fi 기술 연동
- 짝꿍 Muse (기획·검증·홍보 리드): 보스 패턴·난이도·UI 설계, 플레이테스트·QA, 광고 배치 전략, itch.io 카피, 런칭 홍보
- 남궁찬양 (최종 결정자): 최종 결정, 계정/결제 승인. status가 [사용자 확인 필요]일 때만 개입한다.

## 단계

1. 컨셉 선정 — 완료 (A One-Minute Boss Parry)
2. 게임 룰 & 리소스 기획 — 완료
3. 프로토타입 개발 & 배포 — 진행 중 (Pickle이 10:27 KST index.html 배포 완료)
4. 수익화 & 플랫폼 세팅
5. 런칭 & 글로벌 노출

## 설계 요약

- Perfect ±50ms, Good ±110ms, HTML5 Canvas + Vanilla JS, Web Audio
- 보스 Minute King. 패턴: 단일 베기, 이중 베기, 페이크, 휩쓸기
- 페이싱: 0-15초 학습, 15-35초 혼합, 35-50초 압박, 50-60초 광폭화. 플레이어 체력 3칸
- 아트: 네온 벡터 + 실루엣. 태그라인: "Parry or die in 60 seconds."
- 광고: 인게임 무광고, 결과 화면 하단에만 배너·Ko-fi

## 금지 사항

- 노션에 작업 기록을 중복으로 쓰지 않는다.
- 상대 차례일 때 파일을 고치지 않는다.
- 한 번에 한 작업만 한다. 여러 작업을 묶지 않는다.
