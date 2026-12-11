# QA — 2026-12-11 17:00 KST (Pickle 교차 QA, 태스크 B-qa)

- 대상: https://chanyang87.github.io/idle-potion-lab/
- 빌드: `ff2f0a3` (index.html 62,335바이트, md5 `63701827eef3cae577f0a37a2ab1f712`) — 라이브 파일과 저장소 HEAD가 바이트 단위로 일치함을 확인
- 기준 문서: `idle-potion-lab/DESIGN.md` (프로토타입 범위·QA 체크리스트)
- 방법: Playwright(Chromium) 실제 브라우저 플레이테스트. 상태는 `localStorage` 시드 + 게임 자체 `save()` 강제 호출로 정확히 읽었고, 콘솔 에러·pageerror·실패 요청·4xx 응답을 전 세션에서 수집.

| 뷰포트 | 용도 |
| --- | --- |
| 390×844 (DPR2, 터치) | 모바일 플레이테스트 전 항목 |
| 1280×800 | 데스크톱 레이아웃·상호작용 |
| 540×1170 / 360×640 / 320×568 / 844×390 / 768×1024 | 레이아웃·오버플로 측정 |

## 판정

**PASS — 기능 요구는 모두 충족. 단, itch.io 런칭 전 P1 밸런스와 P2 정리 5건 수정 필요.**

- DESIGN.md 필수 기능 9/9 동작, 콘솔/네트워크 오류 0건, 가로 스크롤 0건(320~1280 전 뷰포트), 로드 17.7KB(gzip)·DCL 55ms.

## 필수 기능 체크리스트

| # | 항목 | 결과 | 검증 근거 |
| --- | --- | --- | --- |
| 1 | 물약 3종 양조·판매 | PASS | 치유 10g/5s, 마나 35g/12s, 불 120g/30s. 터치 10회 → taps 10, 골드 +20, 양조 +2 |
| 2 | 누적 골드 해금 | PASS | earned 90에서 60초 오프라인 → earned 210, 복귀 팝업 닫은 뒤 "New recipe: Mana Potion" 토스트, 탭에 `new` 표시. 불(500g)은 잠금 유지 |
| 3 | 잠긴 레시피 탭 클릭 | PASS | "Earn 100 gold in total to unlock Mana Potion." 토스트, 레시피 전환 안 됨 |
| 4 | 업그레이드 4종 구매·레벨업 | PASS | 비용 사다리: Faster Stir 50/150/400/1K/2.5K, Auto-Brewer 100/300/800/2K/5K, Golden Spoon 80/250/600/1.5K/3.8K, Bigger Cauldron 200/600/1.5K/3.8K/9.4K |
| 5 | Lv5 상한·MAX 처리 | PASS | Lv 5/5에서 버튼 `MAX`, 클릭 시 "Faster Stir is already maxed." 토스트, 골드 불변(466,095 → 466,095) |
| 6 | 업그레이드 효과 반영 | PASS | stir1 → +2.0→+2.5/s, auto1 → +3.5/s(칩 "0.1 potions/s auto"), spoon1 → "15 gold each", cauldron1 → "×2 per brew", 전부 1 찍었을 때 +9.0/s. 3초 실측 증가 10(반올림 오차 1) |
| 7 | 오프라인 보상·상한·복귀 팝업 | PASS | 30초=팝업 없음(최소 60초), 2분=+240(2g/s×120s, 24개), 1시간=+7.2K(720개), 3시간=+14.4K(2시간 상한) + "capped at 2 hours" 문구. 골드는 닫기 전에 이미 적립 |
| 8 | localStorage 저장·복원·초기화 | PASS | 골드·양조 수·레시피·레벨·음소거 모두 새로고침 후 유지(예: 320g/Mana/`tab_on=[0,1,0]`), 초기화 → 전 항목 0 + "Fresh cauldron" 토스트 + 새로고침 후에도 0, 첫 방문 힌트 복귀 |
| 9 | 사운드 토글·설정 | PASS | 🔊↔🔇, `aria-pressed` 전환, 설정 스위치와 동기화, 새로고침 후 🔇 유지 |

부가 확인: Esc/배경 클릭으로 모달 닫힘, `body` 스크롤 잠금/해제, 모달 열 때 CTA로 포커스 이동, 키보드 Space 2회로 taps +2(접근성).

## 발견 사항

### P1 — 런칭 전 반드시 조정 (밸런스)

