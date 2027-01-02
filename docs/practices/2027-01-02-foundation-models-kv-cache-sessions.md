---
title: 온디바이스 KV 캐시 최적화, Apple 이 세션 구조로 캐시를 지키는 법을 문서로 적음
source: https://developer.apple.com/documentation/foundationmodels/optimizing-key-value-caching-in-language-model-sessions
author: Apple
collected: 2027-01-02
tags: [apple, foundation-models, on-device-llm, kv-cache, prompt-caching, context-engineering, swift]
---

출처: [Optimizing key-value caching in language model sessions](https://developer.apple.com/documentation/foundationmodels/optimizing-key-value-caching-in-language-model-sessions) · [Composing dynamic sessions with instructions and profiles](https://developer.apple.com/documentation/foundationmodels/composing-dynamic-sessions-with-instructions-and-profiles) · [`prewarm(promptPrefix:)`](<https://developer.apple.com/documentation/foundationmodels/languagemodelsession/prewarm(promptprefix:)>) (본문은 문서 JSON 으로 받아 **2027-01-02 확인**)

## 요약

이 저장소가 두 군데에 미해결로 남겨 둔 질문에 1차 출처가 답한 문서임. [Foundation Models 실전](./2026-08-21-foundation-models-in-practice.md)은 "이런 문서가 따로 있음"이라고만 적었고, [iOS 27 · Xcode 27 정식 출시](../industry/2026-09-14-ios-27-ai-apis-shipped.md)는 **Dynamic Profiles 가 온디바이스 KV 캐시에 어떻게 걸리는지 알 수 없었음**이라고 적었음. 그 답이 여기 있음. 요지는 셋임. 첫째, 세션의 토큰 순서는 **instructions → 툴 정의 → 트랜스크립트**로 고정이고 **어느 위치의 토큰이 바뀌면 그 뒤가 전부 재계산**됨. 둘째, `DynamicInstructions` 의 body 는 **요청마다 다시 평가**되므로 조건부 항목을 body 맨 뒤에 두어야 하고, **프로필 전환은 prefix 전체를 갈아치우므로 의도적 리셋으로 취급**하라고 적음. 셋째, 저장한 트랜스크립트로 세션을 되살리면 **KV 캐시 없이 시작**해서 첫 호출에 트랜스크립트 전체를 다시 처리함. 그리고 문서가 직접 **"캐시를 어떻게 관리할지는 모델 제공자가 정한다"**고 적어, 이 모든 것이 보장이 아니라 **구조 권고**라는 점을 스스로 밝혀 둠.

## 토큰 순서가 규칙의 전부임

문서가 세션 콘텐츠의 배열 순서를 이렇게 적음.

> "A session typically arranges its content into a token sequence with a specific order, like instructions appearing at the top, tool definitions coming next, and then transcript entries follow at the end. Each cached value in the sequence depends on every token that precedes it. When a token changes at any position, the system recomputes the cached values from that point forward."

여기서 따라 나오는 게 둘임.

| 조작 | 캐시 결과 |
|---|---|
| `respond`·`stream` 으로 **끝에 덧붙이기** | 앞의 캐시 값이 전부 유효함. cache-friendly 라고 문서가 직접 적음 |
| **instructions 변경** | 툴 정의와 **트랜스크립트 전체**의 캐시가 무효화됨 |
| **트랜스크립트 깊숙한 곳 변경** | 그 뒤에 오는 값만 무효화됨 |

[Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md)가 클라우드 API 쪽에서 정리한 "prefix 앞쪽을 건드리면 그 뒤가 전부 날아간다"와 같은 규칙임. [Foundation Models framework utilities](../agents/2026-09-24-foundation-models-utilities.md)에서 Apple 이 스킬 주입 위치별로 캐시 영향을 표로 박아 둔 것도 같은 구조인데, 이 문서는 그것을 **프레임워크 전체의 일반 규칙**으로 올려 적음.

## 안정적인 prefix 를 세션 만들 때 확정하기

권고가 구체적임.

- `LanguageModelSession.init(profile:history:)` 로 **instructions 와 툴을 처음에 정의하고 세션 수명 동안 바꾸지 않음**
- 상호작용마다 달라지는 내용은 instructions 의 **앞이 아니라 뒤쪽**에 둠
- 첫 프롬프트가 오기 전에 `prewarm(promptPrefix:)` 로 prefix 를 미리 계산해 캐시에 올림

```swift
let session = LanguageModelSession(
    tools: [RecipeDatabaseTool()],
    instructions: """
        You are a helpful cooking assistant. Suggest recipes \
        based on available ingredients and dietary preferences.
        """
)

// Perform a key-value cache computation for the instructions, tools, and the
// provided prefix before sending the person's request.
session.prewarm(
    promptPrefix: "Suggest a recipe using"
)
```

`prewarm(promptPrefix:)` 자체는 **iOS 26.0** 부터 있던 API 고(tvOS·watchOS 만 27.0), 이 문서가 새로 붙인 것은 **언제 부르는가**임. 레퍼런스 쪽은 "사람이 텍스트 필드에 입력을 시작할 때" 같은 강한 신호가 있을 때 부르라고 적음.

⚠️ **권고 시간이 두 문서에서 갈림.** 이 가이드는 "at least one or two seconds in the future"라고 적고, `prewarm(promptPrefix:)` 레퍼런스는 "a window of at least 1 second"라고 적음. 하한이 1초인지 2초인지는 두 페이지로 확정할 수 없었음. 어느 쪽이든 **버튼을 누른 직후에 부르는 건 의미가 없다**는 결론은 같음.

## Dynamic Profiles 가 캐시에 걸리는 자리

[iOS 27 · Xcode 27 정식 출시](../industry/2026-09-14-ios-27-ai-apis-shipped.md)가 남긴 질문의 답임.

> "The framework re-evaluates a DynamicInstructions body before each model request. When the resolved instructions or tools change between turns the system updates the prefix and invalidates any cached values."

즉 `DynamicInstructions` 는 **턴마다 다시 평가되고**, 평가 결과가 달라지면 prefix 가 갱신됨. 프레임워크가 선언 순서대로 instructions 와 툴 정의를 평탄화하므로, body 에 먼저 적은 것이 토큰 시퀀스의 앞자리를 차지함. 그래서 권고가 **정적인 것을 위로, 조건부를 아래로**임.

```swift
struct PresentationInstructions: DynamicInstructions {
    var isEditingImage: Bool = false

    var body: some DynamicInstructions {
        // Static elements that are always present and cached across turns.
        Instructions {
            "You help create presentations."
        }
        ListSlidesTool()
        AddSlideTool()

        // Place a conditional at the end to minimize invalidation
        // when an event toggles it.
        if isEditingImage {
            ImageEditingInstructions()
        }
    }
}
```

프로필 전환에 대한 서술이 이 절에서 제일 중요함.

> "Switching from one profile to another typically changes the entire prefix — which invalidates the cache for the full transcript — so treat it as a deliberate reset."

**턴마다 프로필을 갈아끼우는 설계는 캐시를 매번 버리는 설계**라는 뜻임. 문서가 쓰는 표현이 "대화의 자연스러운 경계"인데, 실무로 옮기면 모드 전환 버튼이나 화면 전환처럼 사용자가 멈춤을 납득하는 지점에만 두라는 얘기임. `DynamicInstructions` 를 쓸 때 **툴 집합은 처음에 다 정의하고 바꾸지 말라**는 문장도 같이 붙어 있음.

## historyTransform 은 stateless 로

`LanguageModelSession.DynamicProfile.historyTransform(_:)` 에 붙이는 변환에 대해 문서가 선을 그음.

| 변환 종류 | 예 | 캐시 |
|---|---|---|
| stateless · **자리 유지 치환** | 히스토리에서 디버그 메타데이터만 제거 | 모델이 매번 **같은 토큰 시퀀스**를 보므로 캐시 일관성이 유지될 수 있음 |
| stateless · **항목 제거** | 최근 N개로 자르기 | 제거한 항목에 해당하는 캐시가 무효화됨 |
| stateful | `onResponse` 안에서 히스토리를 압축 | 턴마다 출력이 달라져 **원본 트랜스크립트가 그대로여도 무효화가 발생**함 |

마지막 행이 함정임. 문서 예제가 `history.count > 100` 일 때 `history.suffix(50)` 으로 줄이는 콜백인데, 이건 [Foundation Models framework utilities](../agents/2026-09-24-foundation-models-utilities.md)가 담고 있는 History 모디파이어류를 그대로 쓰면 빠지기 쉬운 형태임. **같은 입력에 같은 출력**이라는 조건을 만족하는지가 갈림길임.

## 트랜스크립트를 언제 줄일 것인가

여기 권고가 직관과 반대라 값어치가 있음.

- 컨텍스트 창이 **거의 찰 때까지 제거를 미루고**, 그다음에 **한 번의 작업으로 정리**함
- 턴마다 조금씩 다듬으면 중간을 반복해서 건드리게 되어 **무효화가 반복**되고 지연이 쌓임
- 잘라야 한다면 **최근 항목을 지우는 쪽이 앞쪽 항목을 고치는 쪽보다 쌈**
- 오래된 항목을 지워야 하면, 대화를 요약해서 **그 요약을 컨텍스트로 새 세션을 시작**하는 편을 권함
- 창을 넘기면 `LanguageModelError.contextSizeExceeded(_:)` 가 던져짐. 복구는 요약 후 `@SessionProperty` 로 히스토리에 접근해 `transcript` 를 갱신하는 것

[SelfCompact](./2026-06-22-self-compacting-agents.md)가 "요약 지시를 뒤에 append 해서 기존 KV 캐시를 살린다"로 정리한 것과 방향이 같음. [서버측 compaction](./2026-09-20-claude-api-compaction.md)이 클라우드 쪽에서 같은 문제를 API 기능으로 받은 것인데, 온디바이스에는 그런 기능이 없으니 **언제 한 번에 칠 것인가**를 앱이 직접 정해야 함.

## 저장한 트랜스크립트로 되살린 세션은 캐시가 비어 있음

실무에서 제일 크게 걸릴 항목임.

> "The session starts without a KV cache, so the model reprocesses the full transcript on the first call to respond(to:options:) or prewarm(promptPrefix:)."

재처리 지연이 **복원한 트랜스크립트 크기에 비례**한다고 문서가 적음. 그래서 권고가 둘임. 복원 직전에 `prewarm()` 을 불러 캐시를 미리 쌓기 시작하는 것, 그리고 저장된 트랜스크립트가 크면 **되살리기 전에 관련 항목만 남기고 줄이는 것**임.

"이어서 대화" 버튼을 붙인 앱이면 이 지점을 설계에 반영해야 함. 앱을 껐다 켜고 같은 대화를 여는 경로에서 첫 응답만 유독 느려지는 게 버그가 아니라 구조임.

## 트랜스크립트를 고치면 정확도가 같이 떨어짐

이 문서가 캐시 얘기만 하지 않는 지점임. 문서는 모델이 **없었던 정보와 있다가 지워진 정보를 구분할 방법이 없다**고 적고, 고장 유형 넷을 나열함.

| 유형 | 내용 |
|---|---|
| Hallucination | 잘려 나간 참조가 빈틈을 남겨, 모델이 그럴듯하지만 틀릴 수 있는 세부를 채움 |
| Lost constraints | 대화 초반에 세운 하드 요구사항이 조용히 사라져, 기본값으로 되돌아가거나 모순된 가정을 함 |
| State tracking errors | 앞선 행동의 증거가 없어 자기 위치를 잃고 반복·건너뜀·되돌림을 시작함 |
| Summary distortion | 요약이 앞선 결정의 뉘앙스를 벗겨 내, 모델이 결정을 잘못 대표하는 평평한 문장만 보게 됨 |

툴 변경에 대해서는 정확도 쪽 경고가 더 구체적임.

- **쓰던 툴을 제거하면** 트랜스크립트에 그 툴 이름과 출력을 가리키는 항목이 남아, 모델이 **정의에 없는 툴을 참조하는 기록**을 보게 됨. 제거할 거면 관련 출력도 같이 지우라고 적음
- **대화 후반에 새 툴을 추가하면** 모델이 앞선 턴의 패턴을 따라 **새 툴을 아예 쓰지 않을 수 있음**

`historyTransform` 으로 히스토리를 깎는 설계를 잡을 때, 비용 절감만 보고 들어가면 이 넷이 조용히 따라온다는 것이 이 절의 요지임. [자기개선 에이전트 루프의 7가지 규칙](./2026-08-10-self-improving-agent-loops.md)의 문제의식과 겹침. 잘라낸 쪽은 자기가 무엇을 모르는지 모름.

## 측정은 Instruments 로

Foundation Models instrument 가 asset 로드 시간, 토큰 수, 요청별 소요 시간을 보여 줌. 문서가 주는 지표 정의가 하나 있음.

> "Use the instrument to determine your cache hit rate by dividing the cached input tokens by the total input tokens. When this rate is low between turns, it signals that the system invalidated the cache and the model reprocessed the full prefix."

**캐시 히트율 = cached input tokens / total input tokens.** 턴 사이에서 이 값이 낮으면 prefix 를 통째로 다시 처리한 것임. [Cache diagnostics](./2026-09-23-prompt-cache-diagnostics.md)가 클라우드 API 쪽에서 캐시 미스 원인을 API 가 지목해 주는 걸 다뤘는데, 온디바이스에는 **원인 지목이 없고 비율만 있음.** 어디가 깨졌는지는 위 규칙으로 직접 좁혀야 함.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md) | KV 캐시의 원리와 prefix 규칙. 이 문서는 그 규칙을 Apple 프레임워크 API 에 대입한 것 |
| [Foundation Models framework utilities](../agents/2026-09-24-foundation-models-utilities.md) | 스킬 주입 위치별 캐시 영향 표. 같은 규칙의 패키지 단위 적용이고, 그 패키지의 History 모디파이어가 여기 stateless·stateful 구분에 걸림 |
| [Foundation Models 실전](./2026-08-21-foundation-models-in-practice.md) | 그 문서가 "이 문서가 따로 있음"이라고만 적고 넘어간 항목을 읽은 것 |
| [iOS 27 · Xcode 27 정식 출시](../industry/2026-09-14-ios-27-ai-apis-shipped.md) | Dynamic Profiles 가 온디바이스 KV 캐시에 어떻게 걸리는지를 미해결로 남겼고, 그 답이 여기 있음 |
| [SelfCompact](./2026-06-22-self-compacting-agents.md) | 언제 요약할지를 정하는 문제. 이쪽 권고는 "거의 찰 때까지 미루고 한 번에" |
| [서버측 compaction](./2026-09-20-claude-api-compaction.md) | 같은 문제를 클라우드는 API 기능으로 받음. 온디바이스에는 없음 |
| [Cache diagnostics](./2026-09-23-prompt-cache-diagnostics.md) | 캐시 미스 원인 진단. 온디바이스는 히트율만 주고 원인은 안 줌 |

