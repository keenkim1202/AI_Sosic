---
title: Resumable Messages, 모델이 멈춘 자리는 이어받지만 끊긴 연결은 못 살림
source: https://platform.claude.com/docs/en/build-with-claude/resumption
author: Anthropic
published: 2026-12-22
collected: 2026-12-23
tags: [claude, llm-cost, prompt-caching, context-window, thinking, ios, swift]
---

출처: [Resumable Messages](https://platform.claude.com/docs/en/build-with-claude/resumption) · [API 릴리스 노트 2026-12-22](https://platform.claude.com/docs/en/release-notes/api) · [requests and limits](https://platform.claude.com/docs/en/build-with-claude/resumption-requests) · [responses and streams](https://platform.claude.com/docs/en/build-with-claude/resumption-responses) · [pricing](https://platform.claude.com/docs/en/build-with-claude/resumption-pricing) · [troubleshooting](https://platform.claude.com/docs/en/build-with-claude/resumption-troubleshooting) · [with other features](https://platform.claude.com/docs/en/build-with-claude/resumption-special-cases) (전부 2026-12-23 확인)

## 요약

**2026-12-22**에 Resumable Messages 가 베타로 나왔음. 베타 헤더는 **`resumption-2026-10-08`**. 응답이 **`max_tokens`**, **서버 타임아웃**, **`pause_turn`** 으로 멈추면 `stop_details.resumption` 에 **재개 토큰**이 실리고, 완성된 블록들과 그 토큰을 같이 보내면 **같은 어시스턴트 턴을 여러 요청에 걸쳐 이어쓸 수 있음.** 중간에 끊긴 블록은 서버가 다시 재생해 주므로 **클라이언트가 블록 두 조각을 이어붙일 일이 없음.** 여기서 가장 먼저 오해하게 되는 지점이 하나 있는데, **토큰은 응답이 끝날 때만 도착하므로 연결이 끊어진 요청은 이 기능으로 되살릴 수 없음.** 즉 이것은 모바일 네트워크 복구 장치가 아니라 **모델측 한도(출력 길이, 60분 서버 타임아웃)를 넘기는 장치**임. 대가는 비용임. **턴의 모든 요청이 각각 과금되고, 앞선 출력은 이어받는 요청에서 입력으로 다시 청구됨.**

## 이게 푸는 문제와 안 푸는 문제

원문이 적은 용도는 셋임. **한 요청이 허용하는 것보다 출력이 더 필요할 때**, **한 요청이 허용하는 것보다 시간이 더 필요할 때**, 그리고 **긴 응답이 문장 중간이나 툴 호출 중간에서 끊길 때**.

여기에 안 들어가는 것이 앱 개발자가 제일 먼저 기대할 법한 항목임. 트러블슈팅 문서가 못을 박아 뒀음. **"토큰은 응답 끝에서만 오기 때문에, 턴의 첫 요청은 연결이 끊기면 재개할 수 없다."** 끊긴 스트림은 이 기능이 아니라 [Streaming messages 의 Error recovery](https://platform.claude.com/docs/en/build-with-claude/streaming#error-recovery) 쪽 문제로 남음. 지하철에서 앱이 스트림을 놓치는 시나리오는 **여전히 처음부터 다시 받아야 함.**

그리고 **짧은 응답에는 토큰이 아예 안 붙을 수 있음.** 원문이 "Resumable Messages are intended for long responses"라고 범위를 좁혀 뒀음. 즉 "모든 응답에 켜 두고 안전망으로 쓰는" 설계는 성립하지 않음.

지원 범위는 **Claude Opus 4.8 과 Claude 5 이후 모델**임. 그 이전 모델도 요청 자체는 받지만 **서버 툴 호출이나 결과 직후에만 멈출 수 있음.** 즉 불완전한 블록을 이어쓰지 못함.

## 멈춘 응답의 모양

비스트리밍 응답 기준으로 필드가 셋임.

| 필드 | 담는 것 |
|---|---|
| `content` | **완성된 블록만.** 완성된 블록이 없으면 빈 배열임 |
| `incomplete_content` | 끊긴 블록을 처음부터 보여주는 정보용 목록. 타입은 `incomplete_text`, `incomplete_thinking`, `incomplete_tool_use` 처럼 `incomplete_` 접두사임. **`messages` 에 돌려보내면 안 됨** |
| `stop_details.resumption` | `{"type": "available", "token": "..."}`. 다른 타입은 `unavailable` 과, 거절일 때의 `available_on_other_model` |

`redacted_thinking` 안에서 멈추면 대응하는 `incomplete_` 타입이 없어서 `incomplete_content` 가 빈 채로 옴. 그리고 원문이 **새 타입이 추가될 수 있으니 `available` 인지를 검사하라**고 적음. 타입 열거를 switch 로 전부 받는 코드는 다음 릴리스에서 깨질 자리임.

이어받는 절차는 세 단계임.

1. 응답의 `content` 를 `messages` 끝의 **`assistant` 메시지 하나**에 붙임. **턴 전체가 같은 메시지 하나를 씀.** 완성된 블록이 없으면 `messages` 를 그대로 둠
2. `resumption.token` 에 그 응답의 토큰을 넣음. `container` 가 있었으면 **최신 컨테이너 ID 도** 같이 보냄
3. 나머지는 그대로 둔 채 다시 보냄

완성된 `tool_use` 블록은 **`tool_result` 없이** 돌려보냄. 이건 거절 후 이어쓰기에서 `tool_result` 짝이 없는 `tool_use` 를 **빼야** 하는 [거절 청구와 fallback](./2026-09-24-refusal-billing-and-fallback.md) 쪽 규칙과 **정반대**라, 두 경로를 같은 함수로 만들면 400 을 맞게 됨.

## 바꿀 수 있는 필드가 극히 좁음

이어받는 요청이 바꿔도 되는 것은 아래뿐임. 나머지는 베타 헤더, 유저 프로파일, 완성된 블록까지 **전부 동일해야 함.**

| 바꿔도 되는 것 | 비고 |
|---|---|
| `max_tokens`, `stream`, `server_timeout_minutes`, `service_tier`, `thread` | `max_tokens` 가 너무 작으면 거부됨 |
| `cache_control` | 스레드 continue 요청의 최상위 값은 예외 |
| `thinking.block_binding` | 블록 구성이 바뀌면 `max_tokens`·타임아웃 토큰은 거부됨 |
| `mcp_servers` 의 인증 토큰 | 만료 갱신용 |

여기에 조용한 함정이 하나 있음. **`tools` 와 `output_config` 의 JSON 키 순서까지 같아야 함.** 원문이 이유까지 적어 뒀음. **일부 JSON 라이브러리와 데이터베이스가 키를 재정렬하고, 그러면 요청이 `resumption_request_changed` 로 떨어짐.** 툴 정의를 딕셔너리나 DB 에 보관했다가 다시 직렬화해 보내는 구조면 이게 바로 걸림. 이 저장소가 [인라인 툴 정의](./2026-09-22-inline-tool-definitions.md)에서 정리한 "툴 목록을 결정적 순서로 고정하라"는 요구가, 캐시 적중률 문제에서 **요청 성립 여부 문제로 올라간 것**임.

## 토큰의 수명·범위·크기

- **수명: 응답 뒤 24시간.** 거절에서 나오는 `available_on_other_model` 토큰은 **5분**임
- **범위: 토큰을 받은 조직과 워크스페이스만** 씀. Bedrock 은 AWS 계정, Google 운영 Google Cloud 는 GCP 프로젝트가 그 자리를 대신함. `available_on_other_model` 은 플랫폼에도 묶임
- **크기: 끊긴 블록이 커질수록 토큰도 커지고, 요청 크기 상한에 같이 셈.** 원문이 **"크기 제한이 있는 컬럼이나 헤더에 저장하지 말 것"**을 명시함

마지막 항목이 저장 설계에 직접 들어옴. 재개 토큰을 DB 컬럼(`VARCHAR(n)`)이나 헤더에 넣어 두는 흔한 선택이 **길이로 깨질 수 있음.** 그리고 토큰이 [요청 크기 상한](./2026-10-28-request-size-and-image-limits.md)에 같이 센다는 것은, 이미지가 섞인 긴 턴에서 **이어받는 요청이 상한에 더 빨리 닿는다**는 뜻임. 실제로 원문은 **이어받는 요청이 요청 크기 상한이나 컨텍스트 창에 안 들어갈 응답에는 토큰을 주지 않는다**고 적음.

5분이라는 숫자는 이 저장소에 이미 한 번 나왔음. [거절 청구와 fallback](./2026-09-24-refusal-billing-and-fallback.md)의 `fallback_credit_token` 도 5분 창임. 둘은 서로 다른 토큰이지만 **모델을 갈아타는 순간에 걸리는 창이 같은 길이**라는 것은 기억해 둘 값어치가 있음.

## 서버 타임아웃 60분, 그리고 클라우드별 예외

서버 타임아웃은 **API 가 한 요청에 들이는 시간이고 기본 60분**임. 줄이려면 베타 헤더와 함께 최상위 `server_timeout_minutes` 를 **15에서 60 사이 정수**로 보냄.

Resumable Messages 가 켜져 있으면 타임아웃이 **200 응답에 `stop_reason: "server_timeout"`** 으로 떨어짐. 에러가 아님. `timeout_error` 가 되는 것은 **새 출력이 없거나 API 가 깨끗하게 멈추지 못할 때뿐**임. 그리고 원문이 **설정값보다 일찍 멈출 수도 있다**고 적어 뒀으므로, 타임아웃 값을 근거로 과금 상한을 계산하면 안 됨.

클라이언트 쪽 주의도 하나 적혀 있음. **요청 전체에 타임아웃을 거는 클라이언트라면 그 값을 서버 타임아웃 이상으로 올려야 함.** `URLSession` 의 `timeoutIntervalForRequest` 기본값(60초)으로 60분짜리 요청을 기다릴 수 없다는 뜻인데, 이 환산은 원문에 없는 iOS 쪽 적용임.

클라우드 플랫폼마다 규칙이 또 다름.

| 플랫폼 | 규칙 |
|---|---|
| Google Cloud (Anthropic 운영) | 요청이 **30분에 끝날 수 있고 그때는 토큰이 없음.** `server_timeout_minutes` 를 **15에서 29** 로 둬야 턴이 먼저 멈춤 |
| Google Cloud (Google 운영) | 첫 요청과 모든 이어받는 요청을 **스트리밍으로** 보내야 함. 그리고 요청 본문에서 **`resumption` 을 `messages` 뒤에** 둬야 함. 안 그러면 **프롬프트 캐시를 놓쳐 비용이 늘어남** |
| Amazon Bedrock | `bedrock-runtime` 은 **InvokeModel 만** 되고 Converse 는 안 됨. **AWS GovCloud 에는 없음** |
| 배치 작업 | Bedrock 배치 추론과 Google Cloud 배치 예측은 **토큰을 받지도 보내지도 못함** |

두 번째 줄이 특히 이상한 종류임. **JSON 키 순서가 캐시 적중에 영향을 준다**는 서술이고, 위의 키 순서 함정과 같은 뿌리로 보임. 원문은 사실만 적고 이유를 설명하지 않음.

## 토큰이 안 나오는 경우

`max_tokens`·`server_timeout`·`pause_turn` 인데 `stop_details.resumption` 이 `unavailable` 이면 그 요청은 **서버 툴 호출이나 결과 직후에만 멈출 수 있는 종류**임. 원문이 든 목록이 이렇음.

- 불완전한 블록을 이어쓸 수 없는 모델
- **strict tool** 을 쓴 요청
- **output format(구조화 출력)** 을 쓴 요청
- 일부 `stop_sequences` 요청
- [compaction](./2026-09-20-claude-api-compaction.md) 요청은 **절대로** 토큰을 못 받음
- 이어받는 요청이 요청 크기 상한이나 컨텍스트 창에 안 들어가는 경우
- 짧은 응답

세 번째가 앱 쪽에서 제일 자주 밟을 자리임. **구조화 출력으로 JSON 을 받는 화면은 이 기능의 혜택을 거의 못 받음.** 긴 JSON 이 `max_tokens` 에서 잘리는 바로 그 상황이 토큰이 안 나오는 상황이라서, 결국 `max_tokens` 를 키우거나 출력을 쪼개는 기존 처방으로 돌아가게 됨.

토큰 없이 턴을 이어가려면 셋 중 하나임. **이전 토큰으로 재시도**(만료 전까지만, 서버 툴이 다시 돌 수 있음), **처음부터 다시**, 아니면 **`user` 메시지로 계속하라고 요청**. 세 번째를 고르면 준비 작업이 넷 붙음. 짝 없는 `tool_use` 에 `tool_result` 채우기, 결과 없는 `server_tool_use`·`mcp_tool_use` 블록 제거, 툴 호출이나 `fallback` 이 뒤따르지 않는 `connector_text` 블록 제거, 그리고 **끊긴 텍스트를 보여주고 싶으면 `assistant` 메시지 끝에 `text` 블록으로 복사하기.** 복사하지 않으면 **모델은 끊긴 블록을 보지 못함.**

## 비용은 요청 수만큼 늘어남

과금 규칙이 네 줄로 정리됨.

- **API 가 서빙한 모든 요청이 과금됨. 재시도 포함**
- **출력은 두 번 세지 않음.** 단 다른 모델이 거절된 텍스트를 다시 시작하면 두 모델의 출력을 다 냄
- **이어받는 요청에서는 앞선 출력이 입력으로 청구됨.** 끊긴 블록도 `input_tokens` 에 들어감
- 프롬프트 캐시가 걸려 있으면 완성된 블록이 **캐시 write 나 read** 로 잡히는데, **5분 캐시는 긴 응답 도중에 만료될 수 있고 그러면 이어받는 요청이 prefix 를 다시 write 함**

마지막 줄이 [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md)가 다룬 산술과 정면으로 만남. 60분짜리 턴을 5분 캐시로 돌리면 **캐시 write 를 여러 번 물게 됨.** 원문은 더해서 **프롬프트가 커지면서 long context 가격 구간에 들어가거나, 마지막 캐시 write 가 lookback window 밖으로 밀려 또 write 가 생길 수 있다**고 적음.

지출 통제 수단은 **직접 세는 것뿐**임. 원문 문장이 분명함. **`max_tokens`, `server_timeout_minutes`, 서버 툴의 `max_uses` 는 전부 한 요청에만 걸림.** 턴 전체 상한은 `usage` 를 더해 가며 앱이 끊어야 함. [Usage and Cost Analytics API](./2026-10-29-usage-cost-analytics-api.md)는 4시간 신선도라 이 루프 안에서는 못 씀. 즉 **턴 예산은 런타임 집계로 세야 함.**

## SDK 자동 재개와 그 목록에 없는 언어

클라이언트 미들웨어를 끼우면 SDK 가 알아서 이어받음. 턴당 이어받기 횟수에 상한을 주는 형태고, 이름이 언어마다 다름: `BetaAutoResumeMiddleware`(Python), `betaAutoResumeMiddleware()`(TypeScript), `BetaAutoResumeHandler`(C#), `betaresumption.WithResumes()`(Go), `BetaAutoResumeInterceptor`(Java), `beta_max_resumes()`(Rust). PHP·Ruby 예제도 같이 실려 있음.

**이 목록에 Swift 가 없음.** 원문 페이지의 코드 예제는 위 언어들로만 제공됨. Swift SDK 자체가 있는지는 이 페이지로 확인할 수 없었고, 어느 쪽이든 **iOS 앱에서 쓰려면 위 세 단계와 키 순서 고정을 직접 구현해야 한다**는 뜻임. 앱이 API 를 직접 때리는 구조라면 재개 루프가 **서버측에 있는 편이 맞음.** 토큰 범위가 조직·워크스페이스 단위라 기기에 둘 이유도 없음.

자동 재개를 쓸 때의 제약도 적혀 있음. **토큰 카운팅, Message Batches API, 스레드 헬퍼 없이 `thread` 를 직접 쓰는 요청에는 적용되지 않음.** 그리고 **클라이언트측 fallback 미들웨어와는 같이 못 씀**(그쪽은 Resumable Messages 가 켜진 요청에 에러를 돌려줌). 서버측 fallback 을 쓰라는 안내가 붙어 있고, **턴의 첫 요청만 서버측 fallback 을 탈 수 있음.** 스트림은 멈추기 전 출력을 다시 내보내지 않지만 **각 요청은 그대로 과금됨.**

## 화면에 뿌릴 때 중복이 생김

이어받는 요청의 스트림은 **끊긴 블록을 처음부터 다시 보냄.** 구분자가 둘임.

- `content_block_stop` 의 **`incomplete: true`**: 그 블록을 `content` 에서 빼라는 뜻
- `content_block_delta` 의 **`replayed: true`**: 멈춘 응답에서 이미 나갔던 출력이라는 뜻

규칙은 **화면에서만 건너뛰고, 블록 자체는 모든 델타로 다시 조립하라**는 것임. 그리고 **응답마다 `index` 가 0부터 다시 시작**하므로 인덱스를 턴 전체의 키로 쓰면 블록이 덮어써짐. 스트림에서는 `incomplete_content` 가 채워지지 않는다는 것도 같이 적혀 있음(SDK 스트리밍 헬퍼는 불완전 블록을 그쪽으로 옮겨 줌).

## 에러 코드

400 `invalid_request_error` 의 `error.details.error_code` 값임.

| 코드 | 원인 | 처방 |
|---|---|---|
| `resumption_request_changed` | 필드·베타 헤더·유저 프로파일·블록이 토큰이 허용하는 것과 다름. **키 순서 변경도 포함.** `max_tokens` 가 너무 낮아도 걸림 | 고쳐서 같은 토큰으로 다시 보냄 |
| `resumption_token_invalid` | 토큰이 깨졌거나 Anthropic 이 발급한 것이 아님 | 토큰을 손대지 말 것 |
| `resumption_token_unusable` | 만료, 범위 밖, 또는 API 가 못 씀 | 범위 밖이면 범위 안에서 재전송. 아니면 토큰 없이 이어감 |
| `resumption_token_required` | 토큰이 없는데 `messages` 가 서버 툴 호출·결과나 불완전 `thinking` 블록으로 끝남. 스레드 continue 요청이 빈 `messages` 에 토큰도 없을 때도 같음. **fallback credit 토큰만 있고 재개 토큰이 없는 경우도 이 코드임** | 토큰을 보냄. fallback credit 쪽이면 그 재시도에서 `resumption` 자체를 빼야 함 |

**429·5xx·스트림 `error` 이벤트는 같은 토큰으로 재시도**하면 됨. 529 `resumption_token_check_unavailable` 도 재시도 대상임. 다만 **재시도마다 새 출력이 생기고 그만큼 과금되며, 서버 툴이 다시 돌 수 있음.** 실패한 스트림의 출력은 화면에서 걷어내야 함.

## 다른 기능과 겹치는 규칙

- **thinking**: 불완전 `thinking` 블록에는 **서명이 없음.** 서명은 블록이 완성될 때 옴. [보존된 thinking 의 계정 바인딩](./2026-10-12-preserved-thinking-bindings.md)이 서명 검사에 기대는 구조라, 불완전 블록을 히스토리에 그대로 넣으면 안 되는 이유가 하나 더 생김
- **강제 툴 사용**: `tool_choice` 는 **턴 단위**로 적용되므로, 멈춘 뒤의 모델이 또 호출하도록 강제되지 않음
- **context editing**: `available` 토큰이 있는 요청은 **앞선 편집을 그대로 반복**하고, 새 편집은 서버 툴 결과 뒤에만 함
- **토큰 카운팅**: `resumption` 을 받고 **불완전 블록까지 세며, 토큰은 그대로 쓸 수 있음**
- **Message Batches**: **아예 안 됨.** 켜도 그냥 무시되고 토큰이 안 나오며, 토큰을 보내면 `resumption_token_unusable` 임
- **메시지 스레드**: 블록은 서버가 보관하지만 **토큰은 내가 들고 있어야 하고, 스레드의 서버 보관이 토큰보다 훨씬 먼저 만료됨.** 그래서 대화와 완성된 블록을 **따로 보관해야 함.** 베타 헤더 둘을 모든 요청에 같이 보내야 함

ZDR 쪽은 깔끔함. **Resumable Messages 는 ZDR 대상이고, 토큰을 클라이언트가 들고 있으므로 일시정지가 보관을 늘리지 않음.** 토큰은 불투명해서 **들고 있는 쪽도 그 안의 출력을 읽을 수 없음.** 다만 **메시지 스레드와 Message Batches 는 Resumable Messages 와 무관하게 ZDR 대상이 아님.**

## 앱에 붙일 때의 순서

1. 켤 자리를 먼저 가름. **긴 산문·긴 코드 생성에만** 켬. 구조화 출력이나 strict tool 쓰는 화면은 토큰이 안 나오므로 기대하지 말 것
2. 재개 루프는 **서버측에** 둠. 토큰 범위가 조직·워크스페이스라 기기에 둘 이유가 없고, Swift 쪽 자동 재개 수단도 확인되지 않음
3. 요청 직렬화를 **바이트 단위로 재현 가능하게** 고정함. `tools` 와 `output_config` 의 키 순서가 바뀌면 `resumption_request_changed` 임
4. 토큰은 **길이 제한 없는 저장소**에 둠. 같이 보관할 것은 요청 원본, 완성된 블록, 최신 `container` ID, 그리고 **끊긴 텍스트**(토큰 없이 이어가야 할 때 필요)
5. 턴 예산을 `usage` 합산으로 직접 세고 상한에서 끊음. 요청 단위 한도로는 못 막음
6. 스트리밍 UI 는 `replayed: true` 를 건너뛰되 **블록은 모든 델타로 재조립**하고, `index` 를 턴 전역 키로 쓰지 않음
7. 클라이언트 요청 타임아웃을 서버 타임아웃 이상으로 올리거나, `server_timeout_minutes` 를 내려서 더 자주 멈추게 함
8. 네트워크 끊김 복구는 **이 기능 밖**이라는 것을 전제로 스트림 재시작 경로를 따로 둠

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [서버측 compaction](./2026-09-20-claude-api-compaction.md) | compaction 요청은 재개 토큰을 절대 못 받음. 긴 턴을 줄이는 두 장치가 같은 요청에서 같이 못 돌아감 |
| [거절 청구와 fallback](./2026-09-24-refusal-billing-and-fallback.md) | 거절에서는 `available_on_other_model` 토큰이 5분짜리로 나옴. 짝 없는 `tool_use` 를 빼야 하는 그쪽 규칙과 돌려보내야 하는 이쪽 규칙이 정반대임 |
| [인라인 툴 정의](./2026-09-22-inline-tool-definitions.md) | 툴 목록의 결정적 순서가 캐시 적중 문제에서 요청 성립 문제로 올라감. 키 순서가 바뀌면 400 임 |
| [요청 크기 상한 128MB](./2026-10-28-request-size-and-image-limits.md) | 재개 토큰이 요청 크기 상한에 같이 셈. 상한에 안 들어갈 응답에는 토큰이 아예 안 붙음 |
| [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md) | 5분 캐시가 긴 응답 도중 만료되면 이어받는 요청이 prefix 를 다시 write 함. 60분 턴에서는 write 를 여러 번 물 수 있음 |
| [보존된 thinking 의 계정 바인딩](./2026-10-12-preserved-thinking-bindings.md) | 불완전 `thinking` 블록에 서명이 없음. `thinking.block_binding` 은 이어받는 요청이 바꿀 수 있는 몇 안 되는 필드 중 하나임 |
| [Usage and Cost Analytics API](./2026-10-29-usage-cost-analytics-api.md) | 턴 예산을 그쪽 집계로는 못 막음. 신선도가 4시간이라 재개 루프 안에서는 런타임 `usage` 합산만 쓸 수 있음 |
| [API 버전 2026-10-21](./2026-10-21-claude-api-version-migration.md) | 원문 예제의 `anthropic-version` 이 `2026-10-21` 임. 구버전 고정 클라이언트는 베타 헤더를 붙여도 이 표면에 닿지 못할 수 있음 |

## 짚어야 할 것

- **직접 호출해 본 것이 아니라 문서 6개를 읽은 것임.** 토큰 실물, 400 응답 본문, 스트림 이벤트는 전부 원문 표기를 옮긴 것임
- **토큰의 실제 크기가 수치로 적혀 있지 않음.** "끊긴 블록과 함께 커진다"는 서술뿐이라, 저장소 컬럼 길이를 얼마로 잡아야 하는지는 확인할 수 없었음
- **짧은 응답에 토큰이 안 붙는 기준도 수치가 없음.** "short response might not get a token"과 "다른 조건도 토큰을 막을 수 있다"로만 적혀 있어서, 토큰 유무를 예측하는 코드는 쓸 수 없음
- **`URLSession` 타임아웃 환산은 원문에 없는 iOS 쪽 적용임.** 원문은 "클라이언트가 요청 전체에 시간 제한을 두면 서버 타임아웃 이상으로 올리라"고만 적음
- **Swift SDK 지원 여부는 확인할 수 없었음.** 이 페이지의 예제 언어 목록에 없다는 것까지가 확인된 사실임
- **Google 운영 Google Cloud 에서 `resumption` 을 `messages` 뒤에 둬야 캐시가 맞는 이유는 설명되지 않음.** 사실만 적혀 있고, 키 순서 함정과 같은 뿌리로 보이지만 그건 추측임
- **정식 발표 글이나 블로그가 아니라 릴리스 노트 한 줄과 문서 묶음이 전부임.** 베타 헤더 날짜가 `2026-10-08` 인데 릴리스 노트 항목은 **2026-12-22** 라 두 달 넘는 간격이 있음. 그 사이에 비공개로 돌던 기간이 있었는지는 확인할 수 없었음
- 같은 릴리스의 **Claude Opus 5.6 · Sonnet 5.6**, **thinking titles**, **`schema_enforcement_failed`** 는 별개 항목이라 이 문서 범위 밖임. 다만 `schema_enforcement_failed` 는 이 기능의 stop reason 처리에 들어오므로 위에 한 번 나옴

## 유효기간

**2026-12-23 확인 기준이고 기능은 2026-12-22 릴리스 노트 항목, 베타 헤더는 `resumption-2026-10-08` 임.** 베타 동안 필드 이름과 타입 집합이 움직이고, 원문 자신이 **`stop_details.resumption` 과 `incomplete_content` 에 새 타입이 추가될 수 있다**고 적어 뒀음. 다시 볼 때 확인할 것 셋. **베타를 벗어나 헤더가 필요 없게 됐는지**, **Swift 쪽 자동 재개 수단이 생겼는지**(이 저장소 주인에게 직접 걸리는 항목임), 그리고 **Message Batches 와 메시지 스레드 제약이 풀렸는지**. 시작점은 [API 릴리스 노트](https://platform.claude.com/docs/en/release-notes/api)에서 resumption 항목이 더 붙었는지임. 지원 모델 표는 모델이 나올 때마다 늘어나므로 고치지 말고 [기능 가용성 절](https://platform.claude.com/docs/en/build-with-claude/resumption#feature-availability)에서 새로 받을 것.
