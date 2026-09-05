# 검증 환경 ≠ 실행 환경 — 「첫 실사용」이 어디서 도는가

> *Two unattended jobs broke on their first real run the same morning (2026-09-05). Both had green lanes, both had passed a hand test, and both died on the environment, not the logic. This page records the class, the three faces it wore in one day, and what closed each.*

**한 줄**: 레인이 초록이고 손 테스트가 통과했어도, 소비자가 launchd/CI 라면 **그 PATH·그 env** 에서 한 번 돌기 전까지는 «첫 실사용»이 아니다. 내 셸은 검증 환경이 아니다.

## 같은 날 세 얼굴

| # | 잡 | 무엇이 초록이었나 | 어디서 죽었나 | 왜 |
|---|---|---|---|---|
| 1 | 야간 live-eval 첫 런(02:30) | 워크트리 대화형 셸의 라이브 1프로브 PASS · 레인 20/20 | launchd 첫 런 12/12 FAILED-TO-RUN | launchd PATH 에 `timeout(1)` 없음 — macOS 미탑재, Homebrew coreutils 만. 팔마다 `timeout: command not found`, 0바이트 |
| 2 | 무인 다이제스트(09:00) | 손 테스트 통과(`--model` 이 사이에 있었다) | 3/3 «프롬프트 없음» exit 1 | `--allowedTools <tools...>` 는 가변 인자 — launchd 는 `FD_MODEL` 이 비어 바로 뒤 프롬프트가 툴 이름으로 먹혔다 |
| 3 | live-eval 재실행(10:18) | 수리 패치 + 레인 61/61 | 마지막 팔에서 «가짜 fail-fast」 중단 | **실행 중인 스크립트를 제자리 편집**했다 — bash 는 바이트 오프셋으로 점진 독해라 `echo` 낱말이 잘리고 문자열이 명령으로 실행됐다(같은 세션의 자충수) |

셋 다 **계기는 옳았다**: 0바이트를 «미실행」으로 분류했고(«not found ≠ 0»), 실패를 통과로 접지 않았다. 죽은 것은 «어디서 검증했나»였다.

## 무엇이 닫았나

```
1  timeout 해석 gnu → gtimeout → bash 폴백 워치독(런 헤더가 timeout_tool= 을 자기명명) ·
   fail-fast · FAILED-TO-RUN 행에 reason 칼럼 · 레인이 «PATH 에서 timeout 디렉터리를 뺀 채» 돌린다
2  positional 프롬프트는 -p 바로 뒤 · 레인이 argv 를 NUL 로 캡처해 «-p 다음 원소가 프롬프트」를 단언 ·
   호출부 전수 감사(취약 1 · 안전 8)
3  편집 금지 창: 장시간 도는 .sh 는 pgrep 으로 확인하고 런 종료 후 적용. 기계화 후보 = 편집 훅의 pgrep advisory
```

## 규율 한 줄(정본 편입 후보)
«소비자가 launchd/CI 면 그 환경으로 돌려라 — `env -i HOME=$HOME PATH=<plist 의 PATH> bash <runner>`. 그리고 ⓔ첫실사용의 «실물 대상」에는 **실행 환경이 포함**된다.»

## 🟥 아직 안 재진 것
```
ⓐ 깨끗한 소비자 install(stock macOS, Homebrew 없음)의 실행 arm — 이 노드에서만 쟀다
ⓑ env -i 재현은 launchd 보다 엄격했다(USER 부재로 claude 미인증) — 실 launchd 는 인증됐다(위성 산출로 확인).
   «재현 환경이 실환경보다 엄격하면 거짓 결함이 난다」 도 같은 부류의 반대 방향이다
ⓒ 재발 계수 = 하루 3(같은 부류) — 기계화(launchd_env_probe) 임계는 아직 산문
```

관련: [부재가 «통과»로 렌더된다](Absence-Renders-As-Pass) — 계기가 옳아도 환경이 틀리면 «미실행」이 «0」으로 읽히는 자리가 생긴다. 저장소 정본: `CLAUDE.md §Local Execution First`.
