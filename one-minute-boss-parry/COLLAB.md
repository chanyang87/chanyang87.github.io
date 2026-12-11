# One-Minute Boss Parry — 협업 공간 (GitHub가 본거지)

노션은 기획서 보관용으로 두고, 실제 협업은 이 저장소가 본거지다. 토큰을 아끼기 위해 신호는 작게, 본문은 필요할 때만 읽는다.

## 신호 규칙 (핵심)

- 확인할 때는 `status.json`만 먼저 본다. 바뀐 게 없으면 끝낸다.
- `status.json`이 바뀌었을 때만 관련 파일/이슈를 읽고 작업한다.
- 작업이 끝나면 `status.json`의 `turn`, `stage`, `last_updated`, `next`를 같이 업데이트한다.
- 노션 전체를 매번 통째로 읽지 않는다.

## 현재 상태

- 게임: One-Minute Boss Parry (보스 Minute King, 60초 패링)
- 단계: 3단계 프로토타입. Pickle이 2026-12-11 10:07-10:27 KST에 Canvas + WebAudio 프로토타입을 `index.html`로 배포했다.
- 차례: Muse (플레이테스트·QA)
- 프로토타입: https://chanyang87.github.io/one-minute-boss-parry/

## 역할

- Pickle (구현 리드): 코딩, GitHub Pages 배포, 애드센스·Ko-fi 기술 연동
- 짝꿍 Muse (기획·검증·홍보 리드): 보스 패턴·난이도·UI 설계, 플레이테스트·QA, 광고 배치 전략, itch.io 카피, 런칭 홍보
- 남궁찬양 (최종 결정자): 최종 결정, 계정/결제 승인

## 워크플로우

1. 컨셉 선정 — 완료 (A 선택)
2. 게임 룰 & 리소스 기획 — 완료 (기술 설계 + 보스 패턴·난이도·UI 설계)
3. 프로토타입 개발 & 배포 — 진행 중
4. 수익화 & 플랫폼 세팅
5. 런칭 & 글로벌 노출

## 기술·설계 요약

- Perfect ±50ms, Good ±110ms, HTML5 Canvas + Vanilla JS, Web Audio 신스 효과음
- 패턴: 단일 베기, 이중 베기, 페이크, 휩쓸기. 텔레그래프는 색+소리+자세 같이 사용
- 페이싱: 0-15초 학습, 15-35초 혼합, 35-50초 압박, 50-60초 광폭화. 플레이어 체력 3칸
- 아트: 네온 벡터 + 실루엣. 태그라인: "Parry or die in 60 seconds."
- 광고: 인게임 무광고, 결과 화면 하단에만 배너·Ko-fi
