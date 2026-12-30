---
title: Entity card snippets, Siri AI가 그리는 카드는 인텐트 결과가 아니라 엔티티에 붙음
source: https://developer.apple.com/documentation/updates/appintents
author: Apple
collected: 2026-12-30
tags: [apple, ios, app-intents, siri, swift, on-device-llm]
---

출처: [App Intents updates](https://developer.apple.com/documentation/updates/appintents) · [`SnippetRepresentableEntity`](https://developer.apple.com/documentation/appintents/snippetrepresentableentity) · [`CardSnippet`](https://developer.apple.com/documentation/appintents/cardsnippet) · [`init(supportedFamilies:content:)`](<https://developer.apple.com/documentation/appintents/cardsnippet/init(supportedfamilies:content:)>) · [`CardSnippetFamily`](https://developer.apple.com/documentation/appintents/cardsnippetfamily) · [`CardSnippetContext`](https://developer.apple.com/documentation/appintents/cardsnippetcontext) · [`EntitySnippetContent`](https://developer.apple.com/documentation/appintents/entitysnippetcontent) · [`SnippetIntent`](https://developer.apple.com/documentation/appintents/snippetintent) · [Displaying static and interactive snippets](https://developer.apple.com/documentation/appintents/displaying-static-and-interactive-snippets) · [Siri AI Developer Preview](https://developer.apple.com/documentation/appintents/siri-ai-developer-preview) · [iOS & iPadOS 27.3 Release Notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27_3-release-notes) · [Releases](https://developer.apple.com/news/releases/) (전부 **2026-12-30 확인**. 문서 페이지는 자바스크립트로 렌더링되므로 같은 경로의 `/tutorials/data/...json` 으로 본문과 Availability 를 받았고, 릴리스 날짜는 [releases.rss](https://developer.apple.com/news/releases/rss/releases.rss) 의 `pubDate` 기준임)

## 요약

[App Intents Testing](./2026-10-05-app-intents-testing-and-onscreen-context.md)이 유효기간에 **"App Intents 갱신 내역에 2026-09 이후 묶음이 생겼는지"**를 다시 볼 항목으로 적어뒀는데, 생겼음. **2026-06 이후 처음으로 `2026-12` 묶음**이 붙었고 거기 들어온 것 중 이 저장소에 걸리는 게 하나 있음. **엔티티에 직접 붙는 카드 스니펫**임. `SnippetRepresentableEntity`, `CardSnippet`, `CardSnippetFamily`, `EntitySnippetContent` 넷이 전부 **27.3 도입**으로 표시돼 있고, iOS·iPadOS·macOS·tvOS·visionOS·watchOS·Mac Catalyst **일곱 플랫폼 전부 동시**임. 27.3 은 **2026-12-14** 에 정식으로 나갔음.

전환의 핵심은 붙는 자리임. 기존 `SnippetIntent`(**26.0**)는 **인텐트가 자기 실행 결과로** 뷰를 돌려주는 구조인데, 새 경로는 **엔티티 타입이 자기 표현을 들고 다니는** 구조라 인텐트를 거치지 않아도 시스템이 그 엔티티를 꺼낼 때마다 쓸 수 있음. 왜 이게 필요했는지는 스니펫 문서가 한 줄로 박아둠. **Siri AI 가 인텐트를 호출할 때는 `IntentDialog`나 `ShowsSnippetView`를 안 띄울 수 있음.** 즉 인텐트 결과에 매단 뷰는 Siri AI 경로에서 보장되지 않고, 보장되는 쪽이 엔티티 카드임.

대가는 **정적 아카이브**임. 시스템이 뷰를 **미리 렌더해 SwiftUI 뷰 아카이브로 저장**하고 **앱이 떠 있지 않을 때도** 그걸 씀. 그래서 비동기로 만드는 데이터는 못 쓰고, 지원하지 않는 family 를 요구받으면 카드 대신 엔티티의 `DisplayRepresentation` 으로 떨어짐.

## 무엇이 27.3 에 들어왔나

심볼 페이지의 Availability 표시를 그대로 옮긴 것임. 플랫폼별 값이 전부 같아서 한 칸으로 합쳤음.

| 심볼 | 종류 | 도입 |
|---|---|---|
| `SnippetRepresentableEntity` | protocol | **27.3** |
| `SnippetRepresentableEntity.snippet` | type property | **27.3** |
| `EntitySnippetContent` | protocol | **27.3** |
| `CardSnippet` | struct | **27.3** |
| `CardSnippet.init(supportedFamilies:content:)` | init | **27.3** |
| `CardSnippetFamily` | struct | **27.3** |
| `CardSnippetFamily.standard` | type property | **27.3** |
| `CardSnippetFamily.compact` | type property | **27.3** |
| `CardSnippetContext` | struct | **27.0** |
| `SnippetIntent` | protocol | **26.0** |

`CardSnippetContext` 만 **27.0** 인 것이 눈에 걸림. 렌더링 환경을 넘겨주는 컨텍스트 타입은 27.0 에 이미 있었고, **이번에 생긴 것은 그 컨텍스트를 받아 엔티티를 그리는 경로**라는 뜻으로 읽힘. 다만 27.0 의 `CardSnippetContext` 를 그때 무엇이 쓰고 있었는지는 **확인하지 못했음.**

도입 버전이 27.3 인데 **iOS 27.3 릴리스 노트에는 이 API 가 없음.** 27.3 노트의 App Intents 절에 올라온 것은 Video 스키마 도메인 공개와 `authenticationPolicy` 관련 수정 둘뿐이고, 카드 스니펫은 **갱신 내역 페이지와 심볼 페이지에만** 있음. [iOS 27.2 Foundation Models 정식](../industry/2026-10-26-ios-27-2-foundation-models-ga.md)이 "낡는 것은 갱신 페이지의 공백"이라고 적어둔 지점의 반대 사례임. 이번에는 갱신 페이지가 채워지고 릴리스 노트가 비었음.

## 스니펫이 인텐트에서 엔티티로 옮겨감

둘은 대체재가 아니라 층이 다름. 표로 가르면 이렇게 됨.

| | `SnippetIntent` (26.0) | `SnippetRepresentableEntity` (27.3) |
|---|---|---|
| 붙는 자리 | 인텐트의 `perform()` 반환 | 엔티티 타입의 `static var snippet` |
| 트리거 | 그 인텐트를 실행할 때 | 시스템이 그 엔티티를 보여줘야 할 때 |
| 렌더 시점 | 실행 시점, `reload()`로 갱신 | **미리 렌더해 아카이브** |
| 상태 변화 | `perform()`을 다시 불러 새 상태 반영 | 아카이브 교체로만 반영 |
| Siri AI 경로 | **안 띄울 수 있음**(문서 명시) | Siri 가 커스텀 콘텐츠를 보여주는 경로로 지목됨 |

문서가 직접 적은 문장 둘을 그대로 둠. 스니펫 문서 쪽.

> "When someone performs an action with Siri AI that invokes your app intent, the system might not display [IntentDialog] or [ShowsSnippetView]."

개발자 프리뷰 페이지 쪽.

> "Siri displays custom content a person requests in card snippets that you provide. The card snippets include the requested information and use your custom views to show your app's branding and personality."

**판단.** 인텐트 결과에 공들여 붙여둔 인터랙티브 스니펫이 Siri AI 대화에서는 안 나올 수 있다는 것이고, 거기 쓰던 뷰를 그대로 엔티티 쪽으로 옮길 수도 없음. 아카이브 제약 때문에 **같은 뷰를 재사용하려면 비동기 로딩과 상태 의존을 걷어내야** 함. 위젯·Live Activity 뷰를 재사용하라던 `SnippetIntent` 쪽 권고가 여기서는 절반만 성립함.

## 정적 아카이브라는 제약

`CardSnippet` 과 `SnippetRepresentableEntity` 양쪽 페이지에 같은 문단이 반복돼 있음. 중복해 둔 것 자체가 강조로 보임.

> "The system renders snippets in advance and stores your views in a static archive it can use at any time, including when your app isn't running."

여기서 따라 나오는 실무 규칙이 셋임.

- **뷰는 텍스트와 이미지 위주의 정적 콘텐츠로 만듦.** 나중에 내용을 동적으로 바꿀 수 없음
- **엔티티에 즉시 들어 있지 않은 데이터는 뷰를 돌려주기 전에 준비함.** 커스텀 이미지를 만들어야 하면 미리 만들어 둠
- **준비는 동기로 함.** 문서 표현으로 비동기로 만들면 **"it likely won't be available in time"**

인터랙션은 한 가지 방법만 열려 있음. **SwiftUI `Button`·`Toggle` 을 앱 인텐트로 초기화**해 넣는 것. 누르면 시스템이 그 인텐트를 돌리고, 끝난 뒤 **스니펫의 뷰 아카이브를 새로 생성**함. 즉 상태 갱신이 "뷰를 다시 그린다"가 아니라 "아카이브를 다시 굽는다"임.

문서에 실린 형태는 이렇음.

```swift
extension PhotoEntity: SnippetRepresentableEntity {
    static var snippet: some EntitySnippetContent<Self> {
        CardSnippet(supportedFamilies: [.standard]) { photo, context in
            PhotoCardView(photo: photo)
        }
    }
}
```

클로저가 받는 둘은 **엔티티 인스턴스**와 `CardSnippetContext` 임. 컨텍스트에는 `family` 하나만 들어 있고, 색상 구성이나 로케일은 **거기서 꺼내는 게 아니라 SwiftUI 환경값에서 꺼내라**고 적혀 있음. 아카이브가 언제 구워질지 모르는 구조라 환경 의존을 뷰 쪽에 남겨두는 설계로 보임.

## family 는 둘, 못 맞추면 카드가 아니라 텍스트로 떨어짐

| family | 문서가 드는 상황 |
|---|---|
| `standard` | iPhone 처럼 내용을 보여줄 공간이 충분한 맥락 |
| `compact` | **Apple Watch** 처럼 공간이 거의 없는 맥락. 세부를 줄인 카드 |

고르는 쪽은 앱이 아니라 시스템임. `supportedFamilies` 로 **지원 목록을 신고**하면 시스템이 그중에서 필요한 것을 요구함. 여기 걸리는 줄이 하나 있음.

> "If your snippet doesn't support a requested family, the system shows the content from your entity's display representation instead of the archived view."

**`[.standard]` 만 적어두면 워치 맥락에서는 카드가 통째로 안 나오고 `DisplayRepresentation` 문자열로 떨어진다는 뜻임.** 커스텀 뷰를 붙였는데 기기에 따라 안 보인다는 신고가 나올 자리고, 디버깅할 때 가장 먼저 볼 곳이기도 함. 한 클로저에서 둘을 다 그리는 형태는 문서 예시가 `context.family` 로 가름.

```swift
CardSnippet(supportedFamilies: [.standard]) { recipe, context in
   switch context.family {
       case .standard:
            LargeRecipeCardView(recipe: recipe)
        default:
            RecipeCardView(recipe: recipe)
    }
}
```

문서 예시 자체가 `supportedFamilies` 에는 `.standard` 하나만 넣고 `switch` 에는 `default` 를 둔 형태라, **신고하지 않은 family 가 클로저에 들어올 수 있다는 것인지 방어 코드인지는 이 페이지만으로 확인할 수 없었음.**

## 개발자 프리뷰 안인지 밖인지가 문서에서 갈림

이게 배포 판단에 직접 걸리는 지점이라 따로 가름. 세 페이지의 서술이 한쪽으로 모이지 않음.

| 근거 | 읽히는 결론 |
|---|---|
| 갱신 내역이 카드 스니펫을 **`General`** 아래 둠. `Siri AI Developer Preview` 절은 따로 있고 거기엔 없음 | 프리뷰와 무관한 일반 API |
| 개발자 프리뷰 페이지가 "Siri 가 커스텀 콘텐츠를 카드 스니펫으로 보여준다"며 `CardSnippet` 으로 보냄 | 프리뷰 기능의 표시 경로 |
| 같은 페이지가 **"앱스토어·외부 TestFlight 빌드에서도 넣어둬도 되는 API"** 로 열거한 것은 `ToolIntent`·`GenerableEntity`·`IntentAuthenticationPolicy` **셋뿐**이고 카드 스니펫은 그 목록에 없음 | 목록 밖이라 판단 불가 |

**판단.** 갱신 내역의 배치와 심볼 페이지에 프리뷰 언급이 없다는 점을 보면 일반 API 로 읽는 쪽이 맞아 보이지만, **앱스토어 빌드에서 Siri 가 실제로 이 카드를 그리는 조건은 문서로 확인되지 않았음.** 프리뷰 페이지가 "프리뷰 밖에서는 시스템이 프리뷰용 API 를 무시한다"고 적어둔 범위에 카드 스니펫이 드는지 여부가 안 적혀 있음. 지금 기준으로 안전한 읽기는 이것임. **앱 스키마를 따르는 엔티티에 카드를 붙이는 것은 프리뷰 없이도 값어치가 있고**(Shortcuts·Spotlight 등 시스템 경험이 엔티티를 보여줄 때 쓰임), **커스텀 엔티티에 붙인 카드가 Siri 대화에 나오는 것은 프리뷰 조건 안에서만 확인된 동작임.**

조건이 하나 더 흐림. 갱신 내역은 **"app entities that conform to an app schema"** 라고 범위를 좁혀 적는데, `SnippetRepresentableEntity` 레퍼런스는 **`AppEntity` 를 따르는 타입**이라고만 하고 스키마 적합성을 요구하지 않음. 둘 중 어느 쪽이 실제 게이트인지는 **확인할 수 없었음.**

## 온스크린 컨텍스트 쪽은 심볼이 늘지 않았음

[App Intents Testing](./2026-10-05-app-intents-testing-and-onscreen-context.md)이 남긴 두 번째 재확인 항목이 **"온스크린 컨텍스트 쪽에 iOS 27 표시를 단 심볼이 실제로 추가됐는지"** 였음. **추가되지 않았음.** 개발자 프리뷰 페이지가 그 자리를 이렇게 적음. 프리뷰에서는 앱 스키마를 따르지 않는 커스텀 엔티티에도 온스크린 컨텍스트를 줄 수 있는데, **"the APIs you use to associate an app entity with views, user activities, and so on, are the same"** 임. 즉 달라진 것은 **받는 쪽의 범위**지 심볼이 아님. 그 문서의 결론("iOS 27 이 더한 것은 온스크린 컨텍스트 자체가 아니라 검증 수단")은 **27.3 기준으로도 유지됨.**

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [App Intents Testing](./2026-10-05-app-intents-testing-and-onscreen-context.md) | 그 문서의 유효기간이 지목한 재확인 둘을 푼 것. 갱신 내역에 `2026-12` 묶음이 생겼고, 온스크린 컨텍스트 심볼은 늘지 않았음 |
| [iOS 27 · Xcode 27 정식 출시](../industry/2026-09-14-ios-27-ai-apis-shipped.md) | 가용성 표시를 홍보 문구 말고 심볼 페이지로 대조하는 방식. 이번에도 결론이 릴리스 노트가 아니라 심볼 쪽에 있었음 |
| [iOS 27.2 Foundation Models 정식](../industry/2026-10-26-ios-27-2-foundation-models-ga.md) | 갱신 페이지의 공백을 추적하던 자리. 이번에는 갱신 페이지가 채워지고 릴리스 노트가 빈 반대 사례임 |
| [Foundation Models 실전](./2026-08-21-foundation-models-in-practice.md) | 앱이 직접 여는 세션과 다른 층. 카드 스니펫은 4K 컨텍스트 예산을 쓰지 않는 시스템 경로임 |
| [앱에 AI를 붙일 때 걸리는 App Store 심사 조항](../industry/2026-08-21-app-store-ai-review-rules.md) | 카드가 앱 브랜딩을 달고 시스템 UI 안에 뜨는 구조. 고지·출처 요건과 어떻게 만나는지는 이 페이지들이 다루지 않음 |

## 짚어야 할 것

- **문서 페이지만 읽었고 직접 돌려보지 않았음.** 27.3 SDK 로 빌드해 카드가 실제로 어디서 뜨는지, 아카이브가 언제 다시 구워지는지는 확인하지 않았음
- **앱스토어 빌드에서의 동작을 확인하지 못했음.** 갱신 내역은 일반 항목으로 두는데 개발자 프리뷰 페이지의 "프리뷰 밖에서도 남겨둬도 되는 API" 목록에는 카드 스니펫이 없음. 둘 중 어느 쪽이 맞는지 문서로 판정되지 않음
- **앱 스키마 적합성이 실제 게이트인지 불명확함.** 갱신 내역은 스키마를 따르는 엔티티로 범위를 적고 레퍼런스는 `AppEntity` 로만 적음
- **`supportedFamilies` 에 없는 family 가 클로저에 들어올 수 있는지 확인할 수 없었음.** 문서 예시가 `default` 분기를 두고 있으나 그것이 필요해서인지 습관인지 적혀 있지 않음
- **`CardSnippetContext` 가 27.0 인 이유를 확인하지 못했음.** 27.0 시점에 이 타입을 쓰던 경로가 무엇이었는지 심볼 페이지에 나오지 않음
- **갱신 내역 항목에 날짜가 없음.** `2026-12` 묶음까지만 적혀 있어 이 문서의 날짜는 **수집일**로 잡았음. 심볼의 도입 버전(27.3)과 27.3 의 출시일(2026-12-14)은 확인했으나, 문서 페이지가 언제 올라왔는지는 확인할 수 없었음
- **접근성과 로컬라이즈를 다루지 않음.** 미리 구운 아카이브가 동적 타입 변화나 로케일 변경을 어떻게 따라가는지, 환경값을 뷰에서 읽으라는 지시 말고는 서술이 없음
- 원문 페이지들에서 지시문·명령문 형태로 독자(또는 모델)의 행위를 바꾸려는 문장은 발견되지 않았음. 전부 API 설명과 채택 권고임

## 유효기간

**2026-12-30 확인 기준이고 도입 버전은 27.3**(2026-12-14 정식)임. 심볼별 도입 버전은 박힌 값이라 낡지 않지만, 위에 미확인으로 남긴 넷이 문서 보강으로 풀릴 자리임. 다시 볼 때 확인할 것 셋. **개발자 프리뷰 페이지의 "프리뷰 밖에서도 유지되는 API" 목록에 카드 스니펫이 올라갔는지**(올라가면 배포 판단이 한 번에 정리됨), **`CardSnippetFamily` 에 세 번째 family 가 생겼는지**, 그리고 **스니펫 관련 가이드 문서(Displaying static and interactive snippets)에 엔티티 카드 절이 추가됐는지.** 셋째가 가장 빠른 신호인데, 지금 그 문서는 `SnippetIntent` 만 다루고 엔티티 카드를 언급하지 않음.
