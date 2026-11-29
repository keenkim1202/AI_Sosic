---
title: MLX Swift LM, HuggingFace 모델을 LanguageModelSession 에 꽂는 경로의 실물
source: https://github.com/ml-explore/mlx-swift-lm
collected: 2026-11-29
tags: [apple, foundation-models, on-device-llm, mlx, swift, ios, opensource]
---

출처: [ml-explore/mlx-swift-lm](https://github.com/ml-explore/mlx-swift-lm) (README · `Libraries/MLXFoundationModels/README.md` · `Libraries/MLXGuidedGeneration/README.md` · `Package.swift` 직접 확인, 2026-11-29) · [Foundation Models updates](https://developer.apple.com/documentation/updates/foundationmodels) (June 2026 절이 이 저장소를 지목함)

## 요약

이 저장소가 [Apple의 2026 AI 플랫폼](../industry/2026-06-08-apple-ai-platform-for-ios.md)에서 **MLXLanguageModel** 이라는 이름 하나로만 적어둔 것의 실물임. Apple 의 Foundation Models 갱신 페이지가 "온디바이스 모델을 Foundation Models 프레임워크에 붙이려면 이것을 쓰라"고 1차 문서에서 직접 지목하는데, **저장소 소유는 Apple 조직이 아니라 `ml-explore` 이고 라이선스는 MIT** 임. 브리지는 `MLXFoundationModels` 라이브러리 하나이고, `#huggingFaceLanguageModel` 매크로로 `MLXLanguageModel` 을 만들어 `LanguageModelSession(model:)` 에 넘기면 기존 Foundation Models 코드가 그대로 돈다고 적음.

읽을 값어치가 가장 큰 부분은 "몇 줄이면 드롭인" 이라는 발표 서술이 실제로는 어디서 갈리는지 둘임. 첫째, **모델이 무엇을 할 수 있는지를 `capabilities:` 로 손으로 선언해야 하고 기본값이 `[.guidedGeneration]` 하나뿐임.** 어댑터는 모델 id 로 능력을 추론하지 않고, 선언을 넘어서는 요청은 런타임 에러로 떨어짐. 둘째, **가이드 생성을 쓰면 응답 스키마가 시스템 프롬프트에 자동으로 들어감.** 온디바이스 컨텍스트가 좁은 환경에서 이것이 바로 비용이 되고, 끄는 플래그가 따로 있음.

배포 타깃 쪽 결론도 하나 나옴. 브리지는 **iOS/macOS/visionOS 27.0 SDK** 를 요구하지만, 스키마 강제 출력을 담당하는 `MLXGuidedGeneration` 은 **macOS 14 / iOS 17 부터 단독으로 동작**함. 최소 타깃이 낮아서 Foundation Models 를 못 쓰는 앱도 구조화 출력만은 가져갈 수 있다는 뜻임.

## 기본 정보

`gh api repos/ml-explore/mlx-swift-lm` 로 **2026-11-29** 에 받은 값과 `Package.swift` 를 대조한 것임.

| 항목 | 값 |
|---|---|
| 소유 조직 | **`ml-explore`**. `apple` 조직이 아님 |
| 라이선스 | **MIT** |
| stars / forks | **885** / 477 |
| open issues | **148** |
| 저장소 생성 | 2025-10-02 |
| 마지막 푸시 | **2026-11-26** |
| 최신 릴리스 | **`3.33.0`** (2026-11-17). 그 앞은 `3.32.3`(2026-09-30), `3.31.4`(2026-06-30) |
| README 설치 핀 | **`.upToNextMinor(from: "3.32.3")`**. 최신 릴리스보다 한 마이너 아래임 |
| 주 언어 | Swift **9,050,946** 바이트, C++ 884,219, Python 50,989 |
| 툴체인 | swift-tools-version **6.2** |
| 플랫폼 요건 | 패키지 전체는 **macOS 14 / iOS 17 / tvOS 17 / visionOS 1**. 브리지만 **27.0 SDK** |
| 공개 라이브러리 | **11개**. `MLXLLM`, `MLXVLM`, `MLXLMCommon`, `MLXEmbedders`, `MLXRerankers`, `MLXHuggingFace`, `MLXFoundationModels`, `MLXGuidedGeneration`, `MLXScriptedLM`, `BenchmarkHelpers`, `IntegrationTestHelpers` |
| SwiftPM trait | **`FoundationModelsIntegration`** 하나. 기본 켜짐 |

`main` 이 **3.x 메이저**이고, README 가 토크나이저·다운로더 패키지를 분리하면서 파괴 변경이 들어갔다고 머리에 경고로 달아 둠. 아래 코드 서술은 전부 `main` 의 README 기준임.

## 브리지는 라이브러리 하나임

`MLXFoundationModels` 가 Apple 의 `FoundationModels.LanguageModel` 을 구현하고, 그 산출물이 `MLXLanguageModel` 임. 문서가 이것을 **`SystemLanguageModel` 의 대응물**로 설명함.

```swift
if #available(iOS 27.0, macOS 27.0, visionOS 27.0, *) {
    let model = #huggingFaceLanguageModel(
        configuration: LLMRegistry.qwen3_0_6b_4bit,
        capabilities: [.reasoning])
    let session = LanguageModelSession(model: model)
}
```

매크로가 하는 일은 `weightsLocation:` 과 `load:` 두 파라미터를 합성하는 것뿐임. HuggingFace 다운로드와 토크나이저 로딩이 거기 들어감. 직접 초기화를 쓰면 **가중치를 자기 디스크 경로로 지정하거나 다운로더·토크나이저를 다른 것으로 교체**할 수 있고, 그 쪽이 앱 번들에 가중치를 넣어 내보내는 경로임.

[Foundation Models 실전](../practices/2026-08-21-foundation-models-in-practice.md)이 `LanguageModel`, `LanguageModelExecutor`, `LanguageModelExecutorGenerationRequest` 를 **타입 이름까지만 확인한 상태**로 남겨 뒀음. `Package.swift` 의 trait 주석이 그중 둘의 실제 사용례를 보여줌. trait 를 끄면 `MLXLanguageModel` 과 **`MLXLanguageModel.Executor`** 가 함께 사라진다고 적혀 있어서, 프로바이더 구현이 모델 타입과 실행기 타입 한 쌍으로 간다는 것이 여기서 확인됨.

## capabilities 를 손으로 선언해야 함

이 절이 이 저장소를 읽어야 하는 이유임. 문서가 **선언은 명시적이고, 어댑터는 모델 id 에서 능력을 추론하지 않으며, 기본값은 `[.guidedGeneration]`** 이라고 적음. 선언을 초과하는 요청은 타입이 있는 에러로 실패함.

| 능력 | 켜지는 것 |
|---|---|
| `.guidedGeneration` | 문법으로 제약된 출력. `respond(to:schema:)` 에 `GenerationSchema` 를, `respond(to:generating:)` 에 `@Generable` 타입을 넘기면 결과가 항상 스키마에 맞음 |
| `.toolCalling` | Swift `Tool` 을 모델에 노출 |
| `.reasoning` | 추론 트레이스를 내보내는 thinking 계열 모델 구동 |
| `.vision` | 이미지 입력 수용 |

실무에서 이게 뜻하는 것은 **모델 교체가 한 줄이 아니라 두 줄**이라는 것임. `configuration:` 을 바꿀 때 `capabilities:` 도 같이 맞춰야 하고, 그 짝이 틀렸다는 것은 컴파일이 아니라 실행 중에 드러남. [Apple의 2026 AI 플랫폼](../industry/2026-06-08-apple-ai-platform-for-ios.md)이 "파인튜닝한 자체 모델을 Apple 기본 모델 자리에 끼워 넣는 게 코드 몇 줄"이라고 요약한 지점에 붙는 조건이 이것임. 끼워 넣는 코드는 실제로 몇 줄이고, 대신 **모델의 능력 목록을 사람이 알고 있어야 함.**

`MLXLanguageModel` 은 `availability` 프로퍼티로 `.available`, `.downloading`, `.unavailable(...)` 을 내놓음. 가중치를 런타임에 내려받는 경로라서 `SystemLanguageModel` 과 달리 **다운로드 중이라는 상태가 가용성에 들어와 있음.** UI 를 붙일 때 이 세 가지를 다 받아야 함.

## 스키마가 시스템 프롬프트로 들어감

가이드 생성 중에 `MLXLanguageModel` 은 응답 스키마를 `@Guide` 설명까지 포함해 **세션의 시스템 프롬프트에 추가함.** 문법 제약은 어느 쪽이든 구조를 강제하지만, 스키마를 직접 넣으면 모델이 각 속성의 용도를 알게 된다는 설명임. 끄는 방법은 `includeSchemaInPrompt: false` 임.

문서가 끄는 것을 고려할 조건 셋을 적어 둠.

- 스키마가 모델 컨텍스트에 비해 큼. **가이드 요청마다 스키마 JSON 전체가 실리고, 첫 토큰 전 prefill 시간도 같이 늘어남**
- 지시문이나 프롬프트가 이미 응답 형태를 서술하고 있음
- 트랜스크립트 안의 문구나 위치를 직접 통제하고 싶음. 한 세션에서 서로 다른 스키마를 여러 개 쓰는 경우가 예로 들려 있음

여기가 이 저장소의 [Foundation Models 실전](../practices/2026-08-21-foundation-models-in-practice.md)과 정면으로 만나는 자리임. 그 문서의 결론이 **설계의 첫 분기점은 모델 성능이 아니라 컨텍스트 윈도우**이고 한국어는 대략 한 글자가 한 토큰이라는 것이었음. `@Generable` 타입에 `@Guide` 설명을 한국어로 붙여 두면 **그 설명이 매 가이드 요청마다 시스템 프롬프트에 실림.** 1B~4B 급 4비트 양자화 모델을 온디바이스로 돌리는 구성에서 이것은 측정해야 하는 비용이고, 측정 수단은 [Foundation Models framework utilities](./2026-09-24-foundation-models-utilities.md)가 정리한 토큰 카운팅 쪽임.

그리고 방향이 [Foundation Models framework utilities](./2026-09-24-foundation-models-utilities.md)가 Apple 문서에서 뽑아낸 결론과 같음. 스킬을 `instructions` 로 넣으면 KV 캐시가 통째로 날아가고 `prompt` 로 넣으면 안 깨진다는 것이었는데, 스키마를 시스템 프롬프트에 매 요청 싣는 것도 **프리픽스 앞쪽을 건드리는 행위**임. 스키마가 세션 내내 같다면 캐시 관점에서는 안정적이지만, 한 세션에서 스키마를 바꿔 가며 쓰면 그때마다 앞쪽이 달라짐. 이 저장소의 [코딩 에이전트의 프롬프트 캐시](./2026-07-22-prompt-caching-in-agents.md)가 정리한 prefix 무효화가 그대로 적용되는 모양인데, **MLX 로컬 추론에서 KV 캐시 재사용이 실제로 어떻게 처리되는지는 이 문서들로 확인할 수 없었음.**

## trait 하나로 배포 타깃이 갈림

`FoundationModelsIntegration` 이 패키지의 유일한 trait 이고 기본으로 켜져 있음. 브리지는 trait 와 SDK **둘 다** 충족해야 들어오고, 아니면 `MLXFoundationModels` 는 빈 모듈로 컴파일됨.

| trait | SDK | 얻는 것 |
|---|---|---|
| 켜짐(기본) | 27.0 | `FoundationModels.LanguageModel` 로 가는 `MLXLanguageModel` 어댑터 전체 |
| 켜짐(기본) | 더 낮음 | 없음. 어댑터와 다운로드 진행 observable 이 컴파일에서 빠짐 |
| 꺼짐(`.disableDefaultTraits`) | 아무거나 | 없음. iOS 17 세대 소비자가 어댑터 없이 `MLXLLM` / `MLXLMCommon` 만 쓰는 구성 |

**최소 타깃이 iOS 27 미만이면 trait 를 끄는 쪽이 정직한 선택임.** 켜 둔 채로 낮은 SDK 에서 빌드하면 에러가 아니라 빈 모듈이 되므로, "붙였는데 타입이 없다"는 형태로 드러남. 조건부 컴파일을 쓰는 코드라면 더 늦게 드러남.

그런데 trait 를 끈 구성에서도 가져갈 수 있는 것이 하나 있음. `MLXGuidedGeneration` 이 **macOS 14 / iOS 17 이상에서 아무 MLX 모델에나 단독으로 동작**하고, JSON Schema·EBNF·XGrammar structural tag 를 받아 **디코딩 스텝마다 토큰 로짓을 마스킹**해 구조적으로 유효한 출력만 내놓음. Foundation Models 도 iOS 27 도 필요 없음.

정리하면 선택지가 이렇게 갈림.

- 최소 타깃 **iOS 27 이상**: 브리지를 켜고 `@Generable` 과 `LanguageModelSession` 을 그대로 씀. 백엔드 교체 지점이 세션 생성 한 줄
- 최소 타깃 **iOS 17~26**: trait 를 끄고 `MLXLLM` + `MLXGuidedGeneration` 으로 **스키마 강제 출력만** 가져감. Foundation Models API 표면은 포기
- 둘 다 지원: 가용성 분기를 넣되, **스키마 정의를 `@Generable` 타입과 JSON Schema 문자열로 두 번 적게 됨.** 이 저장소 문서에 그 중복을 줄이는 방법은 없었음

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Apple의 2026 AI 플랫폼](../industry/2026-06-08-apple-ai-platform-for-ios.md) | `MLXLanguageModel` 을 이름으로만 적어둔 자리의 실물. "코드 몇 줄" 에 `capabilities:` 선언과 27.0 SDK 조건이 붙음 |
| [Foundation Models 실전](../practices/2026-08-21-foundation-models-in-practice.md) | `LanguageModelExecutor` 를 타입 이름까지만 확인해 둔 지점. trait 주석이 `MLXLanguageModel.Executor` 로 그 짝을 보여줌. 컨텍스트 윈도우 결론에 스키마 주입 비용이 붙음 |
| [Claude for Foundation Models](./2026-10-25-claude-for-foundation-models.md) | 같은 `LanguageModel` 프로토콜의 다른 구현. 그쪽은 원격 API 와 App Attest, 이쪽은 로컬 가중치와 다운로드 상태 |
| [Foundation Models framework utilities](./2026-09-24-foundation-models-utilities.md) | Apple 1차 패키지 쪽. 시스템 프롬프트에 무엇을 싣는지가 캐시와 컨텍스트를 가른다는 결론이 같은 방향 |
| [Core AI 모델 배포](../practices/2026-10-07-core-ai-model-deployment.md) | 같은 갱신 페이지가 나란히 지목하는 `apple/coreai-models` 쪽 경로. 그 문서가 "모델 레지스트리의 내용은 확인하지 않았음" 으로 남긴 자리의 MLX 측 대응 |
| [iOS 27.2 Foundation Models GA](../industry/2026-10-26-ios-27-2-foundation-models-ga.md) | 갱신 페이지의 June 2026 절이 오픈소스 항목으로 `CoreAILanguageModel`·`MLXLanguageModel` 을 담고 있다고 확인해 둔 지점 |
| [코딩 에이전트의 프롬프트 캐시](./2026-07-22-prompt-caching-in-agents.md) | prefix 앞쪽을 건드리면 뒤가 무효가 된다는 원리. 스키마를 세션 중간에 바꾸는 구성이 그 자리에 들어감 |

