---
title: thinking titles 베타, 추론을 감춘 채 상태 줄만 스트리밍함
source: https://platform.claude.com/docs/en/build-with-claude/thinking/titles
author: Anthropic
published: 2026-12-21
collected: 2026-12-24
tags: [claude, thinking, ios, swift, coding-agent, llm-cost]
---

출처: [Thinking titles, Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/thinking/titles) · [Thinking configuration](https://platform.claude.com/docs/en/build-with-claude/thinking/reference/configuration) · [Thinking blocks](https://platform.claude.com/docs/en/build-with-claude/thinking/reference/blocks) · [API release notes](https://platform.claude.com/docs/en/release-notes/api) (2026-12-21 항목, 문서 확인 **2026-12-24**)

## 요약

`thinking.display` 에 **네 번째 값 `"titles"`** 가 붙었음. 베타 헤더는 `thinking-display-titles-2026-12-01` 이고 **Claude 4 이후 모델** 전부가 대상임. 받는 것은 추론도 요약도 아니고 **"지금 무엇을 하는 중인지" 한 줄짜리 상태 줄**임. 중요한 전제가 둘. **스트리밍 요청에서만 동작**하고(스트리밍이 아니면 API 가 `"titles"` 를 `"omitted"` 로 취급함), **블록당 요약 대신** 들어가므로 한 요청에서 제목과 요약을 같이 받을 수 없음.

이게 왜 지금 나왔는지가 실무에서 더 중요함. Opus 5.6 과 Sonnet 5.6 에서는 **각 thinking 블록의 요약이 그 블록의 추론이 끝난 뒤에 도착**하고, 그걸 스트리밍시킬 요청 설정이 **없음.** 즉 `display: "summarized"` 로 스트리밍하면 화면이 한참 비었다가 요약이 한꺼번에 떨어짐. titles 는 그 빈 구간을 메우라고 나온 값임.

그리고 **과금은 줄지 않음.** 제목만 받아도 **사고 토큰 전액을 냄.** `display` 는 모델이 무엇을 생성하는지도, 과금도, `signature` 도 바꾸지 않는 **표시 설정**일 뿐임.

## display 값 넷을 갈라 보기

`display` 가 정하는 것은 thinking 블록이 **어떤 텍스트를 담느냐** 하나임. 블록은 추론 블록이거나 진행 업데이트 블록 중 하나인데, 값마다 둘에 다르게 걸림.

| 값 | 추론 블록 | 진행 업데이트 블록 | 베타 헤더 |
|---|---|---|---|
| `"summarized"` | 요약 텍스트 | 요약 텍스트. **추론과 구분할 표시가 없음** | 없음 |
| `"omitted"` | 빈 값 | 빈 값 | 없음 |
| `"updates"` | 빈 값 | 요약 텍스트 | `thinking-display-updates-2026-08-18` |
| `"titles"` | 제목 0개 이상 (스트리밍할 때) | 제목 **최대 1개** | `thinking-display-titles-2026-12-01` |

이 저장소는 `"updates"` 를 [Claude Opus 5.5](../models/2026-09-22-claude-opus-5-5.md)와 [Claude Fable 5.1](../models/2026-09-01-claude-fable-5-1.md)에서 이미 다뤘음. 둘의 차이가 선택 기준임. **`"updates"` 는 툴 호출 사이의 메모만** 주고 추론 구간은 빈 값으로 두는 반면, **`"titles"` 는 추론 구간에도 상태 줄이 붙음.** 긴 추론이 문제면 titles, 툴 루프의 단계 보고가 문제면 updates 임.

기본값도 같이 봐야 함. 5.x 계열(Fable 5.2, Mythos 5.2, Opus 5.6, Sonnet 5.6, Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1, Mythos 5.1, Fable 5, Mythos 5, Opus 5, Sonnet 5, Opus 4.8, Opus 4.7)의 기본은 **`"omitted"`** 이고, Opus 4.6·Sonnet 4.6·Opus 4.5·Haiku 4.5 만 **`"summarized"`** 임. 즉 지금 쓰는 모델이라면 **아무것도 안 하면 화면에 아무것도 안 나오는 게 기본**임.

## 스트림에서 제목이 오는 모양

제목은 **각자 자기 `thinking_delta` 이벤트로 오고 줄바꿈으로 끝남.**

```
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the provisioning and replication setup step.\n"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the bulk copy and change capture step.\n"}}
```

문서가 지시하는 처리는 둘임. **가장 최근 제목만 보여줄 것**, 그리고 **`thinking` 문자열이 빈 이벤트는 건너뛸 것.** 위 예시의 가운데 이벤트가 그것임. 여기가 `"summarized"` 와 코드가 갈리는 자리인데, 요약은 델타를 **이어붙여야** 문장이 되고 제목은 **갈아끼워야** 맞음. 같은 `thinking_delta` 핸들러를 `display` 만 바꿔 재사용하면 제목이 화면에 줄줄이 쌓임.

## UI 를 붙일 때 걸리는 것

문서가 모범 사례로 적어 둔 네 줄이 전부 "제목을 진행 표시기로 믿지 말라"는 쪽임.

- **제목이 올 때까지는 자기 표시기를 띄울 것.** 한 블록에 제목이 여럿일 수도 **하나도 없을 수도** 있음
- **멈춤을 멎음으로 읽지 말 것.** 제목은 추론이 끝나기 전에 끊길 수 있음. 계속 진행을 보이려면 같은 스트림에 **추정 토큰 수**를 얹으라고 안내함
- **제목을 파싱하지 말 것.** 문구도, 개수도, **언어도** 바뀔 수 있음
- **블록은 그대로 돌려보낼 것.** 여느 thinking 블록과 같은 규칙을 탐

세 번째가 생각보다 셈. 제목은 **사용자에게 보여주는 문자열이지 상태 머신의 입력이 아님.** 한국어 앱에서 제목이 영어로 올지 한국어로 올지는 문서가 보장하지 않고, 이 문서를 쓰면서 실제 호출로 확인하지 못했음.

두 번째에 나오는 추정 토큰 수는 별도 베타임. `thinking-token-count-2026-05-13` 헤더를 붙이면 `thinking_delta` 에 `estimated_tokens` 필드가 붙고, **각 값은 직전 추정 이후 늘어난 추론 토큰의 근사치**(없으면 `null`)라 **합산해야 누계**가 됨. 과금 토큰은 그쪽이 아니라 `usage` 를 읽어야 함. 그리고 이 추정도 **불규칙한 간격으로** 오므로, 결국 "제목이 끊기면 추정 토큰으로 버티고 추정 토큰도 끊기면 자기 스피너로 버틴다"는 3단 구조가 됨. 스피너 하나로 끝나던 것이 세 겹이 된 셈이라, 이걸 다 붙일 값어치가 있는지는 추론이 실제로 얼마나 긴지 재보고 정하는 게 맞음.

Opus 5.6 과 Sonnet 5.6 에서는 추정 토큰이 **모든 display 값에서** 오고, 다른 모델에서는 **`"summarized"` 를 뺀 값에서만** 옴.

## 400 이 나는 조합

| 조합 | 결과 |
|---|---|
| 베타 헤더 없이 `"titles"` | **400** |
| 스트리밍이 아닌 요청에 `"titles"` | 에러 없이 **`"omitted"` 로 취급** |
| HIPAA readiness 켜진 조직이 헤더를 보냄 | **400.** 값과 무관하게 헤더 자체가 거부됨 |
| Bedrock `bedrock-runtime` 에서 Claude 4.6 이하 | 헤더를 **400 으로 거부할 수 있음** |
| `thinking.type` 이 `"disabled"` 또는 `"between_tools"` 인데 `display` 를 보냄 | **400** |
| Managed Agents | 적용 불가. 에이전트에 `thinking` 필드 자체가 없음 |

두 번째 줄이 제일 고약함. **조용히 무력화되는 유일한 항목**이라, 비스트리밍 경로에서 제목이 안 보이는 것을 "모델이 제목을 안 줬다"로 오진하게 됨. Managed Agents 쪽은 대체 경로가 `session events` 라고 문서가 따로 적어 둠.

ZDR 은 **적격**이되 Covered Models 에 제한이 걸린다고 적혀 있고, 그 제한의 내용은 이 페이지가 아니라 데이터 보존 문서로 넘김. 확인하지 않았음.

## 캐시에는 안 걸림

이 저장소가 thinking 관련으로 계속 물어 온 것은 캐시였는데, 여기서는 답이 짧음. 문서가 `display` 를 두고 **"모델이 무엇을 생성하는지도, 과금도, signature 도 바꾸지 않고 요청 사이에 바꿔도 된다"** 고 명시함. `signature` 가 그대로라는 것이 핵심인데, [thinking 블록의 세 가지 바인딩](./2026-10-12-preserved-thinking-bindings.md)이 정리한 prefix 바인딩과 계정 바인딩이 전부 그 서명을 타고 걸리기 때문임. 즉 **요약을 보여주다가 제목으로 갈아타도 앞 턴의 thinking 블록이 무효화되지 않음.** [message thread](https://platform.claude.com/docs/en/build-with-claude/message-threads) 안에서도 `thinking` 은 고정인데 **`display` 와 `block_binding` 둘만 예외**로 바꿀 수 있다고 적혀 있어서 같은 결론임.

`output_config.effort` 를 턴 사이에 바꾸면 메시지 캐시가 깨지는 것과 대비됨([Claude Code 의 effort 해석 순서](./2026-10-27-claude-code-effort-resolution.md)). 진행 표시를 바꾸는 것은 싼 변경이고, 사고량을 바꾸는 것은 비싼 변경임.

## iOS 에서 쓸 때

**공식 Swift SDK 가 없음.** 문서의 코드 예시는 cURL, `ant` CLI, Python, TypeScript, C#, Go, Java, PHP, Ruby, Rust 열 가지인데 Swift 가 없음. 즉 iOS 앱에서 쓰려면 SSE 를 직접 파싱해야 하고, 위의 "빈 델타 건너뛰기"와 "최신 제목만 표시"를 손으로 구현하는 쪽임.

더 걸리는 것이 하나 더 있음. [Claude for Foundation Models](../agents/2026-10-25-claude-for-foundation-models.md)로 `LanguageModelSession` 에 Claude 를 꽂는 경로에는 **베타 헤더를 보낼 자리가 아예 없음.** 그 문서가 이미 "프롬프트 캐시 제어·토큰 카운팅·배치·베타 헤더가 이 경로에는 없음"으로 적어 뒀음. 그러니 **App Attest 로 키 없이 붙이는 편의와 thinking titles 는 같이 가질 수 없음.** 상태 줄이 필요한 UI 라면 그 경로를 버리고 자기 백엔드나 직접 호출로 가야 하고, 그 선택은 기능 하나 때문에 인증 구조 전체를 바꾸는 일이라 가볍지 않음.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude Opus 5.5](../models/2026-09-22-claude-opus-5-5.md) | `display: "updates"` 와 `thinking-display-updates-2026-08-18` 의 최초 기록. `"titles"` 는 같은 자리의 네 번째 값이고, 추론 구간까지 덮는다는 점이 다름 |
| [Claude Fable 5.1](../models/2026-09-01-claude-fable-5-1.md) | 기본값이 `"omitted"` 라 진행 업데이트가 빈 값으로 온다는 지적. 기본값 표가 그 뒤 모델들로 그대로 이어짐 |
| [thinking 블록의 세 가지 바인딩](./2026-10-12-preserved-thinking-bindings.md) | `display` 를 바꿔도 `signature` 가 그대로라 바인딩 셋 어디에도 안 걸림. 그 문서의 반대편 사례 |
| [Claude Code 의 effort 해석 순서](./2026-10-27-claude-code-effort-resolution.md) | 턴 사이에 바꿔도 되는 파라미터(`display`)와 바꾸면 캐시가 깨지는 파라미터(`effort`)의 경계 |
| [Claude for Foundation Models](../agents/2026-10-25-claude-for-foundation-models.md) | 베타 헤더를 보낼 수 없는 경로. 이 기능을 쓰려면 그 경로를 포기해야 함 |
| [Claude Haiku 5.5](../models/2026-10-07-claude-haiku-5-5.md) | thinking 블록이 기본적으로 본문 없이 `signature` 만 온다는 것. 제목을 켜야 하는 이유의 출발점 |

## 짚어야 할 것

- **문서 페이지만 읽었고 직접 호출해 확인하지 않았음.** 위 SSE 예시와 제약은 전부 문서에 실린 것을 옮긴 것이고, 제목의 실제 문구·개수·언어는 확인하지 못했음
- **제목이 한국어로 오는지 확인할 수 없었음.** 문서는 "문구, 개수, 언어가 바뀔 수 있다"고만 적고 요청 언어를 따르는지는 말하지 않음. 한국어 앱에 그대로 붙이기 전에 직접 재볼 것
- **제목 자체의 토큰 비용이 따로 적혀 있지 않음.** "사고 토큰 전액을 낸다"는 서술만 있고, 제목 생성이 추가 비용인지 요약 생성과 맞바꾸는 것인지는 이 페이지에 없음. 확인할 수 없었음
- **ZDR 의 Covered Models 제한 내용을 확인하지 않았음.** 페이지가 데이터 보존 문서로 넘기고 끝남
- **"Claude 4 이후 모델"이라는 릴리스 노트 문언과 가용성 표가 완전히 겹치지는 않음.** 표의 `bedrock-runtime` 행은 Opus 4.6·Opus 4.5·Sonnet 4.6·Haiku 4.5 를 베타로 적으면서 "헤더를 400 으로 거부할 수 있음" 각주를 달아 둠. 즉 지원 목록에 있는 것과 실제로 통하는 것이 갈릴 수 있음
- Managed Agents 에서 쓸 수 없다는 것은 **에이전트를 쓰는 앱에서는 이 기능이 아예 선택지가 아니라는 뜻**임. 대체 경로(session events)의 이벤트 모양은 이 문서에서 확인하지 않았음

## 유효기간

**2026-12-24 확인 기준**이고 베타 헤더가 `thinking-display-titles-2026-12-01` 인 시점임. 릴리스 항목이 2026-12-21 이라 아직 움직이는 중임. 다시 볼 때 확인할 것 셋. **베타를 벗어나 헤더 없이 `"titles"` 가 통하는지**, **Managed Agents 에 표시 설정이 생겼는지**(지금은 `thinking` 필드 자체가 없어서 막혀 있음), 그리고 **Bedrock `bedrock-runtime` 의 4.6 이하 각주가 사라졌는지.** 표를 손보려 들지 말고 [Thinking configuration](https://platform.claude.com/docs/en/build-with-claude/thinking/reference/configuration) 의 Display values 절을 다시 읽는 편이 빠름.