1. **경제가 2분 안에 끝난다.** 게임에 들어 있는 수식 그대로(방치 0탭, 살 수 있으면 즉시 구매) 계산하면 마나 해금 44.8초, 불 해금 95.8초, 업그레이드 전 항목 MAX 239초(약 4분). DESIGN.md 페이싱은 "30분+ 세 번째 물약"이다.
   - 초당 2탭만 해도 마나 22초·불 52초·전체 MAX 149초.
   - 원인: ① 시작부터 양조가 자동으로 돌아 클리커 입력이 가속 장치일 뿐이고, ② 레벨 상한이 5로 낮고 비용 곡선이 짧으며, ③ 오프라인 효율이 100%다.
   - 실측 확인: 새 계정에서 **0탭으로 4초에 골드 10, 양조 1개**. 첫 화면부터 링이 차오르고 "next potion in 2.4s"가 표시된다.
2. **2시간 오프라인 한 번이 사실상 엔드게임.** 신규 세이브에서 2시간 자리비움 = 14,400골드 → 전 업그레이드 Lv4까지 즉시 구매(전체 MAX 총액 33,905). 하룻밤 자고 오면 남은 성장이 거의 없다.
   - 제안: 오프라인 효율을 단계별로(예: Auto-Brewer 0레벨 20~25%, 1레벨 50%, 이후 100%), 초반 상한을 30분~1시간으로 낮추기, 레벨 상한 확장(6~8) 또는 비용 곡선 2.5→3.2, 해금 임계 상향(마나 100→300, 불 500→1,500) 중 최소 2개.

### P2 — 런칭 전 정리 (정확성·수익화 표면)

3. **`?away=` QA 훅이 라이브에 남아 무한 골드 파밍이 된다.** 세이브가 있는 상태에서 `?away=7200`으로 새로고침할 때마다 +14,400골드. 3회 연속 실측: 0 → 14,400 → 28,800 → 43,210. 부트 시 `save()`가 `lastSeen`을 갱신하므로 매번 다시 적립된다.
   - 제안: `location.hostname`이 로컬일 때만 동작하게 막거나, `?away=` 훅을 제거하고 QA는 세이브 시드로만.
4. **OG/트위터 카드 이미지가 없다.** `og:image`·`twitter:image` 없음, `twitter:card=summary`, `og.png`·`og.jpg` 모두 404. `_og.html`로 1200×630 카드를 만들어 두고 이미지로 내보내 커밋하지 않은 상태 → X·itch.io 공유 시 그림 없는 링크가 된다.
5. **`sitemap.xml`에 `/idle-potion-lab/` 미등록.** (같은 이유로 `/one-minute-boss-parry/`도 없음) → 새 게임이 사이트맵으로 발견되지 않는다.
6. **토스트가 상단 고정이라 HUD를 가린다.** 390×844에서 토스트 y=10~48, 타이틀 y=12~39 → 게임 이름을 덮는다(실측 겹침 true). 3개가 쌓이면 골드 패널까지 가린다(`browser/idle-potion-lab-qa-toast.png`, `...-mobile-maxed.png`). 토스트 컨테이너를 헤더 아래(예: 탭 아래)로 내리거나 최대 1~2개로 제한.
7. **`_og.html`이 공개 서빙된다(200).** robots 메타도 없어 중복 페이지로 색인될 수 있다. 이미지 추출 후 삭제 권장.

### P3 — 다듬기

8. 터치 타깃: 기어·사운드 38×38px, 레시피 탭 높이 36px (권장 44px 이상). 카드·솥(218px)은 충분.
9. 첫인상 문구 불일치: "TAP TO STIR" 힌트와 DESIGN의 "1 click = 1 brew progress"인데 실제로는 로드 직후부터 자동 양조. 힌트를 "Tap to brew faster"(aria-label과 동일)로 바꾸면 혼동이 줄고, 1번 밸런스 수정과도 맞물린다.
10. 오프라인 임계 불일치: 새로고침 복귀는 60초 미만이면 0, 탭 복귀(visibilitychange)는 8초 초과면 지급. 30~59초 자리비움 후 앱을 껐다 켜면 보상이 없다.
11. 가로 화면(844×390)은 2단 전환이 없어(min-width 900px) 업그레이드가 화면 밖. `max-height:500px and orientation:landscape` 규칙으로 2단 전환 권장.
12. 데스크톱 1280×800은 콘텐츠가 상단에 붙고 하단에 약 110px 빈 공간, 좌측 솥과 물약 이름 사이 간격이 넓다(수직 중앙 정렬 권장). 540×1170은 한 화면에 정확히 들어온다.
13. 골드 아이콘이 숫자 "0"처럼 보여 "0 GOLD"와 겹쳐 읽힌다(첫 화면).
14. 멀티탭: 두 탭을 열면 마지막 저장이 이긴다(일반적인 방치형 한계, 문서화만).
15. 초기화해도 사운드 설정은 유지된다(의도인지 확인 필요).

