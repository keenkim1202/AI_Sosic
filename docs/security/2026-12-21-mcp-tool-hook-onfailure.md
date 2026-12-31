---
title: mcp_tool 훅의 onFailure, 게이트를 세웠다고 믿으면 틀림
source: https://code.claude.com/docs/en/hooks
author: Anthropic
published: 2026-12-21
collected: 2026-12-31
tags: [agent-security, claude-code, mcp, permissions, guardrail, human-in-the-loop]
---

출처: [Claude Code Hooks reference](https://code.claude.com/docs/en/hooks) · [Claude Code 릴리스 노트](https://code.claude.com/docs/en/release-notes) (v2.1.353 / v2.1.354 항목, 2026-12-31 확인)

## 요약

`mcp_tool` 훅을 `PreToolUse` 에 걸어 정책 게이트로 쓰고 있다면, **훅이 실패했을 때 기본 동작은 차단이 아니라 통과**임. 문서가 이것을 완곡하게 적지 않음. **"A policy hook with a wrong path or a crashing script then lets everything through."** 닫으려면 `onFailure: "block"` 을 명시해야 하고, 이 필드는 **v2.1.295 이상**, `mcp_tool` 훅에 한해서는 **v2.1.328 이상**이 필요함. 그리고 이 자리의 동작이 **사흘 사이에 두 번 뒤집혔음.** v2.1.353(2026-12-18)이 연결·세션 소실 시 차단하도록 바꿨다가, v2.1.354(2026-12-21)가 차단 대신 **재시도**로 되돌리면서 **같은 훅이 두 번 돌 수 있게** 됐음. 훅이 부작용을 가지면 이제 멱등해야 함.

## 왜 이게 조용한 구멍인가

훅은 설정 파일에 한 번 적고 나면 눈에 안 보임. `PreToolUse` 에 스캐너를 붙여 두면 "게이트가 서 있다"고 믿게 되는데, 이 믿음이 성립하려면 **훅이 실패했을 때 무엇이 일어나는지**를 알아야 함. 문서가 정한 기본값은 이럼.

> "On most events, when a hook fails or times out, Claude Code still carries out the action."

즉 **훅을 안 건 상태와 훅이 깨진 상태가 구분되지 않음.** 스크립트 경로를 오타 냈거나, MCP 서버가 안 붙어 있거나, 타임아웃이 났거나 전부 같은 결말임. 액션은 그냥 나감. 터미널 트랜스크립트에 `<hook name> hook failed` 줄이 뜨지만 그건 사후 통지이고 게이트가 아님.

`mcp_tool` 훅은 여기서 한 칸 더 취약함. 커맨드 훅은 로컬 프로세스 실행이라 실패 조건이 좁은데, `mcp_tool` 훅은 **MCP 서버와의 연결을 매번 타야 함.** 문서가 적은 조건이 이것임.

> "If the server isn't connected at that point, the hook fails. The hook doesn't start an OAuth flow, so authenticate the server from `/mcp` first."

로그인 만료, 서버 재시작, 원격 HTTPS 서버의 일시적 거절이 전부 "게이트 통과"로 끝남.

## 실패로 세는 것

`onFailure` 가 반응하는 "실패"의 정의가 생각보다 넓음. 문서가 여섯 가지로 나열함.

| 분류 | 내용 |
|---|---|
| Can't start | 커맨드 훅이 시작 자체를 못 함. 스크립트나 실행 파일이 없는 경우 |
| 0도 2도 아닌 종료 코드 | `permissionDecision: "allow"` 를 담은 JSON 을 출력했더라도 실패로 셈. JSON 판정을 돌려주려면 **반드시 0으로 종료**해야 함 |
| HTTP error | HTTP 훅의 연결 실패, 또는 2xx 가 아닌 상태 코드 |
| MCP failure | `mcp_tool` 훅의 서버가 연결돼 있지 않거나, 툴이 에러를 반환함 |
| Timeout | 훅의 `timeout` 에 도달함 |
| Invalid output | JSON 파싱 실패 또는 스키마 검증 실패 |

두 번째 줄이 함정임. 판정을 JSON 으로 내보내면서 종료 코드로도 신호를 주려던 훅은 **판정이 통째로 버려짐.**

그리고 `mcp_tool` 에만 붙는 조건이 하나 더 있음. `"block"` 이 설정된 `PreToolUse`·`UserPromptSubmit` 같은 이벤트에서는 **비어 있지 않은 응답도 실패로 셈.** 예외는 `{}` 이거나, `reason` 이외의 훅 출력 필드를 설정한 JSON 인 경우뿐임. 수다스러운 툴, 즉 사람이 읽을 요약 텍스트를 같이 돌려주는 스캐너를 그대로 붙이면 **전부 차단으로 떨어짐.** fail closed 로 돌리는 순간 훅 서버의 출력 형식을 같이 손봐야 한다는 뜻임.

## 사흘 사이의 왕복

이 자리의 기본 동작이 12월 중순에 두 번 움직였음. 릴리스 노트 문언 그대로임.

| 버전 | 날짜 | 바뀐 것 |
|---|---|---|
| v2.1.353 | 2026-12-18 | "Changed `mcp_tool` hooks to block the action they guard in some cases when their server's connection or session is lost; set `"onFailure": "continue"` on the hook to let the action go ahead" |
| v2.1.354 | 2026-12-21 | "Changed `mcp_tool` hooks to retry, so they may run twice, instead of blocking when their server restarts or its connection keeps dropping; set `"onFailure": "block"` to block if the retry fails" |
| v2.1.354 | 2026-12-21 | (버그 수정) "Fixed `mcp_tool` hooks sometimes being skipped just after their MCP server's session expired, mainly in `claude -p` and the SDK, and staying off after a remote HTTPS server had refused connections" |

읽어야 할 것은 두 가지임.

**첫째, 권고 문구의 방향이 사흘 만에 반대가 됐음.** 12-18 노트는 `"continue"` 를 쓰라고 적고 12-21 노트는 `"block"` 을 쓰라고 적음. 같은 필드에 대해 릴리스 노트가 서로 반대 값을 권한다는 것은, **그 필드를 안 적어 둔 설정은 버전에 따라 다르게 돈다**는 뜻임. 유일하게 안정적인 상태는 `onFailure` 를 **명시해 두는 것**임. 어느 쪽이든.

**둘째, 세 번째 줄이 첫 두 줄보다 무거움.** 세션 만료 직후 훅이 스킵됐고, 원격 HTTPS 서버가 한 번 거절한 뒤로는 **계속 꺼진 상태로 남았음.** 이건 기본값 논쟁이 아니라 게이트가 조용히 사라져 있던 구간임. `claude -p` 와 SDK 에서 주로 났다고 적혀 있는데, 그쪽이 바로 CI 와 무인 실행 경로임. **v2.1.354 미만을 CI 에서 돌리면서 `mcp_tool` 훅을 정책 게이트로 믿고 있었다면, 그 구간의 집행 기록은 신뢰할 수 없음.**

## 훅이 두 번 돌 수 있다는 것

재시도가 들어오면서 생긴 새 요구사항임. 릴리스 노트가 "so they may run twice" 라고 명시적으로 적었음.

판정만 돌려주는 훅은 상관없음. 문제는 **부작용이 있는 훅**임. 감사 로그 한 줄 기록, 티켓 생성, 외부 스캔 제출, 카운터 증가 같은 것들. 이것들은 이제 중복 실행을 전제로 써야 함. 툴 인자에 호출 식별자를 실어 서버 쪽에서 중복을 접는 것이 가장 단순한 형태임. `input` 이 `${path}` 치환을 지원하므로 훅 입력 JSON 에서 식별 가능한 값을 끌어다 쓸 수 있음. 다만 **훅 입력에 호출마다 고유한 ID 가 있는지는 이 문서로 확인하지 못했음.**

재시도의 **횟수와 간격도 릴리스 노트와 레퍼런스 어디에도 없음.** 그래서 "두 번"이 상한인지 전형적인 값인지 알 수 없고, 재시도가 도는 동안 툴 호출이 얼마나 지연되는지도 모름. 훅의 `timeout` 이 재시도 전체에 걸리는지 한 번당 걸리는지 역시 **확인할 수 없었음.**

## 실패가 다 같지 않음

이 자리를 설계할 때 걸리는 것은 실패 처리가 **한 가지가 아니라는 것**임. 같은 `mcp_tool` 훅인데 경로마다 결말이 다름.

- **서버 미연결, 툴 에러, 타임아웃**: `onFailure` 미설정이면 액션 진행
- **읽을 수 없는 응답**(서버 메시지가 너무 커서 텍스트가 잘린 경우): 문서가 "this hook gave no verdict" 라고 적고, **`PreToolUse` 에서는 Claude Code 가 그 툴 호출을 거부함.** 여기는 설정 없이도 fail closed 임. 반면 `UserPromptSubmit`·`PostToolUse`·`Stop` 에서는 non-blocking
- **`SessionStart`(시작·`--continue`·`--resume` 포함)와 모든 `Setup` 이벤트**: MCP 서버가 뜨기 전이라 **`mcp_tool` 훅을 아예 호출하지 않고 건너뜀.** 디버그 로그에 `mcp_tool hooks are not available for the 'SessionStart' hook event (no MCP client context)` 가 남음. 문서는 시작 시점 작업에 `type: "command"` 훅을 쓰라고 권함

마지막 항목이 설계에 직접 걸림. **세션 시작 시점에 정책을 심는 용도로 `mcp_tool` 훅을 쓰면 그 훅은 한 번도 안 돎.** 실패가 아니라 비호출이라 실패 통지도 없음.

그리고 `onFailure` 자체가 **효과 없는 자리**가 있음. `Stop`·`SubagentStop`·`TaskCompleted`·`TeammateIdle` 네 이벤트와, `async`·`asyncRewake` 를 설정한 백그라운드 커맨드 훅임. 앞의 넷은 종료 코드 2 가 "계속 일하라"는 뜻이라 차단 의미가 성립하지 않기 때문임.

## MCP 프로토콜 쪽 사정과 맞물림

재시도로 간 결정이 Claude Code 혼자의 취향은 아님. [MCP 2026-07-28 스펙](../infra/2026-07-28-mcp-stateless-spec.md)이 **SSE 재개 기능(`Last-Event-ID`, 이벤트 ID)을 제거**했고, 그 결과 "응답 스트림이 끊기면 진행 중이던 요청이 날아가고, 클라이언트가 새 요청 ID 로 다시 보내야" 하는 구조가 됐음. 끊긴 요청을 이어받을 방법이 프로토콜에 없으면 클라이언트가 할 수 있는 것은 **차단하거나 다시 보내거나** 둘뿐임. v2.1.353 이 전자를, v2.1.354 가 후자를 고른 것임.

같은 스펙이 세션을 없앴는데도 릴리스 노트가 "server's session is lost" 를 실패 원인으로 적는다는 점은 짚어 둘 만함. 서버가 어느 스펙 개정으로 도는지에 따라 이 실패 조건이 다르게 나타날 수 있는데, **두 문서 어느 쪽도 지원 개정을 명시하지 않음.**

## 로컬 MCP 서버를 쓰는 쪽이 먼저 걸림

재시작이 잦은 서버일수록 이 구간을 자주 지남. Xcode 가 띄우는 MCP 서버처럼 IDE 수명에 묶인 것, 개발 중인 로컬 서버, 노트북 잠자기를 건너뛴 원격 서버가 전부 여기에 해당함. [Xcode 27의 에이전트 표면](../agents/2026-08-26-xcode-27-agent-surface.md)이 정리한 대로 플러그인이 MCP 서버 설정을 담고 있고, [세션 중간에 서버를 붙이는 경로](../practices/2026-09-22-inline-tool-definitions.md)도 있음. 서버가 오르내리는 시점에 훅이 어느 쪽으로 떨어지는지를 모르는 상태로 게이트를 세워 둔 것이 가장 나쁜 조합임.

실무 결론은 짧음. **`mcp_tool` 훅을 정책 집행에 쓸 거면 `onFailure` 를 적고, 안 쓸 거면 그것이 게이트가 아니라 관찰이라고 적어 두는 것.** 둘 중 어느 쪽도 아닌 설정이 지금 가장 흔함.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude Code 2.1.309의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md) | 그 문서의 결론이 "로컬 권한 규칙은 경계가 아니라 완화 수단". 훅은 그 규칙 바깥에 따로 서 있는 층인데 기본값이 같은 방향(fail open)임 |
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 그쪽은 파서가 포기할 때의 기본값이 통과에서 프롬프트로 뒤집힌 사례. 같은 "실패 시 기본값" 질문이고 방향은 반대로 갔음 |
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](./2026-08-05-agent-approval-miss-rates.md) | 훅을 게이트로 거는 동기가 보통 "사람 승인에 기대지 않겠다"는 것임. 그 대체재가 조용히 빠질 수 있다는 것이 이 문서 |
| [MCP 2026-07-28 스펙](../infra/2026-07-28-mcp-stateless-spec.md) | SSE 재개 제거로 끊긴 요청을 이어받을 수 없게 된 것이 재시도 결정의 전제 |
| [Claude Code Mods](../agents/2026-10-04-claude-code-mods.md) | 프로세스 안에서 도는 JS 가 툴 호출을 가로채는 다른 층. 훅과 mod 가 같은 호출에 겹쳐 걸릴 때의 우선순위는 두 문서 모두 적지 않음 |

