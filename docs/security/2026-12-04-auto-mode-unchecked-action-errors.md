---
title: 검사를 못 한 행동의 처리가 바뀜, 조용한 거부에서 프롬프트와 exit 1 로
source: https://github.com/anthropics/claude-code/releases/tag/v2.1.337
author: Anthropic
published: 2026-12-04
collected: 2026-12-05
tags: [agent-security, claude-code, permissions, human-in-the-loop, ci, guardrail]
---

출처: [Claude Code v2.1.337 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) (2026-12-04) · [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) (2026-12-03) · [Permission modes](https://code.claude.com/docs/en/permission-modes) · [Errors](https://code.claude.com/docs/en/errors) · [All settings](https://code.claude.com/docs/en/settings-reference) · [Environment variables](https://code.claude.com/docs/en/env-vars) · [Run Claude Code programmatically](https://code.claude.com/docs/en/headless) (문서 다섯 건은 **2026-12-05 확인**. 릴리스 날짜는 `gh api` 의 `published_at`(UTC) 기준이고 2.1.337 이 수집 시점의 최신 릴리스임)

## 요약

auto 모드는 **행동마다 분류기 모델이 판정**하는 구조라, 판정 자체가 실패하는 경우가 따로 있음. 지금까지 그 자리의 기본 동작은 **조용한 거부**였음. 문서가 "알림도 안 띄우고 `Recently blocked` 에도 안 남기고 막는다"고 적어 뒀고, 비대화형 `-p` 실행에서는 **그 행동만 안 돌고 런은 계속**됐음.

**2026-12-04 v2.1.337 이 그 처리를 양쪽으로 갈랐음.** 사람이 있는 자리(VS Code, 데스크톱 앱 Code 탭, 백그라운드 에이전트)에서는 검사를 못 돌렸을 때 **거부가 아니라 승인 프롬프트**가 뜨게 고쳤고, 사람이 없는 `claude -p` 와 SDK 실행은 **`is_error: true` 와 exit 1 로 런을 끝내게** 바꿨음. 빠져나갈 문도 같이 달렸음: `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`.

읽을 값어치는 **방향**에 있음. 검사가 안 돌아간 행동을 조용히 흘려 보내지 않고 **사람에게 올리거나 파이프라인을 깨뜨리는 쪽**으로 둘 다 옮겨 갔음. 그리고 이 변경이 실제로 물리는 대상은 좁음. `-p` 와 SDK 는 **v2.1.302 부터 기본이 Manual 모드**라, exit 1 을 보게 되는 것은 `--permission-mode auto` 를 **직접 적어 둔 CI 실행**임.

하루 앞선 **v2.1.336(2026-12-03)에는 "auto 모드가 Bash·PowerShell 명령을 더 많이 검사하게" 바뀜**이 한 줄로 들어 있음. 검사 범위는 넓어지고 검사 실패는 비싸졌다는 뜻이라 둘을 같이 읽는 편이 맞음.

## 두 줄이 서로 반대 방향으로 감

릴리스 노트 문언 그대로임.

> "Fixed auto mode refusing actions in VS Code, the desktop app's Code tab and background agents when its safety check can't run: Claude now asks you to approve most of them"

> "Changed `claude -p` and SDK runs to end with `is_error: true` and exit 1 when auto mode could not check an action; set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` to opt out"

| 자리 | 2.1.337 전 | 2.1.337 후 |
|---|---|---|
| VS Code · 데스크톱 Code 탭 · 백그라운드 에이전트 | 행동을 거부 | **대부분 승인 프롬프트로 떨어짐** |
| `claude -p` · Agent SDK | 행동만 안 돌고 런은 계속 | **`is_error: true` + exit 1 로 런 종료** |

같은 사건에 대한 처방이 **사람이 있으면 사람에게, 없으면 호출자에게** 로 갈린 것임. 전자는 릴리스 노트가 `Fixed` 로 분류했고 후자는 `Changed` 로 분류했음. 즉 프롬프트 쪽은 버그 취급, 종료 코드 쪽은 의도된 동작 변경 취급임.

세 번째 줄이 게이트웨이·클라우드 프로바이더·셀프호스트 러너를 따로 다룸.

> "Improved auto mode on gateways, cloud providers and self-hosted runners: when its safety check is refused or may be blocked, Claude or the session's error says so and who can fix it"

**누가 고칠 수 있는지까지 메시지에 적는다**는 것이고, 분류기 호출이 내 계정·내 프로바이더 쪽 사정으로 실패하는 경우가 많다는 인정으로 읽힘. 실제로 에러 문서가 Amazon Bedrock 계정이 분류기 모델을 호출할 권한이 없으면 **모든 재시도에서 같은 메시지가 반복된다**고 적어 둠.

## 검사가 실패하는 경로가 다섯 가지임

이 변경이 무엇을 건드리는지 알려면 "검사를 못 했다"가 한 가지가 아니라는 점을 봐야 함. 에러 문서가 메시지를 따로 주는 경우가 다섯임. 아래는 2026-12-05 기준 문서 문언이고, 괄호 안은 그 문서가 적는 비대화형 `-p` 동작임. **2.1.337 의 exit 1 이 이 칸들을 어떻게 덮는지는 아래 "문서가 아직 안 따라왔음" 참고.**

| 실패 경로 | 메시지 | 문서가 적는 처리 |
|---|---|---|
| 분류기 모델이 일시적으로 불가 | `<model> is temporarily unavailable, so auto mode cannot determine the safety of <tool> right now.` | 거부. 범주를 괄호로 붙임(`rate-limited`, `overloaded`, `server error`, `timed out`, `connection failed`) |
| 분류기 응답 파싱 실패 | `Auto mode could not evaluate this action and is blocking it for safety` | 거부. 알림도 `Recently blocked` 항목도 없음 |
| auto 모드와 **별개의** 안전 검사가 분류기 요청을 막음 | 위 문장에 `a safety check separate from auto mode blocked this request because of earlier conversation content` 가 붙음 | 거부하되 재시도 말라고 모델에게 알림. **임계값에 안 셈.** `-p` 런은 멈추지 않음 |
| 대화가 분류기 컨텍스트를 넘김 | `Auto mode classifier transcript exceeded context window — falling back to manual approval (try /compact to reduce conversation size)` | 대화형은 **일반 권한 프롬프트로 폴백.** `-p` 는 프롬프트가 없으므로 행동만 안 돌고 런 계속 |
| 서버측 분류기 검토가 판정을 안 줌 | `The server-side auto mode classifier gave no verdict (timed out), so auto mode cannot determine the safety of <tool>.` | 거부. **연속 10회면 턴 중단**이고, `-p` 는 런이 끝나며 실행 에러를 보고 |

마지막 줄이 중요함. **서버측 검토 쪽은 이미 `-p` 런을 끝내고 있었음.** 2.1.337 은 그 처리를 서버측 10회 연속이라는 특수 조건 밖으로, 즉 **"검사를 못 했다"는 사건 일반으로 넓힌 것**으로 읽는 편이 맞음.

그리고 분류기가 **판정을 내려서 막은 것**과 **판정을 못 낸 것**은 계속 다른 길임. 전자는 알림이 뜨고 `/permissions` 의 `Recently blocked` 에 쌓이며, **연속 3회 또는 누적 20회**면 auto 모드가 멈추고 프롬프트로 돌아감(임계값은 설정 불가). 후자는 그 집계에 안 들어감.

## 비대화형 쪽이 바뀐 것의 실무 의미

`-p` 와 SDK 실행은 **v2.1.302 부터 권한 모드를 안 적으면 Manual 모드로 시작**함. Manual 에서는 승인이 필요한 호출이 전부 거부되므로 분류기가 돌 일이 없고, 따라서 이 변경과 무관함. exit 1 이 새로 보이기 시작하는 쪽은 **`--permission-mode auto` 를 적어 둔 실행**, 다시 말해 사람 승인 없이 파일을 고치게 하려고 auto 를 켠 CI 잡임.

`claude -p` 는 **성공에 0, 실패에 0 이 아닌 코드**를 돌려주고 스크립트가 그걸로 분기하라고 문서가 적음. 그래서 바뀌는 그림이 이럼.

- 전: 분류기 호출이 rate limit 에 걸리면 **그 도구 호출만 조용히 빠지고** 모델은 계속 일함. 산출물이 반쯤 빈 채로 **종료 코드 0** 이 나오고, 워크플로는 성공으로 표시됨
- 후: 같은 상황에서 런이 **`is_error: true` 와 exit 1** 로 끝남. 워크플로가 빨간불이 되고, 왜 실패했는지 보러 가게 됨

반쯤 한 작업을 성공으로 커밋하는 쪽과 재실행을 요구하는 쪽 중에서 **후자를 기본값으로 고른 것**임. 이 저장소처럼 **에이전트가 만든 변경을 PR 로 올리는 파이프라인**에서는 후자가 맞음. 검사가 안 돈 상태로 통과한 행동이 섞인 PR 이 제일 곤란한 결과이기 때문임.

`CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 을 켜는 것이 정당한 경우는 좁음. **부분 산출물이라도 받는 쪽이 재실행보다 싼 잡**, 예를 들어 여러 저장소를 돌면서 한 건 실패를 그냥 넘겨도 되는 배치 정도임. 끄기 전에 **런 결과에서 어떤 도구 호출이 빠졌는지 읽을 방법을 먼저 갖추는 편**이 맞음. 그게 없으면 조용한 성공으로 되돌아가는 것과 같음.

## 같은 주에 검사 범위도 넓어짐

v2.1.336(2026-12-03) 에 한 줄이 있음.

> "Changed auto mode to review more Bash and PowerShell commands"

설정 문서 쪽 기본값 서술은 이럼. auto 모드가 **임의 코드를 돌릴 수 있는 allow 룰만 중지**시킴. `Bash(*)` 같은 툴 전체·와일드카드 룰과 `Bash(python *)` 같은 인터프리터·셸 래퍼 프리픽스가 거기 해당함. 반면 `Bash(npm test)` 처럼 **다른 allow 룰이 매치한 명령은 분류기를 건너뜀**. 문서가 그 위험을 직접 적어 둠: 룰의 프리픽스가 예상하지 못한 **파괴적 인자가 그대로 통과**할 수 있음. 그 구멍을 닫는 스위치가 `autoMode.classifyAllShell`(v2.1.193 이상, 기본 `false`)이고, 켜면 세션 동안 **셸 allow 룰 전체가 중지**돼 모든 명령이 분류기를 지남.

**다만 2.1.336 이 넓힌 것이 이 기본값인지는 확인할 수 없었음.** 릴리스 노트가 한 줄이고, 설정 문서의 기본값 서술이 변경 전 문언인지 변경 후 문언인지 구별할 근거가 문서 안에 없음. 확인된 것은 **검사 대상이 늘었다는 사실**과 **`classifyAllShell` 이 여전히 기본 `false` 로 적혀 있다는 것**까지임.

이 둘을 같이 놓으면 방향이 보임. 검사를 더 많이 돌리고, 검사가 실패한 것은 조용히 넘기지 않음. 분류기 호출이 늘면 **실패 확률도 같이 늘기** 때문에 두 변경은 하나의 묶음으로 봐야 함.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 같은 "모드 위에 얹히는 통제" 계열. 그쪽은 경로 울타리라 모델 판정이 필요 없고, 이쪽은 판정이 실패할 수 있는 층임. 울타리가 분류기보다 믿을 만한 이유가 이 문서의 다섯 가지 실패 경로임 |
| [Claude를 제품 전체에서 봉쇄하기](./2026-05-25-containing-claude-across-products.md) | auto 모드 분류기의 공개 수치가 나온 자리. **정상 명령 차단 0.4%, 과도한 행동 통과 17%** 였음. 그 17% 는 판정이 **틀린** 비율이고, 이 문서는 판정이 **없는** 경우임 |
| [Claude Code 2.1.309의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md) | 셸 문자열 해석 층이 번번이 진다는 결론. `classifyAllShell` 의 존재 이유가 정확히 그것이고, allow 룰 프리픽스가 인자를 못 막는다는 문서 문언이 같은 이야기임 |
| [Managed Agents의 auto 권한 정책](./2026-09-10-managed-agents-auto-permission.md) | 서버가 판정하는 같은 구조. 그 문서가 "판정 주체와 오탐률을 문서가 밝히지 않는다"로 남긴 유보가 여기서도 안 풀림 |
| [거절 과금과 폴백](../practices/2026-09-24-refusal-billing-and-fallback.md) | 분류기 요청도 모델 요청이라 안전 검사·rate limit 를 그대로 맞음. 본선 대화가 아닌 **검사 경로의 실패가 세션을 멈추는 구조**라는 점이 이 문서의 세 번째 실패 경로와 같은 자리 |

## 짚어야 할 것

- **문서가 아직 안 따라왔음.** 2.1.337 변경에 해당하는 서술이 `Permission modes` 와 `Errors` 양쪽에 없음. 두 페이지는 2026-12-05 확인 기준으로 여전히 비대화형 `-p` 에 대해 "행동이 안 돌고 런은 계속된다"(`Claude Code doesn't stop the run`)로 적고 있음. 릴리스 노트와 문서가 **정면으로 어긋나 있는 구간**이므로, 실제 동작은 자기 버전에서 종료 코드를 직접 확인하는 편이 맞음
- **`CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` 가 환경변수 레퍼런스에 없음.** 알파벳 순으로 `CLAUDE_CODE_DISABLE_ULTRATHINK` 와 `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT` 사이에 들어갈 자리인데 비어 있음. 변수의 존재와 철자는 릴리스 노트 한 줄이 유일한 출처임
- **"most of them" 의 범위를 확인할 수 없었음.** VS Code·데스크톱·백그라운드 에이전트에서 **대부분** 승인 프롬프트가 뜬다고만 적혀 있고, 어떤 경우가 여전히 거부로 남는지는 적혀 있지 않음. 위 다섯 경로 중 어디가 프롬프트로 가는지도 매핑할 근거가 없음
- **터미널 세션이 두 줄 어디에도 안 적혀 있음.** 프롬프트로 바뀐 대상은 VS Code·데스크톱 Code 탭·백그라운드 에이전트고, exit 1 쪽은 `-p` 와 SDK 임. 대화형 터미널 세션의 동작이 바뀌었는지는 **확인할 수 없었음**
- **이 변경으로 실패하는 CI 잡의 비율을 가늠할 근거가 없음.** 분류기 호출이 얼마나 자주 실패하는지에 대한 공개 수치가 없음. [봉쇄 문서](./2026-05-25-containing-claude-across-products.md)의 0.4% 는 차단율이고 실패율이 아님
- 릴리스 노트는 **날짜가 없음.** 위 날짜는 `gh api repos/anthropics/claude-code/releases` 의 `published_at` 이고, `code.claude.com` 의 변경 이력 페이지가 적는 날짜(2.1.337 은 December 4, 2026)와 일치함

## 유효기간

**2026-12-05 확인 기준이고 최신 릴리스가 2.1.337 임.** 이 릴리스는 하루에 한두 개씩 나오므로 버전 번호는 읽는 시점에 이미 낡았다고 보는 게 맞음. 다시 볼 때 확인할 것 셋. **`Errors` 페이지의 auto 모드 항목에 exit 1 과 `is_error` 서술이 들어왔는지**(들어오면 위 유보 둘이 한 번에 풀림), **환경변수 레퍼런스에 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` 행이 생겼는지**, 그리고 **`autoMode.classifyAllShell` 의 기본값이 `true` 로 바뀌었는지.** 셋째가 바뀌면 분류기 호출량이 늘어 이 문서의 실패 경로가 더 자주 보이게 됨. 버전별 변경은 `gh api repos/anthropics/claude-code/releases` 로 받아 `auto mode`·`classifier`·`safety check` 줄만 훑어도 대부분 잡힘.