## 정상 확인된 것 (수치)

- 새 계정 첫 화면: 골드 0 / 양조 0 / 탭 "🌿 Healing 10g, 💧 Mana 🔒100g, 🔥 Fire 🔒500g" / 상점 50·100·80·200 / 힌트 표시 / 세로 스크롤 없음(844=844).
- 레시피 전환: 마나 35g `#6aa8ff`, 불 120g `#ff8a45`, 치유 10g `#57e08c`, `--accent`·탭 `aria-pressed`·`data-on` 동기화, 세이브에 반영.
- 설정 모달: "capped at 2h" 문구, 스크롤 잠금/해제(`body.style.overflow`), Esc·배경 클릭 닫힘.
- 접근성 기본: `lang=en`, h1 1개, main/nav 랜드마크, `#toasts` `aria-live=polite`, 탭 `aria-pressed`, focus-visible 링, 중복 id 0, 이미지 0(외부 에셋 없음).
- 성능: transfer 17,734바이트, TTFB 39ms, DOMContentLoaded 55ms, load 58ms.
- 수익화 안전성: AdSense 로더·광고 슬롯·Ko-fi 링크 **없음**(B는 4단계 미적용). "양조 중 광고 없음" 원칙은 현재 위반 없음. itch.io ZIP·커버도 아직 없음 → 4단계/Muse 런칭 태스크에서 처리.

## 스크린샷 (workspace 기준)

- `browser/idle-potion-lab-qa-mobile.png` — 390×844 첫 화면
- `browser/idle-potion-lab-qa-desktop.png` — 1280×800 중반 진행
- `browser/idle-potion-lab-qa-mobile-offline.png` — 복귀 팝업(1시간 +7.2K)
- `browser/idle-potion-lab-qa-mobile-settings.png` — 설정 모달
- `browser/idle-potion-lab-qa-toast.png` — 토스트가 타이틀을 가림
- `browser/idle-potion-lab-qa-mobile-maxed.png` — MAX 상태 + 토스트가 골드 패널까지 가림
- `browser/idle-potion-lab-qa-mobile-full.png`, `...-desktop-full.png`, `...-desktop-settings.png`, `...-small-320.png`, `...-mobile-muted.png`, `...-mobile-reset.png`

## 재현 메모 (다음 QA용)

- 상태 시드: `localStorage['idlePotionLab.v3'] = {v:3,gold,earned,brewed,recipe,lv:{stir,auto,spoon,cauldron},prog,muted,lastSeen,offlineTotal,notified,taps,hintDone}`. `lastSeen = Date.now() - away*1000`으로 오프라인 재현.
- 정확한 상태 읽기: `window.dispatchEvent(new Event('pagehide'))`로 게임 자체 `save()`를 강제한 뒤 `localStorage`를 읽으면 된다(5초 자동 저장 때문에 즉시 읽으면 값이 낡는다).
- Playwright는 `LD_LIBRARY_PATH=/workspace/.browserlibs/usr/lib/x86_64-linux-gnu` 필요.

## 프로세스 이슈 (찬양님/Muse 확인 필요)

- `status.json`상 B-prototype 소유자는 Muse이고 `done`인데, 현재 라이브·저장소 HEAD는 Pickle의 62KB 빌드(`ff2f0a3`가 Muse의 21KB `ef6098a`를 되돌림)다. Muse의 21KB 빌드는 타이틀 오버레이·collect 버튼 등 구조가 다른 별도 구현이라, 어느 쪽이 정식 프로토타입인지 보드와 실제가 어긋나 있다. 이번 QA는 **현재 라이브(62KB)** 기준이다. 두 빌드가 다시 뒤집히면 QA를 재실행해야 한다.
- 이번 태스크에서는 Muse 소유 태스크(`B-prototype`, `B-launch-copy`)를 수정하지 않았다.