## 짚어야 할 것

- **문서가 보장을 하지 않음.** 첫 단락이 "it's up to the model provider to determine how they manage the cache"라고 직접 적음. 즉 여기 적힌 건 캐시를 **깨지지 않게 하는 구조 권고**이지 캐시가 유지된다는 약속이 아님. 온디바이스 시스템 모델이 아닌 `LanguageModel` 구현체를 꽂으면 규칙이 달라질 수 있음
- **수치가 하나도 없음.** "몇 % 빨라진다", "토큰을 얼마나 아낀다" 류의 값이 원문에 전혀 없음. 유일한 정량 항목이 캐시 히트율 계산식임. 이 문서를 근거로 절감률을 말할 수 없음
- **핵심 그림 둘을 읽지 못했음.** Turn 1~3 의 캐시 재사용과 무효화를 보여 주는 3열 다이어그램 두 개가 본문에 있는데 이미지라 텍스트로 확인 불가고, 문서 JSON 의 alt 텍스트도 중간에 잘려 있음("A three-column diagram showing key-value cache reuse across Turn 1, Turn 2,"). 표로 옮긴 위 내용은 **산문 서술에서만** 확보한 것임
- **prewarm 하한이 1초인지 2초인지 확정하지 못했음.** 위에 적은 대로 두 페이지가 다르게 적음
- **발행일이 없음.** Apple 문서 페이지라 `published` 를 확인할 수 없어 수집일을 씀. 언제 쓰인 절인지, iOS 27.x 중 어느 시점에 갱신됐는지는 페이지가 밝히지 않음
- **API 가용성만 확인했고 동작을 실측하지 않았음.** `DynamicInstructions`, `init(profile:history:)`, `historyTransform(_:)`, `contextSizeExceeded(_:)` 가 **iOS 27.0 이상이고 beta 표시가 없다**는 것까지는 문서 JSON 의 플랫폼 메타데이터로 확인했음. 실제로 캐시가 문서 서술대로 도는지는 Instruments 로 재 봐야 알 수 있음
- 원문 본문에 지시문·명령문 형태로 독자나 모델을 조종하려는 문장은 없었음

## 유효기간

**2027-01-02 확인 기준**임. API 시그니처와 가용성은 iOS 27 사이클 동안 안정적일 가능성이 크지만, 이 페이지는 릴리스 노트가 아니라 **갱신 시점을 밝히지 않는 가이드**라 문장이 조용히 바뀔 수 있음. 다시 볼 때는 [Foundation Models updates](https://developer.apple.com/documentation/updates/foundationmodels)로 프레임워크 변경을 먼저 보고, 이 페이지는 **`DynamicInstructions` 와 프로필 전환 절**만 다시 읽으면 대부분 잡힘. 위에 미확인으로 남긴 둘(다이어그램 두 장의 내용, prewarm 하한)은 문서가 아니라 Instruments 실측으로 닫는 편이 빠름.
