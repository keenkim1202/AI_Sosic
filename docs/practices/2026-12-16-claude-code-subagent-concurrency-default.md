---
title: 서브에이전트 동시 한도 20에서 64로, 팬아웃을 막으려 만든 캡이 5개월 만에 3.2배로 열림
source: https://code.claude.com/docs/en/sub-agents
author: Anthropic
published: 2026-12-16
collected: 2026-12-27
tags: [claude-code, subagent, orchestration, parallel, llm-cost, harness]
---

출처: [Subagents, Concurrent subagent limit](https://code.claude.com/docs/en/sub-agents) · [환경 변수 레퍼런스](https://code.claude.com/docs/en/env-vars) · [Claude Code 체인지로그](https://code.claude.com/docs/en/changelog) (2026-12-27 확인)

## 요약

**Claude Code 2.1.349(2026-12-16)가 한 세션에서 동시에 돌 수 있는 서브에이전트 기본값을 20에서 64로 올렸고, 메모리가 4GB 이하인 기기는 32로 뒀음.** 이 캡은 원래 **2.1.217(2026-07-21)**에 생긴 것인데, 그때 체인지로그가 붙인 이유가 "so one message can't fan out unbounded background agents"였음. 즉 **메시지 하나가 무한정 팬아웃하는 것을 막으려고 세운 상한을 5개월 만에 3.2배로 연 것**이고, 숫자만 바뀌었지 그 이유가 사라졌다는 설명은 어디에도 없음.

같은 릴리스가 서브에이전트 버그 넷을 같이 고쳤는데 그중 하나가 **"동시에 가져온 웹 페이지들의 사실을 서로 섞는"** 것임. 넓힌 자리와 고친 자리가 같으므로, 한도를 믿고 팬아웃을 늘리기 전에 **그 전까지 병렬로 받아온 결과를 어디까지 믿고 있었는지**부터 봐야 함.

## 바뀐 숫자

| 항목 | 2.1.349 이전 | 2.1.349 이후 |
|---|---|---|
| 세션당 동시 서브에이전트 | **20** | **64** (메모리 4GB 초과) / **32** (4GB 이하) |
| 조정 변수 | `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` | 같음. 양의 정수만 받고 나머지는 무시 |
| 중첩 깊이 | 3층 (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`) | 변동 없음 |

체인지로그 문언은 이것임.

> "Changed the default limit on subagents running at once in a session from 20 to 64, or 32 with 4 GB of memory or less; set `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` to choose another"

환경 변수 레퍼런스 쪽은 같은 변화를 조금 다르게 적음.

> "The default on your machine is 64, or 32 with 4 GB of memory or less. Before v2.1.349, it could be as low as 20."

**"as low as 20"**과 **"from 20"**은 같은 말이 아님. 이전 기본값이 항상 20이었는지, 조건에 따라 더 높은 값이었는지는 두 페이지로는 **확인할 수 없었음.** 20을 기준으로 잡아둔 운영 설정이 있으면 자기 버전의 실제 값을 먼저 확인하는 편이 안전함.

## 64는 동시 실행 상한이 아니라 거절이 시작되는 지점임

문서 문언이 **"before the Agent tool refuses to spawn another"**임. 대기열이 아니라 거절이고, 한도에 닿으면 `Concurrent subagent limit reached`가 뜨며 **돌던 것이 끝난 뒤에야** 더 띄울 수 있음.

그런데 세는 방식에 예외가 셋 있고, 이게 숫자의 뜻을 바꿈.

| 예외 | 한도와의 관계 |
|---|---|
| `/subtask` 포크, 재개된 서브에이전트 | 한도에 **세지만 막히지는 않음** |
| Ultracode 세션 | 한도 **면제** |
| Workflow 에이전트, agent team 팀메이트 | 한도에 **세지 않음** |

세 번째 줄이 중요함. **세지 않는 실행 경로가 있으므로 실제로 동시에 도는 에이전트 수는 64를 넘을 수 있음.** 64는 기기 부하의 상한이 아니라 `Agent` 툴이 새 요청을 거절하기 시작하는 문턱임. 비용 상한으로 쓰려고 이 값을 낮춰 잡는 경우, Workflow 쪽으로 도는 작업은 그 계산 밖에 있다는 뜻이 됨.

중첩 깊이 기본값 3층과 섞어 읽는 것도 조심할 것. 동시 한도는 문서 문언상 **세션 단위**이므로 층을 쌓는다고 층마다 64개가 생기지 않음. 깊이 한도에 닿으면 Claude Code가 포크를 뺀 모든 서브에이전트에서 `Agent` 툴을 거둬가고, 포크는 툴을 들고 있되 호출하면 에러를 돌려줌.

## 메모리로 갈리는 기본값

4GB라는 경계는 개발 기기에서는 잘 안 걸림. 걸리는 자리는 **CI 러너와 컨테이너**임. 같은 저장소, 같은 설정으로 돌려도 로컬에서는 64, 작은 러너에서는 32가 되므로 **팬아웃 규모가 환경에 따라 조용히 반으로 갈림.** 재현 가능한 파이프라인을 원하면 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`를 명시적으로 박는 편이 나음.

다만 **어떤 메모리 값을 읽는지는 문서에 없음.** 물리 RAM인지 cgroup 한도인지, 컨테이너에서 호스트 메모리를 보는지는 **확인할 수 없었음.** 32와 64 중 어느 쪽이 적용됐는지 알려주는 표시도 문서에 없음.

## 같은 릴리스가 고친 서브에이전트 버그 넷

2.1.349의 수정 항목에서 서브에이전트에 직접 걸리는 것들임. 전부 체인지로그 문언 그대로임.

- "Fixed subagents **mixing up facts between web pages that they fetched at the same time**"
- "Fixed subagents **losing a very large starting prompt to auto-compaction**, and a `/login` to another account resetting a 400K auto-compact window to 1M"
- "Fixed subagents being unable to **stop the background agents they started**"
- "[VSCode] Fixed a subagent's work being **lost when you answer No to its permission request**"

첫 줄이 이 문서에서 가장 값어치 있는 사실임. **동시 수집이 사실 귀속을 흐리던 모양이었다는 뜻**이고, 그것을 한도 3.2배 인상과 **같은 릴리스**에서 고쳤음. 두 항목의 인과를 체인지로그가 적지는 않았지만, 순서로 읽으면 "병렬 수집이 믿을 만해졌으니 한도를 열었다"로도 "한도를 열기로 했으니 급한 것부터 고쳤다"로도 읽힘. 어느 쪽이든 **2.1.349 이전에 병렬 리서치 서브에이전트가 돌려준 요약은 재검증 대상임.**

두 번째 줄은 비용 쪽에 걸림. 큰 시작 프롬프트가 auto-compaction에 먹히면 서브에이전트는 **지시의 일부를 못 본 채로 일하고 결과는 정상처럼 돌아옴.** 실패가 에러로 안 나오는 종류라 로그로 잡히지 않았을 자리임.

## 승인 부하가 뒤로 몰림

같은 릴리스의 개선 항목 하나가 여기 붙음.

> "Improved auto mode, when connected to Anthropic directly, to also ask you about a command it blocked in a subagent, once the subagent has finished"

막힌 명령을 **서브에이전트가 끝난 뒤에** 묻는 구조임. 이전처럼 그냥 사라지는 것보다 낫지만, 동시 64개가 각자 끝나면서 승인 질문을 뱉는 그림이 됨. [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](../security/2026-08-05-agent-approval-miss-rates.md)의 결론, 즉 승인 정확도를 올리는 것보다 위험한 명령을 승인 대상에서 빼는 게 싸다는 판단이 한도를 올릴수록 더 맞는 말이 됨.

## 그래서 올릴 것인가

문서는 권고를 하지 않음. 아래는 이 저장소의 판단임.

- **기본값을 그대로 두는 쪽이 기본.** 20에서 64로 열린 것은 상한이지 목표가 아님. 한 메시지에서 실제로 20개를 넘겨 쓰게 되는 작업 모양은 흔하지 않음
- **올리는 게 맞는 경우는 읽기 전용 팬아웃 하나.** 파일·심볼 탐색처럼 결과가 짧고 쓰기가 없는 작업이면 벽시계 시간을 번 만큼만 토큰을 씀
- **쓰기가 섞이면 올리지 말 것.** 동시에 고치는 에이전트가 늘면 충돌 해결이 사람에게 돌아오고, 그 비용은 토큰으로 안 찍힘
- **CI에서는 숫자를 박을 것.** 러너 메모리에 따라 갈리는 기본값에 의존하면 같은 파이프라인이 환경마다 다른 규모로 돎

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Managed Agents 다이내믹 워크플로](../agents/2026-10-09-managed-agents-dynamic-workflows.md) | 서버측도 run 하나에 **동시 64 스레드**로 같은 숫자임. 다만 그쪽은 문서 스스로 "the API doesn't guarantee this number"라고 적어 둔 값이고, 이쪽은 기기 메모리로 갈리는 로컬 기본값임. 숫자가 같다고 같은 보장이 아님 |
| [대규모 AI 코딩 비용 관리](./2026-08-07-managing-ai-coding-costs.md) | 레버 4(토큰 오버헤드)가 정확히 이 자리. 워크트리에 에이전트를 병렬로 굴리는 운영에서 동시 한도는 비용 상한과 같은 뜻임 |
| [Graph Engineering](./2026-07-20-graph-engineering.md) | "병렬로 펼치면 벽시계 시간을 버는 대신 실패 표면이 늘어난다"는 쪽. 한도 3.2배는 그 표면의 3.2배이기도 함 |
| [Claude API 서버측 compaction](./2026-09-20-claude-api-compaction.md) | 서브에이전트가 큰 시작 프롬프트를 auto-compaction에 잃던 버그가 이번에 고쳐짐. 무엇을 버릴지 하네스가 정하는 문제의 로컬판 |
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](../security/2026-08-05-agent-approval-miss-rates.md) | 동시 64개가 끝나면서 몰리는 승인 질문 |
| [Claude Code effort 해석 순서](./2026-10-27-claude-code-effort-resolution.md) | 같은 하네스의 다른 기본값. 서브에이전트마다 effort와 모델이 어떻게 정해지는지가 동시 수와 곱해져 비용이 됨 |