## 짚어야 할 것

- **문서가 `onFailure` 의 기본값을 리터럴로 적지 않음.** "On most events ... still carries out the action" 이라는 서술과 Windows 예외 설명에 나오는 `"continue"` 로 미뤄 짐작할 수 있을 뿐임. 기본값이 공식적으로 `"continue"` 인지는 **확인할 수 없었음**
- **재시도 횟수·간격·타임아웃 적용 범위가 공개돼 있지 않음.** "may run twice" 라는 문언만 있음
- **`onFailure: "block"` 이 설정된 상태에서 재시도가 어떻게 겹치는지 불명확함.** 릴리스 노트는 "block if the retry fails" 까지만 적음. 재시도 중 부작용이 두 번 날 수 있는지는 **확인할 수 없었음**
- **직접 돌려보지 않았음.** 공식 레퍼런스와 릴리스 노트만 읽은 것이고, v2.1.353 과 v2.1.354 사이의 실제 동작 차이를 재현하지 않았음
- 릴리스 노트는 v2.1.353 의 차단 동작이 "in some cases" 라고만 적고 **어떤 경우인지 열거하지 않음.** 그래서 두 버전 사이 구간에서 무엇이 차단됐는지는 로그로만 확인 가능함

## 유효기간

**2026-12-31 확인 기준이고 최신 릴리스는 v2.1.358(2026-12-24)임.** 기본 동작이 나흘 사이에 두 번 움직인 자리라 이 문서는 빨리 낡을 수 있음. 다시 볼 때 확인할 것 셋. **`onFailure` 의 기본값이 레퍼런스에 리터럴로 적혔는지**, **재시도 횟수와 간격이 공개됐는지**, 그리고 **v2.1.353 처럼 다시 fail closed 로 돌아갔는지**. 위 표의 릴리스 노트 문언을 갱신하지 말고 [릴리스 노트](https://code.claude.com/docs/en/release-notes)에서 `mcp_tool` 과 `onFailure` 를 다시 검색하는 편이 빠름.
