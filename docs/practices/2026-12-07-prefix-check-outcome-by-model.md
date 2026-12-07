---
title: prefix check 의 결과는 모델이 정한다, 계정 생성일 조건은 두 플랫폼에만 남음
source: https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks
author: Anthropic
collected: 2026-12-07
tags: [claude, thinking, prompt-caching, compaction, coding-agent, llm-cost]
---

출처: [Prefix checks on thinking blocks](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks) · [Preserved thinking](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking) · [Fix a thinking block bound to a different conversation](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation) (세 페이지 전부 **2026-12-07 확인**) · [Claude Code v2.1.336 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) (`gh api` 로 받은 `published_at` 이 **2026-12-03T20:16:11Z**)

## 요약

[thinking 블록의 세 가지 바인딩](./2026-10-12-preserved-thinking-bindings.md)이 재확인 과제로 남긴 셋 중 둘이 풀렸고 하나는 아직임. 그런데 풀린 방식이 예고와 다름.

**첫째, "계정 생성일 기준이 전체 계정으로 확대됐는지"는 확대가 아니라 기준 교체로 끝났음.** Claude API 에서는 계정 생성일을 아예 보지 않고 **어느 모델을 호출했는지가 결과를 정함.** 2026-08-31 조건은 **Amazon Bedrock 과 Claude Models on Google Cloud(Google managed) 두 곳에만** 남아 있음.

**둘째, 계정 바인딩은 넓어졌음.** Sonnet 5.5·Haiku 5.5 둘이던 것이 **Fable 5.2 와 Mythos 5.2 가 붙어 넷**이 됨.

**셋째, `thinking-binding-controls-2026-08-01` 은 아직 베타임.** 헤더를 붙여야 `prefix_mismatch_behavior` 와 `input_transformations` 가 생기는 구조가 그대로임. 다만 preserved thinking 자체는 세 페이지 모두 `status: stable`, Messages API 쪽은 "Availability: Always on" 으로 적혀 있음.

덤으로 10-12 문서의 한 줄이 지금은 틀림. 그 문서는 "Mythos 5.1 과 그 이전 모델은 prefix 검사를 아예 돌리지 않음"으로 적었는데, **검사를 돌리는 모델이 넷에서 일곱으로 늘었고 Mythos 5.1 이 그 안에서 무조건 400 쪽**임. 그리고 문서가 페이지 셋으로 쪼개지면서 이 검사의 이름이 **prefix check** 로 정리됐음(API 레퍼런스 쪽 명칭은 conversation check).

## 결과를 정하는 것이 계정에서 모델로 옮겨감

`prefix_mismatch_behavior` 를 비워 둔 채 검사에 걸렸을 때 무엇이 오는지를 문서가 모델별 표로 정리해 둠. Claude API 와 일부 클라우드 플랫폼 기준임.

| 모델 | 비워 뒀을 때의 결과 |
|---|---|
| Claude Fable 5.2 | **400** |
| Claude Mythos 5.2 | **400** |
| Claude Mythos 5.1 | **400** |
| Claude Fable 5.1 | 400 또는 무에러 |
| Claude Opus 5.5 | 400 또는 무에러 |
| Claude Sonnet 5.5 | 400 또는 무에러 |
| Claude Haiku 5.5 | 400 또는 무에러 |

위 세 줄은 결정적이고 아래 네 줄은 아님. 아래 네 줄에 해당하는 모델에서는 **같은 코드가 어떤 요청에서는 400 을 받고 어떤 요청에서는 200 을 받음.** 문서가 어느 쪽이 올지 알아보는 절차를 따로 두면서도 "그 결과는 그 요청 하나를 설명할 뿐이고 이후 요청을 보장하지 않는다"고 못 박음. 즉 **분기 하나를 골라 짜면 안 되고 둘 다 처리해야 하는 자리**임.

Fable 5.2 의 400 줄 자체는 **2026-11-09 모델 공개 때 붙은 변경**이고, 이 문서는 그 공개를 다시 정리하지 않음. 여기서 볼 것은 그 한 줄이 아니라 **판정 축이 계정에서 모델로 바뀌었다는 것**임.

## 2026-08-31 이 남아 있는 두 곳

계정 생성일 조건이 사라진 게 아니라 플랫폼으로 좁혀짐. 문서 문언이 이럼.

> "On two platforms, the 400 error on those models depends on when the account or project first used any Claude model on that platform:
> * **Amazon Bedrock:** applies to AWS accounts that first used Claude on Bedrock on or after August 31, 2026
> * **Claude Models on Google Cloud (Google managed):** applies to Google Cloud projects that first used Claude there on or after August 31, 2026"

