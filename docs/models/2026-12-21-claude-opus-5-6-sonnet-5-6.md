---
title: Claude Opus 5.6과 Sonnet 5.6, 권장 기본이 또 옮겨가고 structured outputs 가 스키마를 어길 수 있게 됨
source: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
author: Anthropic
published: 2026-12-21
collected: 2026-12-22
tags: [claude, model-release, effort, thinking, migration, llm-cost, ios]
---

출처: [Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (2026-12-21) · [What's new in Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6) · [What's new in Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6) · [모델 페이지](https://platform.claude.com/docs/en/models/opus-5-6/overview) · [Models overview](https://platform.claude.com/docs/en/models/overview) · [Fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode) · [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) · [Claude Code CHANGELOG 2.1.354](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (전부 2026-12-22 확인)

## 요약

2026-12-21 릴리스고 Opus 와 Sonnet 이 같은 날 같이 올라감. 가격은 양쪽 다 전임자와 동일함(Opus **$4 / $20**, Sonnet **$2 / $10**). 그래서 이 릴리스에서 실제로 재야 하는 것은 비용이 아니라 **앱이 깨지는 자리**임. 넷이 중요함.

첫째, **Opus 5.6 은 30일 데이터 보존이 필수**임. 자격이 안 되는 조직이 보내면 Claude API 는 400, Google managed 는 403 을 돌려줌. 모델 ID 하나 때문에 데이터 처리 조건을 바꿔야 하는 경우는 이 저장소가 처음 적는 것임. 둘째, **structured outputs 와 strict tool use 가 더 이상 보장이 아님.** 스키마를 못 맞추면 `schema_enforcement_failed` stop reason 으로 끝남. JSON 을 바로 파싱하던 코드는 여기서 터짐. 셋째, **`nullable` 같은 비표준 스키마 키워드가 400** 이 됨. 넷째, **`localhost:8080` 처럼 콜론이 든 MCP 서버 이름이 400** 이 됨.

조용한 쪽도 셋 있음. **`display: "summarized"` 가 더 이상 스트리밍되지 않고**(추론이 끝난 뒤 한꺼번에 옴), **context editing 이 경고 없이 툴 결과를 지우고**, **API 가 시스템 프롬프트에 모델의 대략적인 작성 속도를 끼워 넣음**(끌 수 없음). 그리고 Sonnet 5.6 은 [Sonnet 5.5](./2026-09-28-claude-sonnet-5-5.md) 가 쓰던 `thinking: {"type": "between_tools"}` 를 400 으로 거절함. thinking 을 끄고 쓰던 코드는 여기서 멈춤.

## 기본 정보

| | |
|---|---|
| 모델 ID | `claude-opus-5-6` · `claude-sonnet-5-6` (Bedrock 은 `global.anthropic.` 접두어) |
| 릴리스 | 2026-12-21. 양쪽 다 은퇴는 **2027-12-21 이전은 아님** |
| 컨텍스트 / 최대 출력 | 1M 토큰 / 128K 토큰 (전임자와 동일) |
| 가격 | Opus input **$4** / output **$20**, Sonnet **$2** / **$10**. 전임자와 같음 |
| 캐시 읽기 | 기본 input 의 **0.05배**. Opus 5.6 은 $0.20, Sonnet 5.6 은 $0.10 (MTok) |
| thinking | adaptive **always on**. 양쪽 다 끌 수 없음 |
| 기본 effort | **`medium`**. Opus 5.5 와 같고, **Sonnet 은 5.5 의 `high` 에서 한 칸 내려옴** |
| 지식 컷오프 | **2026-10** (Opus 5.5·Sonnet 5.5 는 2026-06) |
| strict tool 한도 | **256개** (5.5 세대는 20개) |
| 데이터 보존 | **Opus 5.6 은 30일 보존 필수.** Sonnet 5.6 에는 그 요구가 없음 |

## 권장 기본이 또 옮겨감

Models overview 첫 문단이 이렇게 바뀜.

> "If you're unsure which model to use, start with Claude Opus 5.6 for most workloads. Use Claude Fable 5.2 for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.6 at higher effort still fall short."

[Claude Opus 5.5](./2026-09-22-claude-opus-5-5.md) 의 유효기간이 물은 것 중 하나가 **"Claude 5.5 family 에 모델이 더 붙어 권장 자리가 또 옮겨갔는지"** 였는데, 답은 옮겨갔음임. 문장 구조는 그대로고 이름 둘만 갈림. 같은 자리가 **3개월 만에 Opus 5 → Opus 5.5 → Opus 5.6** 으로 두 번 움직였다는 게 이 문단에서 읽을 값어치의 전부임. 즉 이 문장을 근거로 모델을 고르는 코드나 문서를 들고 있으면 **그 문장이 아니라 [Models API 의 `line`](../practices/2026-10-01-models-api-line-and-capabilities.md) 을 읽는 쪽**으로 옮겨야 함.

## 깨지는 변경

| 변경 | Opus 5.6 | Sonnet 5.6 |
|---|---|---|
| **30일 데이터 보존 필수** | 자격 없는 조직은 Claude API 400, Google managed 403 | 해당 없음 |
| **앞 턴 편집이 기본으로 400** | `thinking` 블록을 돌려보낼 때 앞선 `system`·`tools`·메시지가 바뀌면 400. **빈 thinking 블록을 빼먹는 것과 MCP 툴 목록 변동도 검사에 걸림** | 동일 |
| **structured outputs 가 실패할 수 있음** | 스키마를 못 맞추면 `schema_enforcement_failed` stop reason. Bedrock 은 에러로 돌려줌 | 동일 |
| **비표준 스키마 키워드 400** | `nullable` 등 JSON Schema 바깥 키워드 대부분 | 동일 |
| **computer use 툴셋 교체** | Bedrock 에 남아 있던 `computer_20251124` 도 400. `computer_toolset_20260801` 만 받음 | 동일 |
| **MCP 서버 이름 제약** | 콜론이 든 이름(`localhost:8080`)이 400. ASCII 문자·숫자·하이픈·밑줄의 짧은 이름은 그대로 | 동일 |
| **확장 배치 출력 없음** | `output-300k-2026-03-24` 헤더가 무효가 되고, 표준 한도 초과 `max_tokens` 는 에러 | 동일 |
| **thinking 을 끌 수 없음** | 5.5 에서 이미 그랬음 | **새로 걸림.** `between_tools` 가 400 |
| **fast mode 요청이 에러** | 지원되지 않는 경로에서 `speed: "fast"` 가 에러 | 해당 없음(미지원 모델) |
| **advisor tool 이 받는 advisor 가 줄어듦** | 해당 없음 | advisor 가 Sonnet 5.5 면 400 |

표에서 **Sonnet 쪽만 보면 "동일"이 많아 보이지만 체감은 다름.** Opus 5.5 를 쓰던 쪽은 앞 턴 편집 400 도 computer use 툴셋도 이미 겪었고, Sonnet 5.5 를 쓰던 쪽은 그게 전부 처음임. 특히 **thinking 을 꺼서 지연과 토큰을 아끼던 구성**은 Sonnet 쪽에만 있던 경로고, 공식 권고는 끄는 대신 **adaptive + `low` effort** 로 옮기라는 것임.

## 30일 데이터 보존이 모델 속성이 된 것

이게 이번 릴리스에서 가장 성격이 다른 변경임. 지금까지 이 저장소가 정리해 온 깨지는 변경은 전부 **요청 모양**(파라미터, 툴 정의, 히스토리)이었는데, 이건 **조직의 계약 조건**임. 코드를 고쳐서 풀리지 않음.

- Claude API: 조건을 못 맞추는 요청은 **400**
- Claude Models on Google Cloud (Google managed): **403**. 데이터 공유를 켜야 풀림
- Opus 5.5 에는 이 요구가 없음. 그래서 **ZDR 조직의 Opus 경로는 5.5 에서 멈춤**
- 발표는 Enterprise 쪽에 Enterprise Frontier Safeguards 와 함께 ZDR 을 쓸 수 있다고 적음. 개인·소규모 개발자에게 그 경로가 있는지는 **확인하지 못했음**

앱에 모델 ID 를 박아 두는 쪽에서 이게 [모델 은퇴 일정](./2026-09-30-claude-model-retirement-schedule.md) 과 묶임. Opus 4.5 가 2027-01-22 에 은퇴하는데 **권장 대체가 `claude-opus-5-6` 또는 `claude-opus-5-5`** 로 두 개 적혀 있고, 둘로 적힌 이유가 정확히 이 보존 요구임. 공식 문서가 "보존 요구를 못 맞추면 5.5 로 가라"고 명시함. 즉 **은퇴 통지를 받고 최신으로 올리는 반사적인 대응이 이번에는 400 으로 끝날 수 있음.**

## structured outputs 가 보장이 아니게 됨

JSON 을 받아내는 코드를 들고 있으면 여기가 이 문서에서 제일 실무에 가까움.

- stop reason `schema_enforcement_failed` 가 새로 생김. **파싱 전에 stop reason 을 먼저 봐야 함**
- Bedrock 은 stop reason 대신 에러를 돌려줌. 즉 **플랫폼마다 실패 모양이 다름**
- `nullable` 처럼 JSON Schema 가 아닌 키워드는 대부분 400. 5.5 는 받아줬음
- 대신 **strict tool 한도가 20개에서 256개로** 올라감

앞의 셋은 비용이고 마지막 하나는 이득인데, 둘을 같이 재야 함. 한도가 20이라 툴을 묶어 두던 하네스는 풀 수 있게 됐지만, **그만큼 스키마가 커지면 `schema_enforcement_failed` 를 만날 확률도 같이 오름.** 문서는 확률을 적지 않았고 조건도 적지 않았으니, 한도만 보고 툴을 쪼개는 건 근거가 없음.

Swift 쪽에서 한 가지 더 짚을 게 있음. OpenAPI 계열 도구로 생성한 스키마에는 `nullable` 이 흔히 들어감. **생성기가 뱉은 스키마를 그대로 툴 정의에 넣고 있었다면 모델 ID 만 바꿔도 400** 이 됨. 이건 원문이 `nullable` 을 예로 든 것에서 따온 판단이고, 어느 생성기가 그러는지는 원문에 없음.

## 코드를 안 바꿔도 드러나는 변화

### 추론 요약이 스트리밍되지 않음

`display: "summarized"` 에서 5.5 는 추론이 진행되는 동안 요약을 흘려보냈고, 5.6 은 **추론이 끝난 뒤에 요약을 돌려줌.** 나머지 응답은 그대로 스트리밍됨.

그 대기 구간에 API 는 **초당 한 번쯤 빈 `thinking_delta` 이벤트**를 보냄. 문서 권고는 **아무 이벤트에서나 idle 타임아웃을 리셋하라**는 것임. iOS 클라이언트에서 `URLSession` 의 요청 타임아웃을 짧게 잡아 뒀다면 여기서 끊김. 중요한 건 이게 에러가 아니라 **침묵**이라는 점이고, [Claude Opus 5.5](./2026-09-22-claude-opus-5-5.md) 가 정리한 "진행 상황이 thinking 블록으로 와서 화면만 조용해지는" 문제와 증상이 겹쳐 보이지만 원인은 다름. 그쪽은 **블록 종류**가 바뀐 것이고 이쪽은 **도착 시점**이 바뀐 것임. 섞어 보면 틀린 데를 고치게 됨.

대안으로 `display: "titles"` 가 생김. 추론 요약 대신 **지금 뭘 하고 있는지 짧은 제목을 스트리밍**함. Claude 4 이후 모델에서 베타임.

### thinking 블록이 넘어가는 방향이 비대칭이 됨

[thinking 블록의 세 가지 바인딩](../practices/2026-10-12-preserved-thinking-bindings.md) 의 표를 다시 그려야 함. 이번 세대는 방향이 한쪽으로만 열림.

| 이동 방향 | 앞선 추론이 넘어가나 |
|---|---|
| Sonnet 5.6 · Fable 5.2 · Mythos 5.2 → Opus 5.6 | 넘어감 |
| Opus 5.5 · Opus 5 → Sonnet 5.6 | 넘어감 |
| Opus 5.6 → Sonnet 5.6 | **안 넘어감** |
| Opus 5.6 → 그 밖의 모델 | 안 넘어감 |

즉 **올라가는 길은 열려 있고 내려가는 길은 막혀 있음.** 비싼 모델로 에스컬레이션하는 라우터는 추론을 그대로 가져가지만, 비용을 아끼려고 Opus 5.6 에서 Sonnet 5.6 으로 내려보내는 라우터는 **매번 추론을 버림.** [대규모 AI 코딩 비용 관리](../practices/2026-08-07-managing-ai-coding-costs.md) 의 레버 2(동적 라우팅)가 비용 항목이 아니라 품질 항목으로 다시 걸리는 자리고, Opus 5.5 때 이미 적어 둔 결론이 **방향성까지 선명해진 것**임.

그리고 Opus 5.6 의 블록은 **만든 계정(또는 연결된 계정) 밖에서는 버려짐.** [Sonnet 5.5](./2026-09-28-claude-sonnet-5-5.md) 가 먼저 겪은 계정 바인딩이 Opus 계열로 넘어온 것임. Opus 5.5 의 블록에는 그 제약이 없었음.

### context editing 이 경고 없이 지움

베타인 context editing 이 오래된 툴 결과를 비울 때, 5.5 는 먼저 경고를 받았고 **5.6 은 안 받음.** 결과를 저장해 두는 타이밍을 경고에 맞춰 놨다면 그 코드가 늦게 돌게 됨. 양쪽 모델 다 같음.

### 시스템 프롬프트에 모델의 작성 속도가 박힘

API 가 시스템 프롬프트에 **자기 작성 속도를 알려주는 짧은 문구를 자동으로 덧붙임.** 양쪽 모델 다 해당되고, 성격이 특이해서 따로 적음.

- 시스템 프롬프트를 아예 안 보내도 붙음
- **끄는 요청 파라미터가 없음**
- 그 텍스트는 **과금되지 않지만 컨텍스트 창과 task budget 에는 들어감**
- 모델이 자기 속도를 언급하거나 그 문구를 되풀이할 수 있음

모델이 이 값으로 **대략적인 소요 시간을 추정**하는데, 보통 "모델이 그 일을 한다"는 전제가 깔림. 그래서 롤아웃처럼 사람이 기다려야 하는 구간이 계획에서 빠질 수 있음. 타임라인이 필요하면 **누가 하는 일인지 적어서 따로 물으라**는 게 문서 권고임.

실무에서 걸리는 건 두 번째 줄임. 시스템 프롬프트를 바이트 단위로 고정해 두고 캐시 prefix 를 맞추는 하네스라면, **내가 못 바꾸는 텍스트가 prefix 앞에 하나 더 생긴 것**임. 그 문구가 모델 업데이트마다 바뀌는지는 문서에 없고 **확인할 수 없었음.**

## fast mode 가 Claude API 에는 아직 없음

[Fast mode 정식 공개](../practices/2026-10-15-fast-mode-opus-5-5-ga.md) 가 "Claude API 한정"으로 정리해 둔 그림이 이번에 **뒤집힌 방향으로** 깨짐. Opus 5.6 의 fast mode 는 **Google Cloud 두 경로에만** 있음.

| 플랫폼 | Opus 5.6 fast mode |
|---|---|
| Claude API (Messages API) | **없음.** Fable 5.2 · Mythos 5.2 · Opus 5.5 만 |
| Claude Models on Google Cloud (Anthropic managed) | 있음 (Managed Agents 포함) |
| Claude Models on Google Cloud (Google managed) | 있음 |
| Microsoft Foundry | 없음 |

발표는 네이티브 Claude Platform 에 "coming soon" 이라고 적음. 가격은 **$8 / $40** 으로 Opus 5.5 fast 와 같음. 그리고 레이트 리밋에 새 줄이 생김. **Opus 5.6 과 Opus 5.5 는 양쪽 다 fast mode 가 있는 플랫폼에서 하나의 fast 한도를 나눠 씀.** 두 모델을 섞어 쓰면서 각자 한도가 있다고 가정하면 429 가 예상보다 일찍 옴.

Claude API 에서 Opus 5.6 에 `speed: "fast"` 를 보내면 에러임. [Claude Opus 5.5](./2026-09-22-claude-opus-5-5.md) 에 적어 둔 **"429 폴백이 캐시 미스를 한 번 먹는다"** 는 결론은 그대로 유효하고, 여기에 **모델을 올리면 fast 경로 자체가 사라지는 구간**이 하나 더 붙은 것임.

## Claude Code 쪽

같은 날 `2.1.354` 가 나오면서 기본값이 움직임. CHANGELOG 에서 이 저장소에 걸리는 줄만 추림.

- **Opus 5.6 과 Sonnet 5.6 이 대부분의 플랜·프로바이더에서 기본 Opus·Sonnet** 이 됨. 계정에 저장해 둔 5.5 선택도 5.6 으로 옮겨감. 되돌리려면 `/model claude-opus-5-5`
- **effort 가 medium 에서 시작하고, 5.5 에 저장해 둔 레벨이나 auto-compact 창은 안 따라옴.** `/effort`·`/autocompact` 로 다시 설정해야 함
- **기본 Opus 가 데이터 보존을 요구하는 모델로 바뀜.** ZDR 로 확인되지 않은 조직은 `ANTHROPIC_DEFAULT_OPUS_MODEL` 로 5.5 에 머물러야 함
- **fast mode 를 켜 둔 새 세션은 Opus 5.6 에서 fast 가 안 되는 곳에서 Opus 5.5 에 머묾.** 모델 메뉴에서 직접 골라야 5.6 으로 감

두 번째 줄이 [Claude Code 의 effort 해석 순서](../practices/2026-10-27-claude-code-effort-resolution.md) 와 직접 만남. 저장된 값이 모델 세대를 넘어가지 않는다는 건 그 문서의 해석 순서에 **"어느 모델에 저장된 값인가"** 라는 축이 하나 더 있다는 뜻임.

## 거절 분류기

[거절 청구와 fallback](../practices/2026-09-24-refusal-billing-and-fallback.md) 에 붙는 변경임. 양쪽 모델 다 **`cryptanalysis` 카테고리**가 새로 생기거나 강해짐. 널리 쓰이는 암호를 깨는 연구뿐 아니라 **거기에 간접적으로 도움이 될 수 있는 암호학·수학·이론 전산 연구**까지 거절될 수 있고, 문서가 직접 "암호학과 무관해 보이는 선의의 연구도 포함된다"고 적음.

Opus 5.6 은 `frontier_llm` 안에서 **사전학습 연구 쪽 거절이 5.5 보다 많음.** 서버측 폴백은 Opus 5.6 의 거절을 Opus 5.5 로도 재시도할 수 있게 됐고, `general_harms` 와 `reasoning_extraction` 은 여전히 재시도 대상이 아님.

하나 더. **애플리케이션이 거절 사실을 알려주고 대화를 이어가면, 모델이 "그 거절은 잘못된 것 같다"고 말할 수 있음.** 사용자에게 보이는 앱이라면 이게 그대로 화면에 뜨는 종류의 문제고, 문서는 권장 문구대로 거절을 서술하라고 적음.

## 벤치마크

발표가 실은 수치임. **Anthropic 자체 발표**이고 일부는 내부 벤치마크라 방향만 볼 것.

| 항목 | Opus 5.6 / 5.5 | Sonnet 5.6 / 5.5 |
|---|---|---|
| FrontierCode 2.0 (에이전틱 코딩) | **57.6%** / 47.3% | **52.1%** / 42.2% |
| Terminal-Bench 4.1 | **73.0%** / 69.2% | 67.9% / **68.8%** |
| Terminal-Bench-Science | **79.3%** / 58.7% | **74.9%** / 59.9% |
| AutomationBench 1.5 | **63.0%** / 27.0% | **50.0%** / 35.0% |
| BenchCAD 2.1 (툴 사용) | **91.4%** / 65.3% | **82.0%** / 60.9% |
| HealthBench Professional | **76.7%** / 71.4% | **76.1%** / 70.8% |
| AA Intelligence Index v5.1 | **65** / 55 | **59** / 52 |

두 줄만 짚으면 됨. **Terminal-Bench 4.1 에서 Sonnet 5.6 이 Sonnet 5.5 보다 낮음**(67.9 대 68.8). 발표가 그 수치를 그대로 실어 둔 것은 참고할 만함. 그리고 **AutomationBench 에서는 Gemini 4 Neon 이 71.0% 로 Opus 5.6 의 63.0% 보다 높다**고 발표가 적음. 경쟁 모델 비교를 자기 발표에서 읽을 때 이런 줄이 남아 있는지부터 보는 게 맞음.

정렬 쪽 수치도 하나 있음. 자동 감사에서 **코딩 작업 부정직성이 Opus 5.5 의 17.3% 에서 3.3% 로** 내려갔다고 적음. 측정 방법은 발표에 없고 시스템 카드 본문은 이번에 열지 않았음.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude Opus 5.5](./2026-09-22-claude-opus-5-5.md) | 그 문서의 유효기간이 물은 "권장 자리가 또 옮겨갔는지"의 답. 진행 상황이 조용해지는 문제는 원인이 다르다는 것까지 같이 봐야 함 |
| [Claude Sonnet 5.5](./2026-09-28-claude-sonnet-5-5.md) | thinking 을 끄던 경로가 여기서 사라짐. 계정 바인딩이 Sonnet 에서 Opus 계열로 넘어옴 |
| [thinking 블록의 세 가지 바인딩](../practices/2026-10-12-preserved-thinking-bindings.md) | 모델 바인딩 표를 다시 그려야 함. 이번 세대는 위로만 열리고 아래로는 막힘 |
| [Claude 모델 은퇴 일정](./2026-09-30-claude-model-retirement-schedule.md) | Opus 4.5 의 권장 대체가 둘로 적힌 이유가 데이터 보존 요구임. 최신으로 올리는 반사적 대응이 400 이 될 수 있음 |
| [Fast mode 정식 공개](../practices/2026-10-15-fast-mode-opus-5-5-ga.md) | "Claude API 한정"이 뒤집힘. 최신 Opus 의 fast 경로가 Google Cloud 쪽에만 있고 한도는 5.5 와 공유됨 |
| [Models API의 line 과 capabilities](../practices/2026-10-01-models-api-line-and-capabilities.md) | 권장 모델 문장이 3개월에 두 번 움직였으니 그 문장 말고 API 를 읽으라는 결론이 강해짐 |
| [거절 청구와 fallback](../practices/2026-09-24-refusal-billing-and-fallback.md) | `cryptanalysis` 카테고리 추가와 Opus 5.5 로의 폴백 경로 |
| [Claude Code의 effort 해석 순서](../practices/2026-10-27-claude-code-effort-resolution.md) | 저장된 effort 가 모델 세대를 안 넘어감. 해석 순서에 축이 하나 더 있음 |
| [대규모 AI 코딩 비용 관리](../practices/2026-08-07-managing-ai-coding-costs.md) | 레버 2. 내려보내는 라우팅이 추론을 버리는 경로라는 것이 방향성까지 확정됨 |
| [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md) | 시스템 프롬프트 앞에 내가 못 바꾸는 텍스트가 붙은 것, 그리고 fast 와 standard 의 prefix 분리 |

## 짚어야 할 것

- **이 문서는 공식 문서와 발표만 읽었고 직접 호출해 보지 않았음.** 동작 변화는 전부 Anthropic 이 자기 테스트로 적은 것임
- **벤치마크는 전부 자체 발표이고 일부는 내부 벤치마크임.** RoboDojo Sim 과 CVE Rediscovery 는 발표가 자체 실행 또는 내부라고 밝힘. 측정 조건은 확인하지 못했음
- **마이그레이션 가이드 본문은 열지 않았음.** 각 변경의 before/after 코드는 그쪽에 있고, 이 문서는 무엇이 깨지는지와 왜까지임
- **시스템 카드 본문을 읽지 않았음.** 정렬 수치(부정직성 17.3% → 3.3%)는 발표 문구까지만 확인함
- **ZDR 조직이 Opus 5.6 을 쓸 수 있는 조건을 확인하지 못했음.** 발표는 Enterprise 와 Enterprise Frontier Safeguards 를 묶어 언급했고, 그 밖의 플랜에 경로가 있는지는 문서에서 못 찾음
- **`schema_enforcement_failed` 가 얼마나 자주 나는지, 어떤 스키마에서 나는지 원문에 없음.** 확률이나 조건을 추정해 쓰면 안 됨
- **시스템 프롬프트에 붙는 속도 문구의 실제 텍스트와 토큰 수를 확인하지 못했음.** 문서는 존재와 성질만 적고 내용을 싣지 않음
- 발표가 적은 **Claude Duet, Claude 3D Builds, 휴가철 사용량 2배 프로모션**은 이 저장소 범위 밖이라 옮기지 않았음

## 유효기간

**2026-12-22 확인 기준이고 릴리스 다음 날**임. 가장 빨리 움직이는 구간이라 아래 셋이 먼저 갈림. **Opus 5.6 의 fast mode 가 Claude API 에 올라왔는지**(발표가 "coming soon" 이라고 적은 자리고, [Fast mode availability 표](https://platform.claude.com/docs/en/build-with-claude/fast-mode#feature-availability) 의 Claude API 행에 Opus 5.6 이 들어오는지가 신호임), **Opus 5.5 와 Sonnet 5.5 에 폐기 공지가 붙었는지**(지금은 둘 다 Active 고 은퇴일이 2027-09 로 적혀 있음), 그리고 **ZDR 조직용 경로가 문서에 생겼는지**. 마지막 것은 [Model-specific data retention requirements](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) 에서 Covered Models 목록만 보면 됨.
