---
title: Video 스키마 도메인, 비디오 앱이 Siri AI 에 닿는 길이 열렸는데 스키마 하나만으로는 채택이 안 됨
source: https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27_3-release-notes
author: Apple
published: 2026-11-30
collected: 2026-12-03
tags: [apple, ios, app-intents, siri, swift, xcode, on-device-llm]
---

출처: [iOS & iPadOS 27.3 Beta 3 Release Notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27_3-release-notes) · [App schema domains](https://developer.apple.com/documentation/appintents/app-schema-domains) · [Video](https://developer.apple.com/documentation/appintents/app-schema-domain-video) · [Making actions and content discoverable by Apple Intelligence](https://developer.apple.com/documentation/appintents/making-actions-and-content-discoverable-by-apple-intelligence) · [Apple Intelligence and Siri AI](https://developer.apple.com/documentation/appintents/apple-intelligence-and-siri-ai) · 심볼 페이지 [`AppSchema.VideoIntent`](https://developer.apple.com/documentation/appintents/appschema/videointent) · [`playContent`](https://developer.apple.com/documentation/appintents/appschema/videointent/playcontent) · [`playTrailer`](https://developer.apple.com/documentation/appintents/appschema/videointent/playtrailer) · [`addToWatchList`](https://developer.apple.com/documentation/appintents/appschema/videointent/addtowatchlist) · [`movie`](https://developer.apple.com/documentation/appintents/appschema/videoentity/movie) · [`freeformVideo`](https://developer.apple.com/documentation/appintents/appschema/videoentity/freeformvideo) · [App Intents updates](https://developer.apple.com/documentation/updates/appintents) (전부 **2026-12-03 확인**. 릴리스 노트와 심볼 페이지는 자바스크립트로 렌더링되므로 같은 경로의 `/tutorials/data/...json` 으로 본문을 받았음)

## 요약

**2026-11-30 에 올라온 iOS·iPadOS 27.3 beta 3 릴리스 노트에 한 줄이 있음.** "The Video schema domain is now available for apps to integrate with Siri AI on tvOS, iOS, macOS, and visionOS." 한 줄이지만 비디오 앱 입장에서는 없던 길이 생긴 것임. 그전까지 App Intents 의 primary 도메인에는 **"이 작품을 재생해"에 대응하는 스키마가 없었음.** Photos 도메인에는 `openAsset` 이 있고 Audio 도메인에는 `playAudio` 가 있는데, 둘 다 영상 작품 재생이 아님.

새 도메인의 표면은 **인텐트 스키마 4개, 엔티티 스키마 8개, 열거형 스키마 3개**임. 다만 **채택 단위가 스키마 하나가 아님.** 비디오 재생은 `playContent` 와 `IntentValueQuery` 가 묶인 **use-case group** 이고, 둘 중 하나만 지원하면 **Xcode 가 빌드 경고를 냄.** 그리고 `.video.movie` 엔티티는 `castAndCrew` 와 `images` 가 **옵셔널이 아니라서** `.video.person` 과 `.video.image` 스키마가 **같이 끌려옴.**

가용성은 릴리스 노트와 심볼 페이지가 **어긋남.** 노트는 **macOS** 를 적었는데 심볼의 플랫폼 배열에 있는 것은 **Mac Catalyst** 이고, 노트에 없는 **iPadOS** 는 배열에 있음. 전부 **27.3 베타** 표시임.

## 릴리스 노트와 심볼 페이지가 어긋나는 곳

`AppSchema.VideoIntent`, `playContent`, `.video.movie` 세 심볼의 플랫폼 배열이 전부 같았음. 그대로 옮긴 것임.

| 플랫폼 | 심볼 배열 | 릴리스 노트 문장 |
|---|---|---|
| iOS | **27.3 베타** | 있음 |
| iPadOS | **27.3 베타** | **없음** |
| Mac Catalyst | **27.3 베타** | 없음 |
| macOS (네이티브) | **배열에 없음** | **있음** |
| tvOS | **27.3 베타** | 있음 |
| visionOS | **27.3 베타** | 있음 |
| watchOS | 배열에 없음 | 없음 |

**판단.** Mac 쪽을 노리는 코드는 노트 문장을 근거로 잡으면 안 됨. 배열이 주는 답은 **Catalyst 로 올린 앱만**이고, AppKit·SwiftUI 네이티브 Mac 앱에서 같은 매크로가 컴파일되는지는 심볼 페이지만으로 **확인할 수 없었음.** 반대로 iPadOS 는 노트에 이름이 없지만 배열에 있으므로 쓸 수 있다고 읽는 편이 맞음. 이 저장소가 [iOS 27.2 정식 출시](../industry/2026-10-26-ios-27-2-foundation-models-ga.md)에서 같은 방식으로 한 번 정정을 낸 자리고, 가용성 판단의 1차 출처는 릴리스 노트가 아니라 심볼 페이지라는 결론이 또 확인된 셈임.

## 도메인이 셋으로 갈려 있고 Video 는 첫째 칸임

App schema domains 페이지의 목차가 도메인을 셋으로 나눠 둠. **이 구분이 "Siri 가 내 앱을 쓸 수 있는가"를 가름.**

| 묶음 | 개수 | 도달 범위 | 들어 있는 것 |
|---|---|---|---|
| **Primary domains** | **13** | Apple Intelligence 와 Siri | Audio, Calendar, Camera, Clock, Mail, Maps, Messages, Notes, Phone, Photos, Reminders, System and in-app search, **Video** |
| Single-purpose domains | 2 | 특정 기능 하나 | Assistant(일본 한정 측면 버튼 호출), Visual intelligence |
| **Shortcuts-specific domains** | **9** | **Shortcuts 앱** | Books, Browser, Files, Journaling, Presentation, Reader, Spreadsheet, Whiteboard, Word processor |

Video 가 **Shortcuts 전용이 아니라 primary 로 들어왔다**는 것이 이번 변경의 실질임. 문서 분류상 Shortcuts 전용 도메인의 설명문은 전부 "Make your ... actions available **in the Shortcuts app**"로 시작하고, primary 쪽은 "available **to Apple Intelligence and Siri**"로 시작함. 문서 체계 전체에서 이 두 문장이 서로 다른 약속임.

실무에서 이게 왜 중요한가. 비디오 앱이 지금까지 Siri 에 닿으려면 작품 재생을 Audio 도메인의 `playAudio` 로 우겨넣거나 Photos 도메인의 `openAsset` 으로 바꿔 부르거나, 스키마 없이 커스텀 인텐트만 노출하고 **Shortcuts 에서만 돌게** 두는 선택지뿐이었음. 셋 다 작품 식별을 시스템이 못 함. 이제는 `tvShow` 와 `tvEpisode` 가 **구조로 분리된 타입**이 됨.

## use-case group, 하나만 채택하면 빌드 경고가 뜸

도메인 페이지가 이렇게 적음. 비디오 재생의 use-case group 은 **`playContent` 스키마 + `IntentValueQuery`** 이고, 쿼리 구현이 재생할 콘텐츠를 찾는 역할임. 그리고 **"Xcode reports a build warning if your app supports one without the other."**

즉 `@AppIntent(schema: .video.playContent)` 만 달고 끝낼 수 없음. 이 저장소가 [App Intents Testing](./2026-10-05-app-intents-testing-and-onscreen-context.md)에서 본 구조와 같은 모양임. **매크로가 요구 사항을 컴파일 타임에 검사**하고, 빠진 것이 있으면 에러나 경고로 떨어짐. 런타임에 조용히 안 되는 쪽이 아니라 빌드에서 걸리는 쪽이라 도입 비용이 앞당겨짐.

그리고 여기에 더해 **Spotlight 세만틱 인덱스에 엔티티를 넣는 일이 별도로 남음.** Apple Intelligence and Siri AI 페이지가 스키마 채택을 **다섯 단계 중 하나**로만 적음: 엔티티 인덱싱, transferable 타입 선택, 스키마 채택, 뷰·user activity 와 엔티티 연결, 액션 도네이션. 스키마만 달아도 "Severance 재생해"가 내 앱으로 라우팅된다고 읽으면 안 됨. 작품을 **찾는** 단계는 인덱싱과 쿼리 쪽임.

## `content` 가 union 이고 인텐트마다 받는 케이스가 다름

네 인텐트 스키마가 전부 `content` 파라미터 하나를 받는데, 그 파라미터가 `@UnionValue` 열거형이고 **케이스 구성이 다름.** Xcode 코드 완성에 치는 접두사도 다름.

| 인텐트 스키마 | union 타입 (Xcode 접두사) | 받는 케이스 |
|---|---|---|
| `.video.playContent` | `video_content` | movie, tvShow, tvSeason, tvEpisode, freeformVideo (**5**) |
| `.video.playTrailer` | `video_trailerContent` | movie, tvShow, tvSeason (**3**) |
| `.video.addToWatchList` | `video_watchListContent` | movie, tvShow, freeformVideo (**3**) |
| `.video.removeFromWatchList` | `video_watchListContent` | movie, tvShow, freeformVideo (**3**) |

읽을 지점이 둘 있음. **예고편은 에피소드 단위로 없다**는 것이 타입에 박혀 있음(`playTrailer` 에 `tvEpisode` 가 없음). 그리고 **워치리스트에는 시즌·에피소드를 넣을 수 없음.** 앱이 "이 에피소드를 나중에 보기에 추가" 같은 기능을 이미 갖고 있으면 그 동작은 이 스키마로 표현이 안 되므로, 스키마 인텐트와 기존 커스텀 인텐트를 **둘 다 유지해야 함.**

문서가 그 상황의 처방을 따로 적어 뒀음. 기존 인텐트의 프로퍼티가 스키마와 안 맞으면 **새 인텐트를 옆에 만들고**, 전환 기간에는 새 쪽의 `isAssistantOnly` 를 `true` 로 둬서 **Shortcuts 에서 숨김.** 기존 인텐트를 고치거나 지우면 사용자가 만들어 둔 단축어가 깨짐. 전환이 끝나면 `isAssistantOnly` 를 떼고 구 인텐트를 은퇴시키라고 적음.

또 하나. **"Apple Intelligence only uses the properties that each schema defines."** 추가 프로퍼티는 옵셔널이면 붙여도 되지만 **그걸 알아보는 쪽은 Shortcuts 뿐임.** 스키마 밖의 정보를 Siri 가 읽어주길 기대하는 설계는 안 됨.

## movie 하나를 채택하면 엔티티 셋이 따라옴

`@AppEntity(schema: .video.movie)` 가 생성하는 템플릿의 프로퍼티 목록임. 옵셔널인지가 채택 비용을 가름.

| 프로퍼티 | 타입 | 옵셔널 |
|---|---|---|
| `id` | `Identifiable.ID` | 아님 |
| `title` | `String` | 아님 |
| `description` | `String?` | 옵셔널 |
| `genres` | `[String]` | 아님 (빈 배열 가능) |
| `castAndCrew` | `[.video.person 엔티티]` | **아님** |
| `images` | `[.video.image 엔티티]` | **아님** |
| `trailers` | `[URL]` | 아님 (빈 배열 가능) |
| `releaseDate` | `Date?` | 옵셔널 |
| `duration` | `Duration?` | 옵셔널 |

`castAndCrew` 와 `images` 의 원소 타입이 **또 다른 스키마 엔티티**임. 문서가 `VideoPerson`, `VideoImage` 를 **"a placeholder name for a type that conforms to the entity schema, which your app defines and implements"** 로 설명함. 즉 `.video.movie` 하나를 채택하면 `.video.person` 과 `.video.image` 구현이 따라붙고, 그 둘은 또 `.video.personRole` · `.video.imageType` 열거형 스키마를 봄. **배열이라 빈 배열로 넘길 수는 있지만 타입 선언은 피할 수 없음.**

템플릿이 `static let defaultQuery = MovieEntityQuery()` 와 그 쿼리 타입까지 같이 깔아줌. `entities(for identifiers:)` 를 구현하는 것이 **식별자에서 실제 작품으로 되돌리는 경로**이고, 여기가 비어 있으면 Siri 가 작품을 찾아도 재생으로 이어지지 않음.

사용자 생성 영상을 다루는 앱이라면 `.video.freeformVideo` 쪽이 맞음. 프로퍼티가 `title`, `creator`, `images`, `url`, `collaborators`, `tags`, `description`, `contentType` 으로 **작품 메타데이터가 아니라 업로드 메타데이터 모양**임. 스트리밍 카탈로그가 없는 앱도 이 도메인에 들어올 자리가 있다는 뜻임.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [App Intents Testing](./2026-10-05-app-intents-testing-and-onscreen-context.md) | 같은 프레임워크의 다른 층. 그 문서는 엔티티를 **화면에** 붙이는 경로, 이 문서는 엔티티를 **스키마에** 붙이는 경로임. Siri AI 가 둘을 다 요구함 |
| [iOS 27.2 정식 출시](../industry/2026-10-26-ios-27-2-foundation-models-ga.md) | 릴리스 노트와 심볼 페이지가 어긋날 때 어느 쪽을 믿는가. 그 문서가 같은 방법으로 정정을 낸 기록임 |
| [iOS 27 · Xcode 27 정식 출시](../industry/2026-09-14-ios-27-ai-apis-shipped.md) | Siri AI 를 iOS 27 기능으로 적어둔 자리. 스키마 도메인은 그 기능이 앱 쪽에서 요구하는 입력임 |
| [Foundation Models 실전](./2026-08-21-foundation-models-in-practice.md) | 온디바이스 모델을 **내 앱 안에서** 부르는 것과 **시스템이 내 앱을 부르는** 것의 차이. 후자는 프롬프트가 아니라 타입으로 계약함 |

## 짚어야 할 것

- **어느 베타에서 이 도메인이 처음 올라왔는지 확인할 수 없었음.** 이 릴리스 노트 페이지는 베타마다 같은 URL 을 덮어쓰며 제목만 `Beta 3` 로 갈림. 27.3 beta 1(2026-11-03 무렵)이나 beta 2(2026-11-16) 노트에 같은 줄이 있었는지는 당시 문언을 다시 열 수 없어 대조하지 못했음. 심볼 배열이 주는 것은 `27.3` 까지이고 베타 번호가 아님
- **릴리스 노트 문장과 심볼 배열이 macOS 와 iPadOS 에서 어긋남.** 위 표가 그 대조이고, 어느 쪽이 오타인지 혹은 네이티브 macOS 지원이 뒤에 붙는지는 **확인할 수 없었음**
- **use-case group 목록이 두 페이지에서 다름.** Making actions discoverable 문서는 use-case group 을 가진 도메인을 **Audio, Clock, Mail, Maps, Messages** 다섯으로 나열하는데, **Video 가 그 목록에 없음.** 그런데 Video 도메인 페이지 자신은 재생 use-case group 이 있다고 적고 빌드 경고까지 예고함. 둘 중 하나가 갱신이 안 된 것이고, 믿을 쪽은 도메인 페이지라고 봐야 함(경고를 내는 주체가 그쪽에 적혀 있음)
- **App Intents 갱신 내역 페이지에 27.3 절이 없음.** 최신 절이 여전히 **June 2026** 임. 즉 이 도메인은 갱신 내역으로는 추적되지 않고 릴리스 노트와 심볼 페이지로만 잡힘
- **실제로 돌려보지 않았음.** `video_` 접두사로 Xcode 가 템플릿을 꽂아주는지, use-case group 경고가 실제로 뜨는지, Siri 가 문서의 예시 발화("Play Severance.")를 내 앱으로 보내는지는 전부 문서 문언까지만 확인한 것임. 특히 발화 예시는 Apple 이 자기 문서에 적은 샘플이고 인식률의 근거가 아님
- **Siri AI 자체의 배포 제약이 이 도메인 위에 또 걸림.** 같은 릴리스 노트가 Siri AI Developer Preview 를 개발 프로파일 서명이나 TestFlight 내부 테스터에서만 쓸 수 있다고 적고, **외부 테스터나 App Store 배포에서는 시스템이 정의한 스키마 도메인만 이해한다**고 적음. Video 는 그 시스템 정의 도메인에 들어가므로 이쪽은 영향을 받지 않는다고 읽히지만, 두 문장을 같이 두고 판단해야 하는 자리임

## 유효기간

**2026-12-03 확인 기준이고 iOS·iPadOS 27.3 beta 3(`24C5058a`) 시점임.** 베타 표시와 플랫폼 배열이 가장 빨리 움직임. 다시 볼 때 확인할 것 넷. **27.3 정식에서 네 인텐트 스키마의 베타 표시가 떨어졌는지**, **플랫폼 배열에 네이티브 macOS 가 들어왔는지**(위 표의 어긋남이 풀리는 지점), **App Intents 갱신 내역에 27.3 절이 생겨 이 도메인이 목록으로 추적되기 시작했는지**, 그리고 **Making actions discoverable 문서의 use-case group 목록에 Video 가 추가됐는지.** 넷 다 심볼 페이지 JSON 의 `platforms` 배열과 updates 페이지만 받아 보면 잡힘. 스키마 개수(인텐트 4 · 엔티티 8 · 열거형 3)는 도메인이 자라면 늘어나므로 위 표를 고치지 말고 [Video 도메인 페이지](https://developer.apple.com/documentation/appintents/app-schema-domain-video)에서 새로 받을 것.
