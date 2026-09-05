환영합니다, forge-harness Wiki

> *FH is a governance/verification meta-harness for Claude Code. This wiki carries the **living
> status** and the **reasoning behind it** — the repo carries the canon.*

🟥 **여기와 저장소의 역할이 다르다.**
```
저장소   정본 — 규칙·게이트·등급표 자체 (`CLAUDE.md` · `knowledge/shared/harness-core/`)
릴리스   «무엇이 바뀌었나» — 버전당 한 번
🟢 위키  «지금 어떤 상태이고 왜 그런가» — 계속 갱신된다. 이유와 **미측정**을 같이 적는다
```

## 페이지

| 페이지 | 무엇 |
|---|---|
| [FH 전체 지도](FH-Whole-Map) | 무엇인가 · 어떻게 구현(노드=실재 경로) · 왜 믿을 만한가 · 어디가 운영자 로컬인가 — 그림 3장 미리보기, 인터랙티브 판은 [Pages](https://chrono-meta.github.io/forge-harness/) |
| [현황판 — 4대 엔진](Status-Board) | 각 엔진의 등급, **무엇이 그걸 증명했나**, 그리고 **아직 안 재진 것** |
| [부재가 «통과»로 렌더된다](Absence-Renders-As-Pass) | 하루에 여섯 자리에서 같은 얼굴로 나온 결함 부류와 그 처방 |
| [검증 환경 ≠ 실행 환경](Verification-Env-Is-Not-Runtime-Env) | 무인 잡 둘이 «첫 실사용»에서 같은 날 깨진 부류 — 레인은 초록이었고 죽은 것은 «어디서 검증했나」 |
| [모델 등급 × 이폴트 — 무엇을 얻나](Model-Tier-Effort-Expectations) | Sonnet/Opus/Fable × medium/xhigh/max 에서 FH 가 주는 것과 안 변하는 것 — 칸마다 실측/관측/기대 표기 |
| [deny 훅의 두 층 degrade](Deny-Hook-Two-Layer-Degrade) | 나가는 질의를 막는 첫 deny 훅 — 판정보다 «못 쟀을 때 어느 쪽으로 넘어지나»가 설계였고, 설치 형태에 따라 둘로 갈렸다 |
| [운영자 발화 착지 채널](Utterance-Landing-Channel) | «질문하기» 엔진의 받는 절반에 계기를 붙인 기록 — 사전등록 sim 의 귀속 보류, 첫 실사용이 잡은 미착지, 남은 한계 |

## 이 위키의 규칙
```
· 등급만 적지 않는다 — 이유 없는 등급은 릴리스노트다
· 「아직 안 재진 것」을 지울 때는 **닫았다는 근거와 함께** 지운다
· 표본의 한계를 같이 적는다. 한 저장소·한 저자의 관측을 일반 주장으로 올리지 않는다
```
