---
title: Claude API 추적이 정식이 됨, 같은 쿼리가 다른 숫자를 내게 됨
source: https://platform.claude.com/docs/en/release-notes/api
author: Anthropic
published: 2026-12-16
collected: 2026-12-20
tags: [claude, opentelemetry, observability, llm-cost, compaction, mcp]
---

출처: [API 릴리스 노트](https://platform.claude.com/docs/en/release-notes/api) (2026-12-09 · 12-15 · 12-16 항목) · [OpenTelemetry tracing for the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry) · [Set up OpenTelemetry with the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api) · [Set up OpenTelemetry with the Anthropic SDK](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk) · [OpenTelemetry span reference](https://platform.claude.com/docs/en/api/opentelemetry/spans) (문서 네 건 전부 **2026-12-20 확인**)

## 요약

**2026-12-16 에 OpenTelemetry 내보내기가 베타를 벗어났고 `telemetry-destinations-2026-08-11` 헤더가 더 이상 필요 없음.** [Claude API OpenTelemetry 내보내기](./2026-10-14-claude-api-opentelemetry.md)가 재확인 과제로 적어둔 첫 항목이 이렇게 풀림. 그런데 이 문서를 따로 쓰는 이유는 베타가 끝났다는 것이 아님. **그 두 달 사이에 스팬이 붙는 자리가 늘어서, 10월에 짠 토큰 합산 쿼리가 트래픽이 그대로여도 다른 숫자를 내게 됐음.**

움직인 것이 셋임. 첫째, **compaction 의 모델과 토큰 사용량이 `anthropic.compaction` 스팬에서 그 아래 `anthropic.model_request` 스팬으로 옮겨갔음.** 릴리스 노트가 쿼리를 고치라고 직접 지시함. 둘째, **전에는 스팬이 아예 없던 경로 셋에 스팬이 생겼음**: Message Batch 안의 요청(12-10), OpenAI 호환 엔드포인트 `POST /v1/chat/completions`(12-15), advisor 툴이 자기 모델을 부르는 호출(12-16). 셋째, **`anthropic.model_request` 를 모두 더하라는 것이 공식 합산 규칙**이라 앞의 것들이 합계에 새로 들어옴. 즉 **같은 대시보드가 같은 트래픽에서 전보다 큰 값을 보고하게 됨.**

운영 쪽 함정이 하나 더 붙음. **2026-12-09 부터 Console 의 API 키(Admin API 키 포함)는 목적지를 조회하고 테스트하는 것만 됨.** 자격증명을 자동 교체하던 잡이 있으면 그 요청이 거절되고, 관측 플랫폼 쪽에서 옛 키를 폐기하는 순간 **전달이 조용히 실패하기 시작함.**

## 베타에서 정식으로, 바뀐 필드 이름

마이그레이션 지침이 짧음. 헤더를 떼면 응답 필드 이름이 바뀜.

| 베타 | 헤더 없이 |
|---|---|
| `delivery_health.last_error` | `delivery_health.traces.last_error` |
| `delivery_health.last_success_at` | `delivery_health.traces.last_success_at` |
| `delivery_health.last_error_at` | `delivery_health.traces.last_error_at` |
| 삭제 응답의 `id` | `telemetry_destination_id` |

`delivery_health` 아래에 `traces` 가 한 단계 생긴 모양이고, 나중에 traces 말고 다른 신호가 붙을 자리를 비워 둔 것으로 읽힘. 헤더를 계속 보내는 요청은 **그대로 동작하고 옛 이름을 돌려받음.** 베타 기간에 나온 SDK·CLI 버전도 마찬가지임. 올린 버전에서는 `beta` 네임스페이스의 메서드가 **남아 있되 헤더를 안 보내므로** 새 이름만 돌아옴. 즉 SDK 를 올리는 것만으로 호출 코드를 안 고쳐도 되지만, **응답 파싱은 조용히 깨짐.** 여기가 먼저 볼 자리임.

## 합산 규칙이 다시 쓰였음

[10월 문서](./2026-10-14-claude-api-opentelemetry.md)가 정리한 규칙은 "API 스팬은 `anthropic.messages.create` 아니면 그 자식 `anthropic.model_request` 중 하나만 더하고, compaction 은 따로 더한다"였음. 지금 가이드의 `Counting tokens` 절은 이렇게 적음.

> "To count each token once, sum `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` on only the following spans:
> * **API spans:** `anthropic.model_request`, `anthropic.compaction`, and `anthropic.session.outcome_evaluation`.
> * **SDK spans:** `anthropic.messages.create` with the kind `CLIENT`, but only for requests that have no API spans."

두 군데가 달라졌음.

- **API 쪽 기준이 `anthropic.model_request` 로 통일됐음.** 요청 스팬(`anthropic.messages.create`)을 더하는 선택지가 목록에서 빠짐. 모델 실행 단위로만 세라는 뜻임
- **SDK 쪽 조건이 span kind 에서 "API 스팬이 없는 요청" 으로 바뀌었음.** 10월 문서가 `CLIENT` 와 `SERVER` 로 가르라고 적은 자리인데, 지금은 그 요청에 API 스팬이 있는지로 가름. API 추적을 조직 전체에 켠 상태라면 **SDK 스팬은 합산에서 거의 전부 빠짐**

읽어야 할 것은 규칙 자체가 아니라 **규칙이 바뀌었다는 사실**임. 10월 규칙으로 짠 쿼리는 지금도 에러 없이 돌고 숫자도 그럴듯하게 나옴. 틀린 줄 알려 주는 것이 없음.

## compaction 이 한 칸 아래로 내려갔음

스팬 레퍼런스의 `anthropic.compaction` 절이 지금은 이렇게 적음.

> "The compaction's model and token usage are on its `anthropic.model_request` spans."

그 스팬에 남은 속성은 `error.type` **하나뿐**임. 마이그레이션 절도 같은 말을 함.

> "To migrate queries that read a compaction's model or token usage from `anthropic.compaction` spans, use the `anthropic.model_request` spans under them."

그런데 여기서 1차 문서 둘이 서로 어긋남. 위에 인용한 `Counting tokens` 절은 여전히 **`anthropic.compaction` 을 더하라고 적어 둠.** 속성이 없는 스팬이니 더해도 0 이 더해질 뿐이라 **합계가 틀리지는 않지만**, 그 줄만 읽고 "compaction 은 저 스팬에서 세면 된다"고 이해하면 compaction 토큰이 통째로 빠짐. **어느 쪽이 낡은 줄인지는 확인할 수 없었음.** 운영 판단은 스팬 레퍼런스의 속성표 쪽으로 하는 편이 안전함. 거기가 속성 유무의 단일 출처임.

겹침 걱정은 안 해도 됨. `anthropic.model_request` 절이 "On an API request's span, these attributes are the total for only the model requests **directly under it**" 라고 적어서, compaction 아래의 모델 실행은 요청 스팬 합계에 포함되지 않음.

이 저장소 맥락에서 이것은 같은 자리의 **세 번째** 변주임. [서버측 compaction](./2026-09-20-claude-api-compaction.md)에서 `usage.input_tokens` 가 compaction 몫을 빼고 나왔고, 10월 텔레메트리에서 `gen_ai.usage.*` 가 같은 모양으로 빠졌고, 이번에는 **빠지지는 않는데 다른 스팬으로 옮겨갔음.** compaction 토큰은 켤 때마다 회계에서 한 번씩 길을 잃는 쪽임.

## 스팬이 없던 자리 셋에 스팬이 생겼음

세 항목 다 "전에는 안 보이던 사용량이 이제 보인다"는 성격이라, **합계가 커지는 방향**으로 작용함.

| 날짜 | 새로 덮인 것 | 합산에 끼치는 것 |
|---|---|---|
| 2026-12-10 | **Message Batch 안의 요청.** 처리 시점에 `anthropic.messages.create` 를 냄 | 배치 사용량이 스팬 합계에 들어옴. 전에는 배치 생성 요청 스팬만 있었음 |
| 2026-12-15 | **`POST /v1/chat/completions`.** `anthropic.chat.completions.create` 스팬과 그 아래 `anthropic.model_request` | OpenAI SDK 로 붙인 트래픽이 합계에 들어옴 |
| 2026-12-16 | **advisor 툴의 모델 호출.** 툴 스팬 아래 `anthropic.model_request` 가 붙음 | advisor 몫이 합계에 들어옴 |

배치 쪽에 운영 조건이 둘 붙어 있음. **한 요청이 여러 번 처리될 수 있어서 요청 하나에 스팬이 여럿, 각각 다른 트레이스에 생길 수 있음.** 실패한 시도의 스팬은 뒤에 성공해도 `ERROR` 로 남으므로, **스팬 상태로 배치 성공률을 세면 안 됨.** 결과는 배치 결과 파일이 단일 출처임. 그리고 큰 배치는 스팬을 많이 쏘는데, 목적지가 못 따라가면 **API 가 다른 요청의 스팬보다 배치 스팬을 먼저 버림.** 끄는 방법은 배치 생성 요청에 sampled 플래그를 끈 `traceparent` 를 붙이는 것임.

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00
```

advisor 쪽은 비용 구조에 직접 걸림. 싼 모델이 실행하고 비싼 모델이 조언하는 조합이면 **조언 쪽 토큰이 10월 대시보드에는 아예 없었음.** 지금 같은 쿼리를 돌리면 그게 더해져서 올라감. **모델을 안 바꿨는데 그래프가 꺾이면 먼저 의심할 자리가 이것임.**

## MCP 쪽으로 트레이스가 실제로 이어짐

[MCP 2026-07-28 스펙](../infra/2026-07-28-mcp-stateless-spec.md)의 `_meta` 트레이스 전파가 10월에는 "API 가 보낸다"까지였는데, **2026-12-15 에 API 가 MCP 서버로 보내는 요청과 알림 자체에 스팬이 생겼음.** `initialize`, `tools/list`, `tools/call` 같은 것들이고 kind 는 `CLIENT` 임.

| 속성 | 내용 |
|---|---|
| `mcp.method.name` | MCP 메서드. 예: `tools/list` |
| `mcp.protocol.version` | API 가 그 메시지와 함께 보내는 MCP 버전 |
| `anthropic.mcp.server.name` | 요청·에이전트의 `mcp_servers` 에 적은 서버 이름 |
| `gen_ai.tool.name` | `tools/call` 스팬에만. 툴 이름 |

부모가 갈림. `tools/call` 과 그에 관한 메시지는 **그 툴 사용의 `anthropic.mcp_tool_use` 스팬** 아래로, 나머지는 요청이나 턴 스팬 아래로 붙음. 내 서버가 받는 `traceparent` 는 그 스팬을 가리킴.

여기서 처음 측정 가능해지는 것이 **연결과 툴 목록 조회의 비용**임. 툴 호출이 느린 것과 `initialize`·`tools/list` 가 느린 것은 고치는 자리가 다른데, 10월까지는 둘이 한 덩어리로 보였음. 그리고 **sampled 플래그를 꺼도 API 는 `traceparent` 를 보내고 플래그를 그대로 유지함.** 서버가 자기 스팬을 낼지 말지 판단할 수 있게 하려는 설계이고, 그래서 **내 MCP 서버 코드에 샘플링 분기를 넣을 자리가 생김.**

## 자격증명 교체 잡이 막혔음

2026-12-09 항목이고 내용이 좁은데 결과가 조용함. 문서 문언은 이럼.

> "An API key from the Claude Console, including an Admin API key, can only view and test destinations. A job that uses one to rotate the credentials in a destination's headers is refused. The destination's deliveries then fail once your observability platform revokes the old credentials."

목적지를 **추가·변경·비활성화·삭제**하려면 Console 에서 하거나, `ant` CLI 에 admin 으로 로그인하거나, 서비스 계정의 `org:admin` 토큰을 써야 함. 그리고 트러블슈팅 표가 덧붙임: **`ANTHROPIC_API_KEY` 를 비워 둬야 함.** SDK 와 CLI 가 로그인이나 토큰 대신 그 키를 보내 버려서 요청이 거절됨.

실패 모양을 보면 이게 왜 성가신지가 보임. **교체 잡이 깨지는 시점과 전달이 끊기는 시점이 다름.** 잡은 거절되고, 전달은 관측 플랫폼이 옛 키를 폐기할 때까지 멀쩡히 돌다가 그 뒤에 죽음. 그사이 **목적지는 Healthy 로 보임.** 자동화가 있으면 지금 확인해 둘 자리임.

같은 날짜의 감사 로그 쪽 변경도 하나 있음. Compliance API Activity Feed 의 `platform_telemetry_destination_created`·`platform_telemetry_destination_updated` 활동이 목적지 URL 을 **스킴·호스트·포트까지만** 기록하게 됨(예: `https://collector.example.com`). 그 전에 기록된 활동은 전체 URL 을 그대로 들고 있음. **경로가 지워진 것이라 같은 호스트의 다른 경로로 바뀐 것은 감사 로그만으로 구분이 안 됨.**

## 10월 문서에서 숫자가 움직인 곳

| 항목 | 2026-10-15 | 2026-12-20 |
|---|---|---|
| SDK 지원 언어 | 7 (Python, TypeScript, C#, Go, Java, PHP, Ruby) | **8.** Rust 가 붙음. `cargo add anthropic --features opentelemetry-0_33` |
| 파트너 플랫폼 | 12 | **19** |
| 베타 표시 | 베타. "스팬 스키마가 깨지게 바뀔 수 있다"는 경고 | **정식.** 그 경고 문장이 없음 |
| 목적지 자동 비활성화 조건 | 셋 (3xx 리다이렉트 · 공인 IP 아님 · 24시간 전면 실패) | **둘** (3xx 리다이렉트 · 24시간 전면 실패) |
| 목적지 한도 | 조직당 10 | 10 (그대로). 목적지당 헤더 **20개**, 선택 워크스페이스 **1,000개**가 표에 추가됨 |

**Swift 는 이번에도 없음.** 10월 문서가 "이 저장소 주인에게 Swift 때문에 직접 걸리는 항목" 으로 적어둔 것이고, 두 달 뒤 목록이 늘었는데 늘어난 자리가 Rust 임. iOS 앱이 Claude API 를 직접 부르는 구조에서 SDK 추적을 쓸 길은 **여전히 없고**, API 추적이나 자체 계측뿐임. 자체 계측 쪽에서 붙잡을 것은 `traceparent` 와 `baggage` 헤더 둘이라 분량 자체는 작음. `user.id` 는 baggage 로 보내고 **이메일이 들어 있으면 API 가 버림**이 그대로 유지됨.

자동 비활성화 조건이 셋에서 둘로 줄어든 것은 **문서가 바뀐 것인지 10월 정리가 전달 에러 항목("Invalid address")을 비활성화 조건으로 같이 센 것인지 확인할 수 없었음.** 지금 페이지 기준으로는 공인 IP 가 아닌 주소는 전달 에러로 분류돼 있고 비활성화 목록에는 없음.

## 지금 할 것

10월 문서의 체크리스트에 덧붙는 형태임. 새로 생긴 것만 적음.

1. **응답 파싱부터 고침.** `delivery_health.last_error` 를 읽던 코드를 `delivery_health.traces.last_error` 로. SDK 를 올리면 헤더가 안 나가므로 올리기 전에 고쳐야 함
2. **토큰 합산 쿼리를 `anthropic.model_request` 기준으로 다시 씀.** compaction 몫이 그 아래에 있으므로 별도 분기가 사라짐
3. **합계가 커질 것을 예상하고 기준선을 다시 잡음.** 배치·OpenAI 호환 엔드포인트·advisor 가 새로 들어옴. 그래프의 꺾임을 사고로 읽지 않으려면 **덮인 범위가 바뀐 날짜를 주석으로 남겨 둬야 함**
4. **배치 스팬을 쓸지 정함.** 쓰지 않을 거면 생성 요청에 sampled 꺼진 `traceparent` 를 붙여 애초에 안 받는 편이 나음. 목적지가 밀리면 다른 스팬부터 손해를 봄
5. **목적지 자격증명 교체 경로를 확인함.** Console API 키로 돌던 잡이 있으면 `org:admin` 토큰이나 CLI admin 로그인으로 옮김
6. **과금 숫자는 여전히 Usage and Cost Analytics API 로 맞춤.** 가이드가 직접 그쪽을 가리키고 유출 키 추적은 `api_key_id` 로 묶으라고 적음. [Usage and Cost Analytics API](./2026-10-29-usage-cost-analytics-api.md)가 그 경로임

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude API OpenTelemetry 내보내기](./2026-10-14-claude-api-opentelemetry.md) | 이 문서가 갱신하는 대상. 재확인 과제 둘 중 베타는 풀렸고 Swift 는 안 풀렸음. 합산 규칙과 compaction 위치는 그 문서 기준이 낡았음 |
| [서버측 compaction](./2026-09-20-claude-api-compaction.md) | compaction 토큰이 회계에서 길을 잃는 세 번째 자리 |
| [Usage and Cost Analytics API](./2026-10-29-usage-cost-analytics-api.md) | 과금 숫자의 단일 출처. 스팬이 못 세는 요청을 그쪽이 셈 |
| [MCP 2026-07-28 스펙](../infra/2026-07-28-mcp-stateless-spec.md) | `_meta` 트레이스 전파가 관측 가능한 스팬으로 실체화된 지점 |
| [대규모 AI 코딩 비용 관리](./2026-08-07-managing-ai-coding-costs.md) | 레버 3 의 가시성 대시보드. 덮인 범위가 바뀌면 기준선도 바뀐다는 것 |
| [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md) | 캐시 쓰기 속성 넷은 그대로. 5분·1시간 분리도 유지됨 |

## 짚어야 할 것

- **1차 문서 둘이 compaction 스팬에 대해 어긋남.** 합산 가이드는 더하라고 적고 스팬 레퍼런스는 속성이 없다고 적음. 어느 쪽이 낡았는지 **확인할 수 없었음**
- **합계가 커진다는 것은 세 릴리스 노트 항목에서 읽은 추론임.** 실제로 쿼리를 돌려 전후를 비교하지 않았음. 확인한 것은 "전에 없던 경로에 스팬이 생겼다"와 "합산 규칙이 `anthropic.model_request` 를 전부 더하라고 적는다"까지임
- **advisor 툴 자체는 이 문서의 범위가 아님.** 확인한 것은 그 호출에 `anthropic.model_request` 스팬이 붙었다는 릴리스 노트 한 줄과 스팬 레퍼런스의 부모 목록까지임. 조합 제한과 과금은 다루지 않았음
- **Terraform 으로도 목적지를 만들 수 있게 됐음**(`anthropic_beta_telemetry_destination`, 헤더는 `headers_wo` + `headers_wo_version`). 다만 2026-12-15 에 provider 가 파괴 변경을 냈고 문자열로 두면 `terraform plan` 이 멈춘다고 릴리스 노트가 적음. **이 경로는 직접 써 보지 않았음**
- **OpenTelemetry 지표(metrics) 쪽은 이 문서에 없음.** 다루는 것은 트레이스와 스팬까지임. Claude Code·Agent SDK·Cowork 모니터링도 여전히 별도 문서로 갈림
- **목적지가 전달을 어떻게 재시도하는지는 횟수가 숫자로 안 적혀 있음.** "a limited number of times" 까지임. 타임아웃·연결·TLS·DNS 실패와 `408`·`429`·`5xx` 만 재시도하고 그 밖은 안 함

## 유효기간

**2026-12-20 확인 기준이고 정식 전환은 2026-12-16 항목임.** 스팬 이름과 속성은 정식이 됐으니 베타 때만큼 흔들리지는 않지만, **덮이는 범위는 계속 늘어나는 쪽**임. 두 달 사이에 셋이 늘었고 그때마다 합계가 바뀜. 다시 볼 때 확인할 것 셋. **`Counting tokens` 절에서 `anthropic.compaction` 이 빠졌는지**(위의 어긋남이 정리되는 지점), **SDK 언어 목록에 Swift 가 들어왔는지**, 그리고 **스팬이 덮는 경로가 또 늘었는지.** 셋째는 [API 릴리스 노트](https://platform.claude.com/docs/en/release-notes/api)에서 tracing 항목만 훑으면 잡히고, 늘었다면 그 날짜를 대시보드 기준선 주석에 추가해야 함. 파트너 플랫폼 수와 한도 표는 갱신하지 말고 [설정 문서](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api)의 Limits 표에서 새로 받을 것.
