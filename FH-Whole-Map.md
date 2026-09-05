# FH 전체 지도 — 무엇인가 · 어떻게 구현돼 있나 · 왜 믿을 만한가 · 어디가 운영자 로컬인가

> **인터랙티브 판(검색·범례·확대)**: https://chrono-meta.github.io/forge-harness/
> **정본 산문(경로·레인 수·등급 출처 전부)**: [`docs/map/FH_MAP.md`](https://github.com/chrono-meta/forge-harness/blob/main/docs/map/FH_MAP.md)
> 이 위키 페이지는 그림 세 장의 **정적 미리보기**다 — 위키는 스크립트를 걸러서 인터랙티브 HTML 이 안 돈다.
> 수치·등급·경로는 2026-09-05 저장소 실측을 인용한 것이고, 등급의 정본은 `ship_readiness_gate.md` 다(여기엔 등급이 없다).

## ① 흐름 — 문 → 3단 공정 → 4대 엔진 → 정체성
사람이 어디로 들어와 무엇을 받나. 3단 공정(방법론) · 4대 엔진(출력이 나오는 코어) · 정체성(맞물려 나타나는 능력 — 5대는 단련된 실물과 등급을 가진 안정 정체성, 그 외는 방향·레버에 따라 나타나고 사라지는 면모).

[![① 흐름](images/fh_process.workflow.png)](https://chrono-meta.github.io/forge-harness/map/fh_process.workflow.html)

## ② 모듈 — 범용 코어 vs 운영자 로컬, 노드 = 실재 경로
그림의 노드 37개 전부가 저장소의 실재 파일이다 — `scripts/test_fh_map_paths_lanes.sh` 가 매 커밋 `test -e` 로 다시 센다.

[![② 모듈](images/fh_assets.architecture.png)](https://chrono-meta.github.io/forge-harness/map/fh_assets.architecture.html)

## ③ 증거 — 변경 → 커밋 게이트 → 푸시 게이트 → 계기 → 감시·등급
«AI 가 말하는 것을 믿지 않고, 파일이 막는 것과 레인이 재는 것을 본다.» 차단은 **설치된 클라이언트 훅 경로에서만** 서고(`--no-verify` 로 우회 가능, 마커는 gitignored 라 CI 가 못 본다), 서버측 floor 는 `main` PR 전용 + `validate` 하나다 — 정본 문서 ③표가 행마다 그 조건을 단다.

[![③ 증거](images/fh_trust.dataflow.png)](https://chrono-meta.github.io/forge-harness/map/fh_trust.dataflow.html)

## 이 페이지가 답하지 않는 것
- 등급 — `ship_readiness_gate.md` 만 정본이다.
- 훅 설치·활성화 여부(`core.hooksPath` 필요, 미설치 시 보장 없음)와 launchd 무인 잡의 운영 유효성 — 정본 문서 «모르는 부분」 절.
- 그림의 갱신 — 소스는 `docs/map/*.json`, 렌더러는 [archify](https://github.com/tt-a1i/archify)(MIT, 로컬). Pages 와 이 미리보기는 `docs/map` 이 바뀔 때 수동으로 다시 올린다.
