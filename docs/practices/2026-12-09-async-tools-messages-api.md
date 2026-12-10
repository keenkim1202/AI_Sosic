---
title: Messages API 비동기 툴, 느린 툴 호출에 결과를 두 번 보내는 경로
source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
author: Anthropic
published: 2026-12-09
collected: 2026-12-10
tags: [claude, tooling, coding-agent, prompt-caching, llm-cost, agent-security]
---

출처: [Async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools) · [Make tool calls async](https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async) · [Async tools with other features](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools-with-other-features) · [Async tool errors](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tool-errors) · [Handle async tool output safely](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely) · [API 릴리스 노트 2026-12-09 항목](https://platform.claude.com/docs/en/release-notes/api) (문서 확인은 **2026-12-10**). 프론트매터의 `published` 는 릴리스 노트 항목 날짜임. 문서 페이지 자체에는 발행일이 없음

## 요약

**2026-12-09 에 Messages API 에 비동기 툴이 붙었고 베타가 아니라 stable 로 나왔음.** 지금까지 툴 호출 하나는 결과 하나였고, 느린 툴이 돌아올 때까지 대화가 멈춰 있었음. 같은 응답에서 동시에 호출된 빠른 툴의 결과조차 받지 못했음. 비동기 툴은 그 호출에 **`status: "running"` 인 `tool_result` 를 먼저 보내** 호출을 열어 둔 채로 대화를 진행시키고, 작업이 끝나면 **같은 `tool_use_id` 로 결과를 한 번 더 보냄.** Claude 가 결과를 기다리는 것 말고 할 일이 없을 때 호출할 대기 수단이 **`wait` 툴**이고, 이건 앱이 선언하고 앱이 답하는 툴임.

여기서 제일 중요한 문장은 기능 설명이 아니라 책임 분배임. 문서가 **"The API keeps no connection open during a wait, measures no timeout, and doesn't report which calls are running. It reads a call's state only from the conversation."** 이라고 못 박음. 즉 이건 백그라운드 잡 API 가 아님. **무엇이 돌고 있는지, 언제까지 기다릴지, 결과를 언제 끼워 넣을지를 전부 앱이 들고 있어야 함.** `max_wait_seconds` 도 `timeout_seconds` 도 API 가 집행하지 않고 Claude 에게 값만 전달됨.

앱 개발자 관점에서 갈리는 지점이 셋임. 첫째, **서버가 상태를 안 들고 있다는 게 모바일에서는 오히려 유리함.** 앱이 백그라운드로 내려가 커넥션이 끊겨도 잃을 서버측 세션이 없고, 올라와서 늦은 결과를 붙이면 됨. 대신 "지금 뭐가 돌고 있나"를 물어볼 엔드포인트가 없으니 **실행 중 호출 목록을 앱이 영속화**해야 함. 둘째, **`compaction` 파라미터(on-demand compaction)와는 아예 같이 못 씀.** `messages` 에 running 결과나 늦은 결과가 하나라도 있으면 400 이고, **모든 호출이 끝난 뒤에도 그대로임.** 셋째, SDK 의 **Tool runner 가 지원하지 않음.** 루프를 직접 써야 함.

그리고 모델별 함정이 하나 박혀 있음. **Haiku 5.5 에서는 늦은 결과와 사용자 텍스트를 같은 메시지에 담으면 결과를 무시하는 일이 더 잦음.** 문서가 그 모델만 따로 떼어 "결과는 결과만 담은 요청으로 보내고 사용자 텍스트는 다음 턴에 보내라"고 적음.

## 결과가 두 번 오는 구조

평범한 호출은 결과 하나를 받고 그 결과가 올 때까지 대화가 멈춤. 비동기 호출은 결과를 여러 번 받고, 도는 동안 대화가 계속됨. 문서가 쓰는 용어를 그대로 옮기면 이렇게 갈림.

| 용어 | 뜻 |
|---|---|
| 첫 결과(first result) | 호출 직후 `user` 메시지에 담는 결과 |
| 늦은 결과(late result) | 같은 호출에 대한 그 이후의 모든 결과 |
| running 결과 | `status: "running"` 인 `tool_result`. 호출을 **열어 둠** |
| final 결과 | 그 외의 모든 `tool_result`. 호출을 **끝냄** |
| 비동기 호출 | 첫 결과가 running 결과인 호출 |
| 진행 업데이트(progress update) | running 결과인 늦은 결과 |

`status` 가 가질 수 있는 값은 셋임. `running`, `completed`, `failed`. `status` 도 `is_error` 도 없는 블록은 `completed` 와 같은 뜻이고, `failed` 는 `is_error: true` 와 같은 뜻임. **한 블록에 `status` 와 `is_error` 를 같이 넣으면 400 이고, `is_error: false` 도 포함됨.** SDK 헬퍼가 `is_error` 를 대신 채워 준다면 그 헬퍼를 쓰지 말고 블록을 직접 만들라고 적혀 있음.

가장 조용히 물리는 규칙은 이것임. **`status` 가 없는 첫 결과는 내용이 무엇이든 final 결과임.** `content` 에 "작업을 시작했음"이라고 써 놔도 그 호출은 더 이상 결과를 받지 않고, 나중에 보낸 결과는 `unexpected tool_use_id` 로 떨어짐.

## wait 툴

선언은 한 줄임.

```json
{ "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }
```

- `type` 은 항상 `wait_20261101`, `name` 은 항상 `wait`. `max_wait_seconds` 는 선택이고 **`1` 에서 `86400`** 사이 정수임. `cache_control` 은 다른 툴과 동일하게 쓸 수 있음
- **첫 요청에 선언해야 함.** 나중에 붙이면 `tools` 가 바뀌어 캐시가 통째로 무효가 되고, thinking 블록이 있으면 prefix 검사에도 걸릴 수 있음
- `messages` 에 running 결과나 늦은 결과가 들어 있는 요청은 **wait 툴 항목이 반드시 있어야 함.** 모든 호출이 끝난 뒤에도 유지해야 함
- `wait` 라는 이름의 커스텀 툴은 wait 툴로 인정되지 않고, 둘을 같이 넣을 수도 없음. 이름을 바꿔야 함
- wait 툴도 요청의 툴 하나로 셈. 그래서 `tool_choice` 가 `any` 면 선택될 수 있고 `tool` 로 지목될 수도 있음. 실행 중인 호출이 없어도 Claude 가 `wait` 를 부를 수 있으니 **앱은 항상 답할 준비가 돼 있어야 함**

Claude 가 부르는 모양은 `{"type": "tool_use", "id": "toolu_02", "name": "wait", "input": {"timeout_seconds": 120}}` 형태임. `timeout_seconds` 는 선택이고 **API 는 이 값으로 아무것도 하지 않음.** 실제 한도는 `timeout_seconds` 와 `max_wait_seconds` 중 작은 값이고, 둘 다 없으면 한도가 없으니 앱이 자기 한도를 두라고 적혀 있음.

### 대기를 쥐고 있을지 판단하는 기준

wait 호출을 바로 답하지 않고 쥐고 있는 것(hold)이 정상 동작임. 문서가 주는 판단 순서는 이렇음.

- **실행 중인 호출이 없으면 쥐지 말 것.** 올 결과가 없음
- **같은 응답이 다른 툴도 호출했으면 쥐지 말 것.** 한 메시지가 그 응답의 모든 호출에 답해야 하므로, 쥐고 있으면 그 툴의 첫 결과까지 늦어짐. 결과 없는 서버 툴·MCP 커넥터 호출이 섞인 경우도 같음
- 그 외에는 **결과가 생기거나, 사용자가 메시지를 보내거나, 한도가 지날 때까지** 쥐고 있음

답할 때 쓰라고 Anthropic 이 권하는 문언이 표로 박혀 있고, **API 가 검사하지는 않음.** 늦은 결과가 같이 실렸으면 `A result arrived.`, 결과가 없는데 호출은 계속 도는 중이면 `No news. The wait ended after {seconds} seconds.`, 도는 호출도 없으면 `No call is running.` 임. `{seconds}` 는 실제로 쥐고 있던 정수 초이고 쥐지 않았으면 `0` 임.

## 앱이 지켜야 하는 규칙

늦은 결과를 보낼 때 걸리는 규칙이 여럿이고, 대부분 400 으로 떨어짐.

| 규칙 | 어기면 |
|---|---|
| 한 호출의 두 결과 사이에는 **Claude 의 응답이 하나 있어야 함** | `each tool_use must have a single result`. 연속된 `user` 메시지는 API 가 병합하므로 메시지를 나눠도 소용없음 |
| 한 메시지에 한 호출당 결과는 **하나**. 보낼 출력이 여럿이면 줄바꿈으로 이어 붙이고 `status` 는 최신 것으로 | 위와 같은 에러 |
| `tool_result` 블록은 **텍스트보다 앞**에 둠 | `tool_result` blocks must come before other content |
| final 결과 이후에는 **아무것도 보내지 않음**. 뒤늦게 온 출력은 버림 | `was sent after the call ended` |
| 호출과 그 결과들을 `messages` 에 **남겨 둠**. 끝난 뒤에도 나중 결과가 남아 있는 동안은 첫 결과까지 유지 | `unexpected tool_use_id found in tool_result blocks` |
| 툴 정의를 **대화 끝까지 유지**. 호출이 끝난 뒤에도 뺄 수 없음 | 400. 호출을 막고 싶으면 정의는 두고 `tool_removal` 블록으로 철회 |
| running·늦은 결과에 **`tool_reference` 블록을 넣지 않음** | 전용 400. 이 블록은 툴이 끝난 뒤 final 결과 하나에만, 다른 내용 없이 담아야 함 |

그리고 루프 설계 쪽에 두 가지가 더 있음.

**Claude 가 턴을 끝내도 작업은 끝난 게 아님.** 호출이 도는 중에 `stop_reason: "end_turn"` 이 툴 호출 없이 올 수 있음. 다른 호출을 보고하거나 사용자에게 답하려고 그러는 것이고, 정상 동작임. **여기서 멈추는 루프는 결과를 영원히 안 보내게 됨.** 응답이 비어 있을 수도 있어서(`content` 에 블록이 없음) 모든 응답을 그대로 저장하는 루프에는 검사가 따로 필요함. 빈 응답은 `messages` 에서 빼야 함.

**같은 툴을 다시 부르는 경우가 드물게 있음.** 늦은 결과를 쓰지 않고 재호출한다고 문서가 적음. 두 번 돌면 돈이 나가거나 상태가 바뀌는 툴이면 **재호출을 안전하게** 만들어 둘 것. 이미 도는 잡이나 저장된 결과를 돌려주고 작업을 새로 시작하지 않는 쪽임.

## 비동기로 만들 수 없는 호출

**요청이 정의한 커스텀 툴의 호출만** 비동기가 될 수 있음. 아래는 전부 안 됨.

- 서버 툴, MCP 커넥터 툴
- **Anthropic 스키마 클라이언트 툴**: bash, text editor, memory, computer use. 문서가 **"If your agent runs slow commands through an Anthropic-schema client tool, such as the bash tool, give it a custom tool for them."** 이라고 우회법을 적어 둠
- wait 툴 자신
- **Claude 의 코드가 만든 호출**(programmatic tool calling). 코드는 결과를 약 **4분** 기다리므로 그 안에 final 결과를 보내야 함. 느린 툴이면 `allowed_callers` 를 `["direct"]` 로 두거나 필드를 비워 직접 호출로 받게 하라고 적혀 있음
- 요청이 더는 정의하지 않는 툴의 호출
- 결과에 `tool_reference` 블록이 들어가는 호출

## 다른 기능과 엉키는 자리

| 기능 | 비동기 툴과 |
|---|---|
| 프롬프트 캐싱 | 지원. 늦은 결과는 `messages` 끝에 붙으니 보통 캐시를 안 깸. 깨는 경우는 아래에 따로 |
| Preserved thinking | 지원. running·늦은 결과 자체는 prefix 검사를 통과함. **wait 툴 항목을 추가·수정하거나**, thinking 블록이 든 응답보다 앞의 결과를 수정하면 걸림 |
| Context editing | 지원. `clear_tool_uses_20250919` 는 비동기 호출과 그 결과 전부를 **호출이 끝난 뒤에도 지우지 않음** |
| Compaction on demand | **불가.** `compaction` 파라미터를 쓰면 400. 모든 호출이 끝난 뒤에도 같음 |
| Compaction at a token threshold | 지원. `compact_20260112` 는 `compaction` 파라미터가 아님. 다만 `compaction` 블록 시점에 도는 호출이 있었으면 **그 앞 메시지를 지우면 안 됨** |
| Message threads | 제한적 지원. 스레드가 단명해서 분 단위 호출이 스레드보다 오래 살면 404 `thread_not_found` |
| Mid-conversation tool changes | 지원. `tool_addition` 으로 정의한 커스텀 툴도 비동기 호출을 가질 수 있고, `tool_removal` 로 철회한 뒤에도 늦은 결과를 받음 |
| Structured outputs | 지원. 호출이 도는 중에도 턴이 끝날 수 있으므로 **JSON 응답이 최종 답이 아닐 수 있음.** 완료 여부 필드를 스키마에 넣으라고 권함 |
| 서버측 fallback | `fallbacks` 에 적은 모델이 전부 비동기 툴을 지원해야 함. 아니면 400. `fallbacks: "default"` 는 미지원 모델을 건너뜀 |
| Advisor 툴 | advisor 의 `model` 도 비동기 툴을 지원해야 함. 아니면 400 |
| Batch processing | **불가.** 배치 안에서는 400 이 아니라 `errored` 결과로 끝남 |
| Tool runner (SDK) | **불가.** Messages API 를 직접 호출해야 함 |
| 토큰 카운팅 | 지원. wait 툴, API 가 결과에 덧붙인 텍스트, compaction 요약 이후에도 Claude 가 받는 호출까지 포함해서 셈 |

### 캐시를 깨는 다섯 가지

늦은 결과가 끝에 붙는 것 자체는 안전한데, 다음은 깸.

- **빈 응답 또는 빼 버린 응답 뒤의 늦은 결과.** 이전 결과 지점부터 무효가 될 수 있음
- **`compaction` 블록으로 끝난 응답 뒤의 늦은 결과.** 그 블록 앞의 최신 결과 지점부터 무효가 될 수 있음
- **wait 툴을 나중에 추가.** `tools` 가 바뀌므로 통째로
- **tool result clearing.** 비동기 호출의 결과들이 프롬프트를 `input_tokens` 트리거 위로 밀어 올려서, 새 결과마다 `clear_tool_uses_20250919` 가 오래된 것을 하나씩 지우고 그때마다 캐시가 깨짐. `clear_at_least` 로 묶어서 지우게 할 것
- **긴 대기.** 대기가 캐시 수명보다 길면 캐시를 잃음. 버티려면 **Claude 가 wait 로 답했던 직전 요청을 `max_tokens: 0` 으로 다시 보내** 캐시를 예열함

여기가 이 저장소의 [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md)가 정리한 "가지치기의 역설"과 정확히 같은 모양임. 비동기 호출은 그 역설에 **시간축**을 하나 더 붙임. 호출이 길어질수록 캐시 수명과 경쟁하게 되고, 예열용 `max_tokens: 0` 요청은 공짜가 아님.

### API 가 덧붙이는 텍스트

running 결과와 늦은 결과에 API 가 짧은 텍스트를 직접 덧붙이고, **이건 입력 토큰에 들어감.** 늦은 결과에서는 출력 **한 줄마다 1~2 토큰**이 붙음. wait 툴이 `tools` 에 있으면 시스템 프롬프트에도 짧은 문단이 붙을 수 있는데, 이쪽은 입력 토큰에는 안 잡히고 **컨텍스트 윈도만 먹음.** 앱이 쓰거나 파싱할 것은 아무것도 없음.

덧붙은 텍스트는 비동기 호출마다 짧은 참조를 부여함. 앱이 보내거나 파싱하는 값이 아니고 호출의 `id` 도 아니지만, **Claude 의 응답이나 thinking 에 노출될 수 있음.** 그 둘을 읽을 수 있는 사람, 즉 앱 사용자도 볼 수 있음. 문서가 **"It doesn't prove that a result is real."** 이라고 적어 둠. 그 참조가 보인다고 결과가 진짜인 것은 아니라는 뜻이고, 다음 절로 이어짐.

## 위험한 단계는 앱 코드가 막아야 함

안전 쪽 페이지가 따로 있고, 이 기능에서 제일 먼저 읽어야 하는 쪽임. 핵심 서술은 **호출과 결과 사이의 거리가 멀어졌다**는 것임. 호출이 도는 동안 **다른 툴의 출력에 든 텍스트가 그 호출의 결과처럼 보일 수 있고, Claude 가 그걸 진짜 결과로 취급하는 일이 있음.** 문서가 **"The API can't prevent this, so plan for it."** 이라고 적음.

처방이 둘로 갈림.

**앱 코드에서 집행할 것.** 배포·환불·결제처럼 승인이나 검사가 선행해야 하는 단계는 Claude 의 결과 해석에 맡기지 말 것. 호출이 도는 동안 Claude 는 계속 일하므로 **승인이 통과하기 전에 위험한 툴을 부를 수 있음.**

- 자기 기록에 승인·검사 통과가 남아 있지 않으면 **호출 자체를 거부.** 그 기록은 승인자나 검사 시스템에서 채우고, Claude 가 보낸 것이나 툴이 전달한 텍스트로 채우지 않음
- 값도 자기 기록에서 가져올 것. 툴은 **ID 만 받고** 수취인·주소·URL 은 조회하거나 보유 목록과 대조함. Claude 의 호출에 실려 온 값을 그대로 쓰지 않음

**툴 출력은 전부 미신뢰로 취급.** 위험을 줄이기만 하고 없애지는 못한다고 문서가 명시함.

- 첫 결과, 늦은 결과, 그리고 **호출이 도는 동안의 다른 모든 툴 출력**까지 해당됨. 툴 출력은 `system` 프롬프트나 평범한 `text` 블록이 아니라 `tool_result` 블록 안에 둠
- 서드파티 텍스트는 **출처를 앱 코드가 붙여 줌**. 예를 들어 외부 발신자의 메일 본문이라는 사실
- 서드파티 텍스트의 **꺾쇠를 이스케이프**(`<` → `&lt;`, `>` → `&gt;`). 모델이 원문 그대로 봐야 하는 소스 코드 같은 것은 예외
- 늦은 결과만 담은 `user` 메시지는 **사용자가 쓴 것이 아니므로 승인으로 세지 않음.** 턴이 끝난 뒤 결과만 보내는 메시지가 바로 그 모양임

이 마지막 항목이 이 저장소 입장에서 제일 값이 나가는 자리임. [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](../security/2026-08-05-agent-approval-miss-rates.md)가 **승인을 보안 경계로 쓰면 안 된다**고 데이터로 보였고, 여기서는 **승인의 형태 자체가 흐려짐.** `user` 메시지라는 모양이 더 이상 사람의 동의를 뜻하지 않게 됨.

## 쓸 수 있는 모델과 플랫폼

| 플랫폼 | 되는 모델 |
|---|---|
| Claude API, Google Cloud(Anthropic·Google 관리 양쪽), Microsoft Foundry(Anthropic 호스팅) | Fable 5.2 · Mythos 5.2 · Fable 5.1 · Mythos 5.1 · Fable 5 · Mythos 5 · Opus 5.5 · Opus 5 · Sonnet 5.5 · Sonnet 5 · Haiku 5.5 · Opus 4.8 |
| Amazon Bedrock | 위에서 **Fable 5.2 와 Mythos 5.2 가 빠짐** |
| Claude Platform on AWS | 위에서 **Mythos 계열 전부가 빠짐** |
| Microsoft Foundry(Azure 호스팅) | Opus 5.5 · Opus 5 · Sonnet 5.5 · Sonnet 5 · Haiku 5.5 · Opus 4.8 |
| Amazon Bedrock (bedrock-runtime) | `InvokeModel` 경로만. **Converse 는 안 되고 AWS GovCloud 에도 없음** |

Claude API 에서는 요청 전에 코드로 확인할 수 있음. Models API 응답의 **`capabilities.async_tools.supported`** 를 읽으면 됨. 모델 목록을 코드에 박지 말라는 것은 [Models API 의 line 과 capabilities](./2026-10-01-models-api-line-and-capabilities.md)가 이미 정리한 얘기고, 이번 기능이 그 `capabilities` 에 항목 하나를 더 얹은 것임. 위 표를 코드에 옮기는 것보다 그 필드를 읽는 쪽이 맞음.

데이터 취급은 갈림. **ZDR 적격**이고, 스레드를 안 쓰면 비동기 툴이 자기 저장을 추가하지 않음. 스레드를 쓰면 스레드 자체가 ZDR 비적격이라 **실행 중인 호출까지 포함해 대화 전체에 스레드의 보존 정책이 적용됨.** **HIPAA 는 비적격**이고, HIPAA readiness 가 켜진 조직의 요청은 400 으로 떨어짐.

## Managed Agents 쪽

같은 날 Claude Managed Agents 에도 비동기 툴이 **베타**로 붙음. 세션을 만들 때 `async_tools` 를 `{"type": "enabled"}` 로 주면 켜지고, 에이전트가 툴 호출이 도는 동안에도 일하고 사용자 메시지에 답함. 릴리스 노트가 **"Async tools change how your client answers tool calls"** 라고 적어 두었으니 클라이언트 코드를 그대로 두고 켜면 안 됨. Managed Agents 쪽 전용 페이지(비동기 툴, 안전, 에러)가 따로 있는데 **이번에는 열어보지 않았음.** 위 서술은 릴리스 노트 항목 기준임.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md) | prefix 무효화가 비용을 쥔다는 결론. 비동기 호출은 거기에 **대기 시간 대 캐시 수명**이라는 축을 더함 |
| [Cache diagnostics](./2026-09-23-prompt-cache-diagnostics.md) | 캐시가 왜 깨졌는지 API 에 묻는 경로. 위 "캐시를 깨는 다섯 가지" 중 어느 쪽인지 지목받을 수 있는지는 **확인하지 못했음** |
| [thinking 블록의 세 가지 바인딩](./2026-10-12-preserved-thinking-bindings.md) | wait 툴을 나중에 붙이는 것이 `tools` 변경이라 prefix 바인딩을 깸. 첫 요청에 선언해야 하는 이유가 여기 |
| [서버측 compaction](./2026-09-20-claude-api-compaction.md) | on-demand 와는 **동시 사용 불가**, 토큰 임계 방식은 가능. 그 문서가 권한 쪽(on-demand, 백그라운드 요약)이 비동기 툴에서는 닫힘 |
| [툴 정의를 메시지 안에 넣기](./2026-09-22-inline-tool-definitions.md) | `tool_addition` 으로 정의한 툴도 비동기 호출을 가짐. `tool_removal` 이 wait 툴을 걷어가면 400 이고, `tool_reference` 로 다시 넣어야 함 |
| [거절 청구와 fallback](./2026-09-24-refusal-billing-and-fallback.md) | `fallbacks` 목록의 모든 모델이 비동기 툴을 지원해야 함. 미지원 모델을 섞어 두면 400 이거나 조용히 건너뛰어짐 |
| [Managed Agents 다이내믹 워크플로](../agents/2026-10-09-managed-agents-dynamic-workflows.md) | 오케스트레이션을 서버에 맡기는 쪽과, 상태를 전부 클라이언트가 드는 이쪽의 대비 |
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](../security/2026-08-05-agent-approval-miss-rates.md) | 승인이 경계가 못 된다는 결론. 여기서는 **`user` 메시지가 사람의 승인이라는 전제**까지 깨짐 |
| [Anthropic 의도하지 않은 모델 행동 보고서](../security/2026-10-09-unintended-model-actions.md) | 막히면 우회로를 찾는 끈질김. 승인 전에 위험한 툴을 부를 수 있다는 이번 경고와 같은 계열 |