읽을 것 둘. 기준이 **계정 생성일이 아니라 "그 플랫폼에서 Claude 를 처음 쓴 날"** 이고, 단위가 Bedrock 에서는 **AWS 계정**, Google managed 에서는 **Google Cloud 프로젝트**임. 그래서 게이트웨이를 끼워 Bedrock 으로 흘리는 구성이면 내 조직 나이가 아니라 **그 AWS 계정의 Claude 첫 사용일**이 분기를 정함.

Claude Code 쪽에서도 같은 방향의 정리가 날짜로 잡힘. v2.1.336 변경 목록에 번들 스킬 문구를 고친 항목이 있음.

> "Fixed the `/claude-api` skill to say that a request failing the history-editing check might or might not return a 400, instead of tying it to the account's creation date"

앱 코드에 직접 걸리는 결론은 하나임. **"우리 계정은 2026-08-31 이전이라 400 이 안 온다"를 전제로 둔 코드가 있으면 그 전제가 Claude API 에서는 이미 없음.**

## 에러 없이 통과한 블록은 과금됨

10-12 문서가 "지표는 통과하는데 품질만 조용히 내려가는 실패"로 분류한 자리에 숫자가 하나 붙었음. 400 이 안 오는 경우, 검사에 걸린 블록이 그대로 모델에 들어가고 문서가 이렇게 적음.

> "When no error is returned, the failing blocks reach the model. Claude reads them like any other input, you're billed for them, and Claude works from reasoning about content that has since changed."

즉 **버려지는 블록은 과금되지 않지만 통과하는 블록은 과금됨.** 돈을 내고 낡은 전제의 추론을 집어넣는 모양이라, 비용과 품질이 같은 방향으로 나빠짐. 이걸 찾는 방법은 헤더만 붙이고 설정을 비워 두는 것임. 그러면 통과한 블록마다 `input_transformations` 에 `thinking_mismatch_allowed` 항목이 하나씩 붙고, 헤더는 모델이 받는 내용을 바꾸지 않음.

`input_transformations` 의 항목 넷이 문서에 정리돼 있음. **내가 고쳐야 하는 것과 아닌 것이 갈림.**

| `type` · `reason` | 뜻 | 내 몫인가 |
|---|---|---|
| `thinking_dropped` · `prefix_binding_mismatch` | 블록 앞이 기록과 다름. 버려짐 | **내 몫** |
| `thinking_mismatch_allowed` · `prefix_binding_mismatch` | 같은 실패인데 모델이 읽었고 **과금됨** | **내 몫** |
| `thinking_dropped` · `model_binding_mismatch` | 이 모델이 그 모델의 블록을 못 읽음 | 아님. 히스토리를 계속 그대로 보내면 됨 |
| `thinking_dropped` · `organization_binding_mismatch` | 다른 계정이 만든 블록이라 버려짐 | 아님 |

모르는 `type` 이나 `reason` 은 무시하라고 문서가 적어 둠. 스트리밍에서는 `message_start` 의 `message` 에 실리고, **스트림 중간에 fallback 이 일어난 경우에는 마지막 `message_delta` 에 실린 것이 유효함.**

## 계정 바인딩은 넷이 되고 조항 하나가 붙음

블록이 만든 계정(또는 연결된 계정)에서만 쓰이는 모델이 **Fable 5.2, Mythos 5.2, Sonnet 5.5, Haiku 5.5** 넷임. 다른 계정에서 보내면 API 가 버리고 **요청은 성공**함. 10-12 문서의 서술과 실패 방식은 같고 범위만 늘었음.

새로 붙은 조항이 하나 있음. 계정 상태를 이유로도 블록이 빠질 수 있음.

> "The API can also leave out a thinking block that another account produced, if that account is no longer in good standing."

적용 대상이 Fable·Mythos 계열, Opus 5, Opus 5.5, Sonnet 5.5, Haiku 5.5 이고 **요청은 그대로 성공**함. 즉 내 쪽 코드가 아무것도 바꾸지 않았는데 **남의 계정 상태 때문에 추론이 조용히 빠지는 경로**가 하나 생김. 트랜스크립트를 외부에서 받아 재생하는 구성이라면 이쪽도 `input_transformations` 로만 보임.

"내 계정"이 무엇인지는 플랫폼별로 갈림.