## 짚어야 할 것

- **공식 문서와 체인지로그만 읽었고 직접 돌려보지 않았음.** 64개를 실제로 띄웠을 때 무엇이 먼저 터지는지(메모리, API 레이트 리밋, 파일 와치)는 문서에 없음. 같은 릴리스에 "Linux: Fixed dev servers and other programs stopping with 'No space left on device' because Claude Code had used up the system's file watches"가 있다는 것은 정황일 뿐이고, 동시 한도 인상과의 인과는 체인지로그 어디에도 적혀 있지 않음
- **이전 기본값이 항상 20이었는지 확인할 수 없었음.** 체인지로그는 "from 20 to 64", 환경 변수 레퍼런스는 "could be as low as 20"으로 어긋남
- **메모리 판정 기준을 확인할 수 없었음.** 물리 RAM인지 컨테이너 한도인지, 적용된 값을 확인하는 방법이 있는지 문서에 없음
- **인상 이유가 공개돼 있지 않음.** 2.1.217이 캡에 붙여둔 이유("one message can't fan out unbounded background agents")가 왜 더 이상 유효하지 않은지는 어느 페이지에도 없음
- "그래서 올릴 것인가" 절은 **원문에 없는 판단임.** 문서와 체인지로그는 숫자와 조정 방법만 적음

## 유효기간

**2026-12-27 확인 기준이고, 체인지로그의 최신 항목은 2.1.358(2026-12-24)임.** 이 값은 반년 안에 한 번 3.2배로 움직인 전례가 있으므로 숫자를 인용할 때는 버전을 같이 적을 것. 다시 볼 때 확인할 것 셋. **기본값이 또 움직였는지**, **4GB 경계가 다른 값으로 바뀌었는지**, 그리고 **면제 목록(Ultracode 세션, Workflow 에이전트, agent team 팀메이트)이 늘었는지**. 세 번째가 늘면 "64"가 뜻하는 범위가 또 줄어듦. 체인지로그에서 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`를 찾는 것이 가장 빠름.