## 짚어야 할 것

- **Apple 1차 문서가 지목하지만 Apple 소유 저장소가 아님.** 갱신 페이지는 `apple/coreai-models`(BSD-3-Clause)와 `ml-explore/mlx-swift-lm`(MIT)을 한 문장에 나란히 적는데 소유 조직과 라이선스가 다름. Apple 의 지원 범위나 수명 보장에 대한 서술은 README 와 갱신 페이지 어느 쪽에도 없었음. [Foundation Models framework utilities](./2026-09-24-foundation-models-utilities.md)가 이슈 창구를 Apple Developer Forums 로 안내하는 것과 달리 이 저장소는 GitHub Issues 와 PR 로만 안내함
- **README 설치 예제의 핀이 최신 릴리스보다 낮음.** 예제는 `.upToNextMinor(from: "3.32.3")` 인데 최신 릴리스는 `3.33.0`(2026-11-17)임. `upToNextMinor` 는 3.33 을 집어오지 않으므로, 예제를 그대로 붙이면 3.32.x 에 머무름. 같은 종류의 어긋남을 [Foundation Models framework utilities](./2026-09-24-foundation-models-utilities.md)에서도 봤음
- **위 코드와 표는 전부 `main` 브랜치 문서 기준임.** `main` 이 3.x 메이저이고 파괴 변경이 들어갔다고 README 머리에 적혀 있으므로, `3.32.3` 태그에서 같은 매크로 이름과 같은 `capabilities` 목록인지는 **확인하지 않았음**
- **capabilities 를 초과했을 때 나는 에러의 타입 이름을 확인할 수 없었음.** 문서는 "a typed error" 까지만 적고 타입을 명시하지 않음
- **4,800개 모델이라는 수치는 이 저장소 문서에 없음.** [Apple의 2026 AI 플랫폼](../industry/2026-06-08-apple-ai-platform-for-ios.md)이 적은 그 숫자는 2차 출처 인용이었고 여기서 확인되지 않음. `LLMRegistry` 의 실제 항목 수는 이 문서에서 세지 않았음. README 예제에 등장하는 것은 `gemma3_1B_qat_4bit` 와 `qwen3_0_6b_4bit` 둘뿐임
- **성능 수치가 하나도 없음.** 토큰 생성 속도, 메모리 사용량, 가중치 다운로드 크기 모두 README 에 없음. 기기 메모리 구간별로 어느 모델이 올라가는지는 직접 재야 함
- `.unavailable(...)` 의 연관값 목록과 `MLXDownloadProgress` observable 의 표면은 **확인할 수 없었음**
- README 가 링크하는 WWDC26 세션 영상("Bring an LLM provider to the Foundation Models framework")은 **보지 않았음.** 이 저장소의 [Apple의 2026 AI 플랫폼](../industry/2026-06-08-apple-ai-platform-for-ios.md)도 같은 세션을 제목까지만 확인한 상태로 남겨 뒀음
- 저장소 문서에 **읽는 쪽에게 지시를 내리려는 문장은 없었음.** 명령문은 전부 설치·사용 안내임

## 유효기간

**2026-11-29 확인 기준이고 `main` 브랜치 문서와 릴리스 `3.33.0` 시점임.** stars 와 이슈 수는 며칠 단위로 낡으므로 표를 고치지 말고 `gh api repos/ml-explore/mlx-swift-lm` 로 다시 받을 것. 다시 볼 때 확인할 것 넷. **README 설치 핀이 `3.33` 이상으로 올라갔는지**, **`capabilities` 목록에 항목이 추가됐는지**(추가되면 모델 교체 시 맞춰야 하는 짝이 늘어남), **`includeSchemaInPrompt` 의 기본값이 바뀌었는지**, 그리고 **Apple 의 [Foundation Models updates](https://developer.apple.com/documentation/updates/foundationmodels) 에 June 2026 뒤로 절이 생겨 지목하는 저장소가 달라졌는지.** 마지막 항목은 2026-11-29 기준으로 그 페이지의 최신 절이 여전히 **June 2026** 이고, iOS 27.2 나 27.3 절은 없음.