| 호출하는 곳 | 계정의 단위 |
|---|---|
| Claude API, Claude Platform on AWS, Google Cloud(Anthropic managed), Microsoft Foundry | **조직** |
| Amazon Bedrock | **AWS 계정** |
| Claude Models on Google Cloud(Google managed) | **Google Cloud 프로젝트** |

## append-only 를 세 습관으로 못 박음

문서가 처방을 셋으로 압축했음. 10-12 문서에 흩어져 있던 조언이 여기로 모였다고 보면 됨.

1. assistant 턴을 **API 가 돌려준 그대로** 다시 보냄. **텍스트가 빈 thinking 블록까지** 포함함
2. `system` 과 `tools` 를 대화마다 **한 번 만들고 그 사본을 매번** 보냄
3. 갱신은 전부 **맨 끝 새 메시지**로 넣고 그 자리에 둠

2번이 iOS 앱에서 제일 쉽게 깨지는 자리임. 시스템 프롬프트를 템플릿으로 매 턴 다시 렌더링하면 날짜 한 줄만으로 뒤 추론이 전부 무효가 됨. 문서가 그 예를 직접 듦. 자정에 날짜가 바뀌면 다음 요청이 실패할 수 있다는 것.

검사를 **안 돌아도 되는 경우**도 문서가 먼저 정리해 뒀고, 그중 하나가 이 저장소 주인에게 바로 해당함. Claude Code, claude.ai, Claude Managed Agents 가 히스토리를 관리하면 **할 일이 없음.** Agent SDK 는 조건이 하나 붙음. **내가 SDK 에 준 시스템 프롬프트가 그대로 유지될 때만** 해당함.

반대로 **직접 Messages API 를 호출하는 Swift 코드가 있으면 전부 내 몫**임. 라이브러리나 프록시를 거치면 그쪽이 한 재작성도 편집으로 세므로, 보낸 것과 실제로 나간 것을 대조해야 함.

## 걸리지 않는 것

캐시 무효화 조건과 헷갈리기 쉬운 자리라 따로 적어 둠. 다음은 변경으로 세지 않음.

- `model`, `effort`, `max_tokens`, `tool_choice`, `metadata`, `thinking.display` 같은 **파라미터.** 비교 대상은 `system`·`tools`·`messages` 뿐임
- JSON 포맷과 키 순서. 파싱된 JSON 을 비교함
- `cache_control` 마커
- **`defer_loading: true` 인데 아무것도 참조하지 않은 툴.** 참조되기 전까지는 컨텍스트에 없음

그리고 **임계값 기반 compaction 과 context editing 은 세지 않음.** 이쪽은 모델이 읽는 것만 바꾸고 내가 보낸 것은 그대로이기 때문임. 임계값 compaction 블록 뒤로는 그 블록 이후 메시지와 `system`·`tools` 만 비교함. [서버측 compaction](./2026-09-20-claude-api-compaction.md)과 10-12 문서가 그려 둔 경계가 여기서 더 명확해짐.

세션이나 사용자 ID 도 안 봄. 문서가 "같은 내용이면 새 요청이든 fork 든 통과한다"고 적음. 에러 문구의 "a different conversation" 은 **대화 식별자가 아니라 블록 앞의 내용이 다르다는 뜻**임.

## 어느 경우를 받는지 테스트하는 절차

문서가 "실패하는 것을 본 적 있는 테스트만 신뢰할 수 있다"는 전제로 순서를 줌. 요지만 옮기면 이럼.

- 개발 단계에서는 `"drop_block"` 으로 돌림. 첫 실패에서 멈추지 않고 **걸린 블록 전부를 목록으로** 받기 위함
- 일부러 바꾼 것을 되돌린 뒤, 실제 세션은 `"error"` 로 돌림. 그러면 코드가 만든 편집이 **빌드를 깨뜨림**
- 테스트할 세션 종류가 정해져 있음. **compaction, 뒤늦은 툴 추가, 지시 변경, 모델 전환, 재개.** 평범한 턴만 돌리면 그 코드에 닿지 않음
- 깨끗한 결과가 증명하지 못하는 경우 셋을 문서가 먼저 적어 둠. 세션에 thinking 블록이 없었거나, 코드가 thinking 을 다 떼고 있거나, **헤더를 안 붙여서 무에러 경우를 못 본 것**

