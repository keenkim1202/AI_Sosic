---
title: schema_enforcement_failed, 스키마 보장이 stop reason 하나에 달리게 됨
source: https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting
author: Anthropic
published: 2026-12-21
collected: 2026-12-26
tags: [claude, anthropic, agent-tooling, swift, ios, guardrail, migration]
---

출처: [Troubleshooting structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting) · [Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons) · [Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use) · [Tool runner (SDK)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner) · [API release notes](https://platform.claude.com/docs/en/release-notes/api) (2026-12-26 확인). 프론트매터의 `published` 는 이 stop reason 이 올라온 릴리스 노트 항목 날짜임. 문서 페이지 자체에는 발행일이 없음

## 요약

Claude 5.5 이후 모델에서 structured outputs 나 strict tool use 응답이 스키마를 지키지 못하면 **`stop_reason: "schema_enforcement_failed"`** 로 끝남. 2026-12-21 릴리스 노트가 새 stop reason 으로 공지했고, 문서화된 stop reason 은 이걸로 **아홉 개**가 됐음. 핵심은 새 값 자체가 아니라 그 값이 드러낸 사실임. **스키마 준수는 처음부터 `stop_reason` 조건부였고**, 이전 모델에서는 안 맞는 출력이 조용히 왔을 뿐임. 문서가 규칙을 한 줄로 못박음. **JSON 은 `stop_reason` 이 `end_turn` 일 때만, strict tool 의 `input` 은 `tool_use` 일 때만 파싱할 것.**

실무에서 비싼 쪽은 응답의 모양임. **HTTP 200 이고 `stop_details` 는 `null`, `content` 는 비었거나 JSON 이 잘려 있고, 그래도 청구됨.** 즉 [거절 청구와 fallback](2026-09-24-refusal-billing-and-fallback.md)에서 정리한 함정이 그대로 한 번 더 반복됨. 에러율 계기판에 한 줄도 안 잡히는데 돈은 나감. 그리고 strict tool use 쪽에는 더 조용한 경로가 하나 더 있음. **스키마에 안 맞는 툴 호출은 그 뒤 호출들과 함께 그냥 빠진 채로, 에러 없이 돌아올 수 있음.**

## 응답의 모양

문서가 "이건 에러가 아니다"를 먼저 적어 둠. 아래 `플랫폼·기능별로 결과가 달라짐` 절에 적은 경우만 예외임.

- **HTTP 200** 에 `stop_reason: "schema_enforcement_failed"`. **`stop_details` 는 `null`** (python `None`, ruby `nil`, java `Optional.empty()`). 거절과 달리 분기에 쓸 부가 정보가 없음
- 스트리밍에서는 **`message_delta` 이벤트**가 이 stop reason 을 실어 옴
- **`content` 가 비어 있을 수 있고**, JSON 은 잘렸거나 아예 없을 수 있음
- **청구됨**
- strict tool 호출 중 안 맞는 것은 **빠지고, 그 뒤 호출들도 같이 빠짐.** 앞선 호출들은 남아 있을 수 있음. 스트리밍에서는 그 블록이 **열린 채로 끝날 수 있음**

마지막 항목이 제일 위험함. 응답에 `tool_use` 블록이 몇 개 들어 있으면 코드는 보통 그걸 다 믿고 실행함. 문서 지시는 반대임. **응답을 통째로 버리고, 들어 있는 툴 호출은 하나도 실행하지 말고, 대화 히스토리에도 남기지 말 것.**

## 복구 절차

문서가 네 단계로 적어 뒀고, 2단계에 돈이 걸려 있음.

1. 응답을 버림. 툴 호출을 실행하지 않고 히스토리에서도 뺌
2. **서버 툴은 이미 돌았을 수 있고, 재시도하면 또 돎.** 그래도 요청 자체는 유효하므로 내 코드에서 다시 보냄. 메시지 스레드를 쓰고 있으면 continue 가 아니라 **새 create 요청**으로 보냄
3. 또 실패하면 프롬프트와 스키마가 같은 키·같은 값을 요구하고 있는지 확인
4. 그래도 맞으면 **버리지 말고 로그를 남기거나 사람에게 넘길 것.** 입력에 스키마가 required 로 잡은 값이 아예 없거나, 스키마로 표현할 수 없는 케이스면 다시 보내도 안 됨

4단계가 이 문서에서 제일 쓸모 있는 판단임. 이 stop reason 을 **일시적 오류로 보고 무한 재시도 루프에 넣으면 안 됨.** 재시도마다 청구되고, 서버 툴이 끼어 있으면 그것도 다시 청구됨. 그런데 원인은 스키마와 입력의 구조적 불일치일 수 있어서 횟수로는 해결되지 않음.

## 플랫폼·기능별로 결과가 달라짐

같은 사건인데 경로마다 받는 모양이 다섯으로 갈림. 같은 코드를 두 경로에 태우고 있으면 둘 다 처리해야 함.

| 경로 | 받는 것 |
|---|---|
| Claude API | 200 + `stop_reason: "schema_enforcement_failed"` |
| Amazon Bedrock | **400 에러.** 스트리밍이면 에러로 끝남. JSON 출력의 400 메시지는 "the response could not be completed to match the schema". 스트림 쪽 에러는 **이유를 안 알려줄 수 있음** |
| 메시지 스레드 | 응답이 스레드에 **남아 있을 수 있음.** 그걸 빼고 새 스레드를 시작해야 함. strict tool 호출을 일부 이미 보낸 스트림은 `error` 이벤트로 끝남 |
| Message Batches | 결과 타입이 **`succeeded`** 임 |
| OpenAI SDK 호환 엔드포인트 | `finish_reason` 이 **`length`**. 토큰 한도에 걸린 것과 구분되지 않음 |

Batches 와 OpenAI 호환 두 줄이 특히 나쁨. 배치 결과를 `succeeded` 기준으로 걸러서 파이프라인에 넣는 코드는 **실패를 성공으로 세고**, OpenAI SDK 로 붙여 둔 코드는 **스키마 미준수를 `max_tokens` 문제로 오진해서 `max_tokens` 를 올리는 엉뚱한 대응을 하게 됨.**

메시지 스레드 쪽 규칙도 명시적임. 스레드를 **이어 가면 안 되고**, API 가 그 응답을 이미 저장했더라도 마찬가지임. 새 스레드를 만들되 그 응답을 빼고 내 마지막 메시지로 끝나게 함. SDK 스레드 헬퍼는 그 응답을 들고 있을 수 있어서, params 가 그 `assistant` 메시지로 끝나면 `messages` 에서 직접 떼라고 적음. strict tool 이나 JSON 출력 포맷을 쓰는 요청에서 **스트림이 끊긴 뒤에도 같은 처리를 하라**는 지시가 붙어 있음.

## strict tool use 쪽이 더 조용함

`strict: true` 페이지는 여전히 "stop reason 이 `tool_use` 일 때 `input` 은 `input_schema` 를 엄격히 따르고 `name` 은 항상 유효함"을 보장으로 적어 둠. 그 보장의 **전제 절이 전부**라는 게 이번에 또렷해졌음.

> "A strict tool call might not match its schema or might name a client tool that isn't in the request. On models later than Claude 5.5, the response can then hold fewer tool calls than you expect, with no error. In rare cases, it stops with `schema_enforcement_failed`."

즉 **흔한 쪽은 stop reason 이 아니라 "호출이 조용히 줄어드는 것"임.** 에이전트 루프가 "모델이 이번 턴에는 툴을 덜 불렀다"로 읽고 그냥 넘어가면 아무 신호도 안 남음. 파급 효과도 같은 절에 적혀 있음.

- 응답이 돌려주지 않은 thinking 도 **출력 토큰 한도에 계산될 수 있고**, 그 응답에는 thinking 블록이 더 안 들어올 수 있음
- **토큰 임계 compaction 과 tool result clearing 이 다음 요청 전까지 다시 안 돌 수 있음.** 컨텍스트 관리를 서버에 맡겨 둔 루프라면 이 턴에 정리가 통째로 건너뛰어짐
- Inference hooks 가 거는 요청에서는 **서버 툴이나 MCP 툴을 실행하는 대신** 이 stop reason 으로 멈출 수 있음

스트리밍 쪽 규칙은 더 빡빡함. 끝나지 않은 호출의 블록은 **`content_block_stop` 이벤트를 못 받고 열린 채로 남으며, 그 뒤에 블록이 따라오지 않음.** 그 열린 블록을 다음 요청에 돌려보내면 안 됨. 그리고 문서가 경고 박스로 못을 박음.

> "Run the tool calls in a response only if the stream ends with `message_stop` and the stop reason is `tool_use`. After any other stop or an `error` event, the last call might be incomplete, and even a closed block isn't safe to run."

**닫힌 블록도 안전하지 않다**는 문장이 핵심임. 블록 단위로 툴을 실행하는 스트리밍 구현은 전부 이 조건을 못 지킴. 툴 실행을 `message_stop` 뒤로 미루거나, 미룰 수 없으면 되돌릴 수 있는 툴로만 제한해야 함.

## SDK 헬퍼가 가리는 것

이 stop reason 에서 **SDK 는 재시도하지 않음.** Python 과 TypeScript 헬퍼의 동작이 따로 적혀 있는데, 공통점은 **stop reason 이 예외 메시지에 안 나온다**는 것임.

- `client.messages.parse()` 는 JSON 이 잘렸으면 **`pydantic.ValidationError`** (TypeScript 는 `AnthropicError`) 를 던짐. 출력 포맷을 지정한 스트림 헬퍼도 같음. **에러가 stop reason 을 알려주지 않음.** 잡아서 처리하거나, `client.messages.create()` 로 받아 파싱 전에 stop reason 을 직접 볼 것
- `content` 에 `text` 블록이 없으면 **`parsed_output` 이 `null`** 임. 읽기 전에 stop reason 확인
- 스트림 헬퍼의 최종 메시지가 **`input` 이 불완전한 `tool_use` 블록으로 끝날 수 있음**
- 툴 러너는 남은 호출을 실행하지 않음. 출력 포맷을 쓰면 `parse()` 와 같은 에러를 던질 수 있음. 그리고 **이 stop reason 에서 루프를 빠져나감. 단 그 턴의 메시지를 내 코드가 바꾸면 그렇지 않음.** 재시도하려면 그 턴을 뺀 새 러너를 시작하라고 적음

정리하면 **헬퍼를 쓰는 코드에서는 이 실패가 `ValidationError` 로 위장해서 옴.** 그 예외를 "모델이 가끔 이상한 JSON 을 준다" 정도로 처리하고 재시도를 걸어 두면, 위의 4단계 판단(다시 보내도 소용없는 경우)에 영원히 도달하지 못함.

## 일부러 재현하는 법

문서가 테스트용 스키마를 직접 줌. 객체마다 또 객체를 required 로 요구해서 **어떤 JSON 도 맞을 수 없는** 형태임.

```json
{
  "type": "object",
  "properties": {
    "next": { "$ref": "#" }
  },
  "required": ["next"],
  "additionalProperties": false
}
```

조건이 셋 붙음. [raw JSON schema](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/raw-json-schema) 로 짧은 프롬프트와 함께 보낼 것, **`max_tokens` 를 최소 1,024** 로 둘 것(아니면 그 한도에 먼저 걸림), 그리고 재귀 스키마는 원래 지원 대상이 아니니 **이 테스트 말고는 쓰지 말 것.** 재현 범위도 한정적임. 스트리밍 여부와 무관하게 `content` 에는 thinking 만 들어 있거나 비어 있어서, **잘린 JSON 과 strict tool 호출 경로는 이걸로 테스트되지 않음.** 그리고 이 테스트 요청도 똑같이 청구됨.

핸들링 테스트가 가능하다는 것 자체가 값어치임. 거절과 달리 이건 **CI 에서 재현 가능한 실패**라서, 파서 분기에 회귀 테스트를 붙일 수 있음.

## 앱에 붙일 때 실제로 걸리는 것

iOS 앱이 자체 백엔드를 거쳐 Claude 를 부르는 구성을 전제로, 코드로 옮겨야 하는 것만 모으면 이럼.

- **성공 파서 안에서 `stop_reason` 을 봐야 함.** Claude API 경로에서는 200 이라 `URLSession` 의 에러 분기에 안 걸림. 그런데 **Bedrock 경로에서는 400 이라 에러 분기로 감.** 두 경로를 다 쓰면 같은 사건이 서로 다른 분기로 들어오니, 처리 로직을 한 곳에 모으고 양쪽에서 부를 것
- **모델을 올리기 전에 분기를 먼저 넣을 것.** 릴리스 노트가 그 순서를 명시함. "Before you switch models, handle this stop reason in your code, update your SDK." 5.5 이하에서 5.5 초과로 올리면 **없던 stop reason 이 생기는 것이므로**, `switch stopReason` 에 `default` 가 없는 Swift 코드는 컴파일 단계에서, 있으면 런타임에서 걸림
- **빈 `content` 를 성공으로 읽지 말 것.** `content` 가 빈 배열이면서 200 인 응답은 이제 거절과 이 stop reason 둘이고, 둘 다 청구됨. `content.isEmpty` 를 "할 말이 없었음"으로 처리하면 둘 다 조용히 삼킴
- **스트리밍 UI 는 이미 그린 것을 치워야 함.** JSON 을 점진적으로 보여주는 화면이면 `message_delta` 의 stop reason 을 받은 시점에 **지금까지 그린 내용이 전부 무효**임. 열린 `tool_use` 블록은 다음 요청에 돌려보내지 않음
- **배치로 돌리는 백그라운드 작업이 제일 위험함.** 결과 타입이 `succeeded` 라서, 배치 결과를 그대로 DB 에 쓰는 코드는 스키마를 안 지킨 응답을 정상 레코드로 저장함. 배치 결과도 항목마다 `stop_reason` 을 봐야 함
- **온디바이스 쪽에는 이 문제가 없음.** Foundation Models 의 `@Generable` 은 디코딩 단계에서 타입이 보장되므로, [Claude for Foundation Models](../agents/2026-10-25-claude-for-foundation-models.md) 처럼 `model:` 만 갈아 Claude 로 보내는 구성이면 **같은 Swift 코드가 갑자기 이 실패를 만나게 됨.** 온디바이스에서는 안 나던 분기임

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [거절 청구와 fallback](2026-09-24-refusal-billing-and-fallback.md) | 200 + 빈 `content` + 청구됨 이라는 같은 모양. 다만 거절은 `stop_details` 에 `category` 를 주는데 이쪽은 `null` 이라 분기에 쓸 정보가 더 없음 |
| [Claude Haiku 5.5](../models/2026-10-07-claude-haiku-5-5.md) | `temperature: 0` 과 assistant prefill 이 막힌 뒤 "JSON 을 안정적으로 받아내려면 structured outputs 로 갈 수밖에 없다"고 정리했는데, 그 이주처의 실패 모드가 이 문서임 |
| [Claude Opus 5.5](../models/2026-09-22-claude-opus-5-5.md) | 강제 툴 호출(`tool_choice`)이 제거되면서 제시된 대안이 `auto` + strict tool use 와 structured outputs 둘이었음. 그 둘이 공유하는 실패 경로임 |
| [Models API 의 모델 라인과 capabilities](2026-10-01-models-api-line-and-capabilities.md) | `structured_outputs` capability 플래그. 플래그가 켜져 있다는 것이 스키마 준수를 뜻하지 않는다는 것을 이 문서가 보탬 |
| [서버측 compaction](2026-09-20-claude-api-compaction.md) | 토큰 임계 compaction 이 이 stop reason 이 난 턴에서는 다음 요청까지 안 돌 수 있음 |
| [thinking 블록의 세 가지 바인딩](2026-10-12-preserved-thinking-bindings.md) | thinking 블록을 다음 턴에 어떻게 돌려보내는가. 이 stop reason 이 난 응답은 thinking 블록이 더 안 들어올 수 있고 응답 전체를 히스토리에서 빼야 함 |

## 짚어야 할 것

- **"rare" 의 크기를 알 수 없음.** 문서는 `In rare cases` 라고만 적고 빈도를 주지 않음. 어느 정도 물량에서 이 분기가 실제로 불리는지는 **원문에서 확인할 수 없었음**
- **"models later than Claude 5.5" 가 모델 목록으로 주어지지 않음.** 문서는 이 표현만 쓰고 해당 모델을 열거하지 않음. structured outputs 와 strict tool use 의 지원 모델 목록에는 5.5 이하(`claude-opus-4-5-20251101` 까지)도 들어 있으므로, **지원 목록과 이 stop reason 이 나오는 목록은 다름.** 어느 모델이 경계 위인지는 `handling-stop-reasons` 의 해당 절을 직접 봐야 한다고 문서가 넘김
- **5.5 이하에서 무슨 일이 일어나는지는 바뀐 게 없음.** 이번 변경은 실패를 줄인 게 아니라 **보고 경로를 만든 것**임. 이전 모델에서는 같은 불일치가 신호 없이 왔고, 그쪽은 [Structured outputs on Claude 5.5 and earlier](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models) 로 따로 갈라져 있음. 그래서 "5.6 으로 올리니 실패가 늘었다"는 관측은 **실제로는 전에도 있던 실패가 처음 보이는 것**일 수 있음
- **Bedrock 지원 서술이 기존 문서와 어긋남.** 이 페이지의 지원 플랫폼 메타데이터는 Amazon Bedrock 을 `stable` 로 적고, "Where the result differs" 도 Bedrock 이 400 을 준다고 적음. 그런데 이 저장소의 [Claude Haiku 5.5](../models/2026-10-07-claude-haiku-5-5.md) 문서는 가이드를 근거로 "Bedrock 은 structured outputs 가 없어서 툴로 대신하라"고 적어 뒀음. **어느 시점에 무엇이 바뀐 것인지 이번에 확인하지 못했음.** 둘 중 하나를 고치기 전에 Bedrock 쪽 문서를 직접 대조해야 함
- **ZDR 조건에 캐시가 걸려 있음.** 페이지 메타데이터가 structured outputs 와 strict tool use 를 ZDR `qualified` 로 적으면서, 프롬프트와 출력은 저장되지 않지만 **JSON 스키마는 마지막 사용 시점부터 최대 24시간 캐시된다**고 적음. 스키마에 내부 필드명이나 도메인 용어가 그대로 들어가는 앱이면 이 한 줄을 봐야 함
- **`stop_details` 가 `null` 이라 원인 분류가 불가능함.** 스키마가 표현 못 하는 케이스인지, 입력에 값이 없는 것인지, 그냥 한 번 어긋난 것인지를 응답만으로는 못 가름. 문서의 3~4단계가 전부 **사람이 보는 쪽으로 미루는 처방**인 것이 그래서임
- 같은 릴리스 노트 날짜의 다른 항목(모델 릴리스, thinking titles, Claude Academy 관련)은 이 문서 범위 밖이고 확인하지 않았음

## 유효기간

**2026-12-26 확인 기준**임. stop reason 값과 응답 모양은 `stable` 로 표시된 기능의 본문에 박힌 값이라 쉽게 안 바뀌지만, **플랫폼별로 결과가 갈리는 표가 가장 빨리 움직일 자리**임. 다시 볼 때 확인할 것 셋. **Bedrock 이 400 대신 200 + stop reason 으로 정렬됐는지**(지금은 이것 때문에 경로마다 분기가 둘임), **OpenAI 호환 엔드포인트의 `finish_reason` 이 `length` 말고 구분 가능한 값을 갖게 됐는지**, 그리고 **"models later than Claude 5.5" 가 실제 모델 목록으로 바뀌었는지**. 셋 다 이 문서가 미해결로 남긴 항목이고, 앞의 둘은 [API 릴리스 노트](https://platform.claude.com/docs/en/release-notes/api)에서 먼저 잡힘.