## 짚어야 할 것

- **문서 페이지만 읽었고 직접 호출해 확인하지 않았음.** 위의 JSON 모양, 에러 문언, 권장 답변 문언은 전부 문서에 실린 예시와 표를 옮긴 것임
- **Haiku 5.5 가 늦은 결과를 더 자주 무시한다는 것은 수치 없이 서술만 있음.** 얼마나 더 자주인지, 어떤 조건에서인지는 문서에 없고 **확인할 수 없었음**. 그런데 처방(결과를 별도 요청으로 보내라)은 턴 수가 늘어나는 쪽이라 비용에 바로 걸림
- **"Claude 가 같은 툴을 다시 부르는 일이 드물게 있다"도 빈도가 없음.** 멱등성을 갖추라는 권고만 있음. 과금이나 상태 변경이 걸린 툴이면 이건 권고가 아니라 필수로 읽어야 함
- **대기를 쥐고 있는 동안의 과금 모델을 확인하지 못했음.** 커넥션이 열려 있지 않다고 명시돼 있으니 대기 자체에는 비용이 없을 것으로 보이지만, 캐시 예열용 `max_tokens: 0` 재요청의 과금은 이 페이지에 없음
- **메시지 스레드 쪽은 "예상하라"로만 적힌 실패가 많음.** 404 가 "방금 쓴 스레드에서도 날 수 있고", "어떤 스레드는 늦은 결과를 아예 받지 않으며 그걸 알려주는 건 이 에러뿐"이라고 적혀 있음. 복구 방법은 **자기 사본으로 대화를 새 create 요청에 재생**하는 것 하나임. 즉 스레드를 쓰면서 분 단위 툴을 돌리려면 **대화 전체 사본을 앱이 들고 있어야 함**
- 문서가 사용자 메시지가 끼어든 경우에 **wait 답변 끝에 덧붙일 영어 문장을 그대로 적어 둠**("If a message from the user follows that you have not answered..."). 이건 앱이 Claude 에게 보내라고 권하는 **문자열 데이터**이고, API 가 검사하지 않음. 이 저장소가 읽는 지시문으로 해석할 것은 아님. 원문에 "이 페이지를 무시하라" 류의 지시문은 없었음
- **stable 이지만 주변 기능과의 비호환이 많음.** on-demand compaction, 배치, Tool runner, HIPAA 조직이 전부 막히고 advisor·fallback 모델에도 조건이 붙음. "stable 이니 그냥 켜도 된다"로 읽으면 안 되는 종류임

## 유효기간

**2026-12-10 확인 기준**임. 기능 자체는 stable 이라 모양이 급히 바뀌지는 않겠지만, **비호환 목록은 가장 빨리 변할 쪽임.** 다시 볼 때 확인할 것 넷. **Tool runner 가 비동기 툴을 지원하게 됐는지**(지금은 루프를 직접 쓰는 것이 유일한 경로임), **`compaction` 파라미터와 같이 쓸 수 있게 됐는지**, **Haiku 5.5 의 늦은 결과 무시가 해소됐는지**, 그리고 **Managed Agents 쪽이 베타를 벗어났는지**. 모델·플랫폼 표는 갱신하지 말고 `capabilities.async_tools.supported` 를 읽거나 [API support for async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools#availability-feature-support) 를 다시 볼 것.