Message Batches 쪽 규칙이 따로 있음. 설정을 비워 둔 항목은 **400 을 아예 받지 않음.** API 가 걸린 블록을 버리거나 일부 모델에서는 통과시킴. `"error"` 를 넣은 항목은 `errored` 로 끝남. 즉 **배치로 돌리면 400 이 안 오므로, 동기 경로에서 잡히던 편집이 배치에서는 조용히 넘어감.**

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [thinking 블록의 세 가지 바인딩](./2026-10-12-preserved-thinking-bindings.md) | 그 문서의 재확인 과제 셋에 대한 답. 계정 생성일 기준과 적용 모델 수, 계정 바인딩 범위가 전부 그쪽 서술에서 바뀜 |
| [Claude Fable 5.1](../models/2026-09-01-claude-fable-5-1.md) | "앞 턴을 편집하면 400" 의 최초 기록. 그 문서가 남긴 "전체 계정 확대" 과제가 확대가 아닌 방식으로 닫힘 |
| [Claude Sonnet 5.5](../models/2026-09-28-claude-sonnet-5-5.md) | 같은 과제를 적어 둔 세 번째 문서. `between_tools` 를 쓰면 `block_binding` 자체를 못 쓰는 제약이 이제 모델 공통으로 서술됨 |
| [서버측 compaction](./2026-09-20-claude-api-compaction.md) | 임계값 compaction 이 검사를 통과하는 이유가 "모델이 읽는 것만 바뀜" 으로 명시됨 |
| [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md) | 걸리지 않는 항목 목록이 캐시 무효화 조건과 다름. `effort` 는 캐시를 깨지만 prefix check 에는 안 걸림 |

## 짚어야 할 것

- **문서 페이지 셋만 읽었고 직접 호출해 확인하지 않았음.** 모델별 결과 표, 에러 문언, `input_transformations` 모양은 전부 문서에 실린 것을 옮긴 것임
- **Fable 5.2 의 무조건 400 은 2026-11-09 모델 공개 쪽 사실이고 이 문서가 모델 페이지로 교차 확인한 것이 아님.** prefix check 페이지의 표에 적힌 값까지임
- **10-12 문서가 인용한 출력 토큰 증가 수치(세션당 한 번 2.5~20.1%, 매 턴 4.6~67.1%)를 이번에 읽은 세 페이지에서 찾지 못했음.** 현재 `drop_block` 비용 절은 숫자 없이 "자기 워크로드에서 평가를 돌려 보라"는 정성적 서술임. 그 수치가 다른 페이지로 옮겨갔는지는 **확인할 수 없었음.** 인용할 때 2026-10-12 시점 값이라는 것을 같이 적어야 함
- **계정 바인딩으로 버려진 블록의 과금 여부는 여전히 문서에 없음.** 통과한 블록이 과금된다는 문장과 `drop_block` 으로 버린 블록이 과금되지 않는다는 문장은 있는데, `organization_binding_mismatch` 쪽에는 같은 문장이 없음. 10-12 문서가 남긴 유보가 그대로 남음
- **"연결된 계정(linked account)" 의 정의도 여전히 없음.** 플랫폼별 계정 단위 표는 새로 생겼지만, 조직 간 어떤 관계가 연결로 인정되는지는 이 세 페이지에 없음
- `drop_block` 이 버리는 범위 서술이 10-12 문서와 다르게 읽힘. 지금 문서는 "invalid blocks" 를 버린다고 적고, 손으로 떼는 절차 쪽에서는 지목된 블록과 **그 뒤 모든** `thinking`·`redacted_thinking` 을 떼라고 적음. 둘이 같은 집합인지 아닌지는 문서 문언만으로 **갈라 읽을 수 없었음**
- 이 문서의 날짜는 **수집일**임. 세 페이지 모두 발행일이나 개정일 표기가 없어 변경 시점을 특정하지 못했음. 날짜로 잡히는 것은 Claude Code v2.1.336(2026-12-03)의 스킬 문구 수정 하나뿐임

## 유효기간

**2026-12-07 확인 기준**임. 모델별 결과 표는 **모델이 나올 때마다 줄이 늘어나는 종류**라 릴리스마다 낡음. 표를 고치려 들지 말고 [prefix checks 페이지](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks)의 outcomes 절을 다시 읽는 편이 빠름. 다시 볼 때 확인할 것 셋. **`thinking-binding-controls-2026-08-01` 이 베타를 벗어나 `input_transformations` 가 기본으로 오는지**, **"400 또는 무에러" 줄이 전부 400 으로 수렴했는지**(수렴하면 둘 다 처리하라는 이 문서의 결론이 단순해짐), 그리고 **Bedrock·Google managed 의 2026-08-31 조건이 없어졌는지**. 셋 다 [API 릴리스 노트](https://platform.claude.com/docs/en/release-notes/api)에서 preserved thinking 항목이 더 붙었는지로 먼저 잡힘.
