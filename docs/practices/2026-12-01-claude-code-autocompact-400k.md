---
title: Claude Code 의 기본 auto-compact 창이 400K 로 내려감, 상태줄 퍼센트의 분모도 같이 바뀜
source: https://github.com/anthropics/claude-code/releases/tag/v2.1.334
author: Anthropic
published: 2026-12-01
collected: 2026-12-04
tags: [claude-code, compaction, context-engineering, llm-cost, prompt-caching, coding-agent]
---

출처: [Claude Code v2.1.334 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) · [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) · [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) (`gh api` 로 받은 `published_at` 이 각각 **2026-12-01T22:12:28Z**, **2026-12-03T00:17:36Z**, **2026-12-03T20:16:11Z**) · [Model configuration](https://code.claude.com/docs/en/model-config) · [Explore the context window](https://code.claude.com/docs/en/context-window) · [Customize your status line](https://code.claude.com/docs/en/statusline) · [Settings reference](https://code.claude.com/docs/en/settings-reference) · [Errors](https://code.claude.com/docs/en/errors) (문서 다섯 건은 **2026-12-04 확인**)

## 요약

설정을 건드리지 않은 세션의 컨텍스트 예산이 **1M 에서 400K 로 줄었음.** v2.1.334 릴리스 노트가 "auto-compact 의 모델별 `auto` 값을 현재 1M 모델 대부분에서 400K 근처로 바꿨다"고 적고, 문서는 그보다 구체적으로 **`auto` 에서 실제 compaction 이 도는 지점을 약 367K 토큰**이라고 적음. 이 저장소가 지금까지 1M 창을 전제로 읽어 온 모든 문서의 기준선이 여기서 어긋남.

이틀 뒤 v2.1.336 이 같은 자리의 **계기판 분모**를 바꿨음. 상태줄의 `used_percentage` 가 모델 컨텍스트 창이 아니라 **auto-compact 창** 기준으로 계산되게 고쳐짐. 같은 필드를 읽는 스크립트가 코드 한 줄 안 바뀐 채로 **다른 숫자를 내기 시작했다**는 뜻이고, auto-compact 를 끄면 분모가 다시 모델 창으로 돌아가므로 **한 필드가 설정에 따라 두 가지를 가리킴.**

실무에서 먼저 걸리는 것은 비용 방향이 어느 쪽인지가 문서로 결정되지 않는다는 점임. Anthropic 의 근거는 "compaction 이 일찍 돌면 이후 요청이 작아져 긴 세션이 토큰을 덜 쓴다"인데, **compaction 이 프롬프트 캐시 재구축을 유발한다는 것은 같은 문서 묶음이 스스로 적어 둔 사실**이고 두 효과를 비교한 수치는 어디에도 없음. 그리고 롤아웃이 균일하지 않음. 릴리스 노트가 **"rolling out; on now with third-party providers or telemetry off"** 라고 적어서, **같은 버전의 두 세션이 서로 다른 창에서 돌 수 있음.**

## 무엇이 언제 바뀌었나

| 버전 | 날짜 | 바뀐 것 |
|---|---|---|
| 2.1.334 | 2026-12-01 | 모델별 `auto` 가 **현재 1M 모델 대부분에서 400K 근처**로. `-p` 와 SDK 실행도 포함. `/config` 에 **Auto-compact window** 행이 붙음 |
| 2.1.335 | 2026-12-03 | **"Autocompact is thrashing"** 에러가 컨텍스트를 가장 많이 먹는 지시 파일(CLAUDE.md 등)의 이름을 적게 됨 |
| 2.1.336 | 2026-12-03 | 상태줄 `used_percentage`·`remaining_percentage` 가 **auto-compact 창 기준**으로. **자동 compaction 이 포기한 시점을 알리는 줄**이 붙음 |

v2.1.334 의 문언이 이것임.

> "Changed auto-compact's per-model auto setting to near 400K on most current 1M models, `-p` and SDK runs too (rolling out; on now with third-party providers or telemetry off); see `/autocompact`"

버전 경계는 문서 쪽이 더 분명하게 적어 둠. 400K 보다 늦게 compaction 되는 경우를 모은 표에 이 행이 있음.

> "You run a Claude Code version before v2.1.334. For a local Desktop session, check the Code tab's Claude Code version, which can differ from your terminal's. | 1M"

즉 **v2.1.334 이전 버전에서는 1M 이고, 그 이후가 400K 임.** 터미널과 Desktop 의 Code 탭이 서로 다른 버전일 수 있다는 단서가 붙어 있는 것도 그대로 읽어야 함. 한 기계 안에서 두 창이 섞일 수 있음.

## 400K 가 실제로 의미하는 숫자

문서가 창 크기와 발동 지점을 따로 적음.

| 설정 | 창 | compaction 이 도는 지점 |
|---|---|---|
| `auto` (기본) | 400K | **약 367K** |
| `/autocompact 1M` | 1M | **약 967K** |

둘 다 문서 문언임.

> "On `auto` at 400K, compaction runs at about 367K tokens."

> "**Use the full 1M on the current model**: run `/autocompact 1M` in your session. On your own machine, the size is saved for later sessions on that model version, and compaction runs at about 967K tokens."

대상은 **네이티브 1M 모델**이고 문서가 나열한 범위는 "the Fable models, Sonnet 5 and later, Haiku 5.5, and Opus 4.7 and later" 임. 즉 이 저장소가 다룬 [Claude Opus 5.5](../models/2026-09-22-claude-opus-5-5.md), [Claude Sonnet 5.5](../models/2026-09-28-claude-sonnet-5-5.md), [Claude Haiku 5.5](../models/2026-10-07-claude-haiku-5-5.md), [Claude Fable 5.1](../models/2026-09-01-claude-fable-5-1.md) 이 전부 걸림. `[1m]` 변종으로만 1M 에 닿는 Opus 4.6·Sonnet 4.6 은 원래 200K 경계에서 돌았으므로 이번 변경과 무관함.

세션 안에서 확인하는 방법은 하나임. **값 없이 `/autocompact`** 를 치면 현재 창이 나옴. 문서가 조건을 하나 붙여 둠: 이어 받은 대화에서는 **Claude 의 답을 한 번 받은 뒤에** 물어야 함.

## 400K 보다 늦게 compaction 되는 네 가지

같은 버전인데 창이 400K 가 아닌 경우를 문서가 표로 모아 뒀음. 전부 **창이 커지는** 방향임.

| 경우 | 그 세션의 창 |
|---|---|
| 요청마다 보내는 시스템 프롬프트·툴 정의·지시 파일이 **약 180K 토큰을 넘김** | 그 대화에 대해 **올라감** |
| **이미 400K 를 넘긴 대화를 이어 받아** 세션을 시작함 (`claude --resume` 등) | 그 대화가 compaction 될 때까지 **1M** |
| Desktop 예약 작업, 클라우드 예약 작업, 자체 호스팅 환경의 세션 | **1M** |
| v2.1.334 이전 버전 | **1M** |

첫째 줄이 제일 잘 걸리는 자리임. Xcode 프로젝트에 MCP 서버를 몇 개 붙이고 CLAUDE.md 를 길게 쓴 레포가 정확히 여기임. 그런데 문서는 **창이 커진 것을 고치지 말라고 쓰지 않음.** 반대로 적어 뒀음.

> "If you see the notice `Raised this conversation's auto-compact window`, use fewer tools or shorter instruction files instead, because a smaller window can refill right after each compaction."

**지시 파일이 커서 창을 올려 받은 상태는 좋은 상태가 아니라는 뜻임.** compaction 직후에 창이 다시 차 버리기 때문임. v2.1.335 가 같은 자리에 진단을 붙였음. "Autocompact is thrashing" 에러가 이제 **컨텍스트를 가장 많이 차지하는 지시 파일의 이름을 적음.** compaction 이 반복해서 도는 세션에서 범인이 CLAUDE.md 인지 툴 정의인지를 에러가 직접 지목하게 된 것임. [/doctor prompt-audit](../prompting/2026-09-25-claude-md-prompt-audit.md)이 지시 파일을 줄이라고 한 이유에 **창 크기라는 축이 하나 더 붙음.**

## 계기판의 분모가 바뀜

v2.1.336 의 문언.

> "Fixed the status line's `used_percentage` and `remaining_percentage` to count against the auto-compact window, like `/context`; for the full window, use `total_input_tokens / context_window_size`"

상태줄 문서가 같은 내용을 버전 경계까지 적어 둠.

> "In a local session, `used_percentage` is `total_input_tokens` as a percentage of your auto-compact window, or of `context_window_size` when auto-compact is off. To track usage against the model's full context window, calculate `total_input_tokens * 100 / context_window_size`. Before v2.1.336, `used_percentage` was a percentage of `context_window_size`."

여기서 두 가지가 갈림.

- **같은 필드가 두 가지를 가리킴.** auto-compact 가 켜져 있으면 분모가 auto-compact 창이고, 꺼져 있으면 모델 컨텍스트 창임. 상태줄 스크립트는 자기 세션의 `autoCompactEnabled` 를 모르므로, **퍼센트만 읽는 스크립트는 자기가 무엇의 퍼센트를 그리고 있는지 알 수 없음.** 모델 창 기준으로 그리려면 `total_input_tokens * 100 / context_window_size` 를 직접 계산해야 함
- **임계값의 뜻이 조용히 바뀜.** 80% 에서 경고하던 게이지가 2.1.336 이전에는 1M 의 80%(약 800K)였고 지금은 400K 의 80%(약 320K)임. 코드를 안 고쳤는데 경고가 2.5배 빨리 뜨는 쪽으로 이동했음

이 변경이 계기판 쪽 버그를 같이 데려왔다는 증거가 v2.1.335 에 있음.

> "[VSCode] Fixed the context usage indicator showing full after a session went back from the 400K auto-compact window to 1M"

**창을 400K 에서 1M 으로 되돌린 세션의 표시가 꽉 찬 상태로 남아 있었다**는 뜻임. 창 전환 자체가 관측 가능한 사건이고, 전환 직후의 표시를 믿으면 안 된다는 것도 같이 알려 줌.

상태줄 문서가 compaction 직후의 공백을 따로 적어 둔 것도 같은 성격임. `current_usage` 는 **`/compact` 이후 다음 API 호출 전까지 `null` 이거나 전부 0** 이고, 캐시 진단의 `recache_tokens_if_cold` 도 **compaction 직후에는 `null`** 임. compaction 이 잦아지면 **계기판이 비어 있는 구간도 같이 잦아짐.**

## 비용 방향이 문서로 결정되지 않음

Anthropic 의 근거는 한 문장임.

> "Your later requests are smaller when compaction runs sooner, so long sessions use fewer tokens."

세션 안에 띄우는 안내도 같은 말을 함.

> "This session is on auto, which now autocompacts near 400k tokens instead of 1m to lower the cost of long sessions. To opt out, run /autocompact 1m."

맞는 방향이긴 한데 **반대쪽 항목이 계산에서 빠져 있음.** compaction 이 캐시를 다시 쓰게 만든다는 것은 같은 문서 묶음이 스스로 적어 둔 사실임. 상태줄의 캐시 진단 필드 설명이 이렇게 적음.

> "`expected_rebuilds` | Cache rebuilds that followed a compaction or a clearing of old tool results"

즉 **compaction 한 번은 캐시 재구축 한 번**이고, 재구축은 cache write 단가로 청구되는 쪽임. [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md)가 "가지치기의 역설"로 정리한 것이 정확히 이 자리고, [서버측 compaction](./2026-09-20-claude-api-compaction.md)이 그 재작성 비용을 **요약 하나 길이로 상한을 잡은** 경로라는 것도 이미 정리돼 있음. 그런데 **Claude Code 의 로컬 compaction 은 그 API 기능이 아님.** 대화를 로컬에서 요약해 다시 보내는 경로이고, 그래서 `usage.iterations` 처럼 compaction 몫을 따로 적는 필드도 이쪽에는 없음.

그러므로 판단은 이렇게 갈라 두는 편이 안전함. **"요청이 작아진다"는 쪽은 문서로 확인된 효과고, "compaction 이 2.5배 잦아진다"는 쪽의 비용은 문서에 수치가 없음.** 둘을 비교한 측정은 **확인할 수 없었음.** 긴 세션을 많이 돌리는 레포라면 [Usage and Cost Analytics API](./2026-10-29-usage-cost-analytics-api.md)로 12-01 전후를 갈라 보는 편이 추정보다 빠름. 단 그쪽 데이터는 **4시간(최대 24시간) 지연**이고 월말 뒤 약 7일까지 수정되므로, 12-01 직후에 본 숫자로 결론을 내면 안 됨.

## Haiku 5.5 에서는 가격 구간과 정면으로 어긋남

이 저장소가 [Claude Haiku 5.5](../models/2026-10-07-claude-haiku-5-5.md)를 "프롬프트가 10만 토큰을 넘는 순간 단가가 5배가 되는 모델"로 적어 뒀음. Claude Code 문서는 같은 모델에 대해 두 사실을 나란히 적음.

> "A Haiku 5.5 request costs more per token when its prompt is longer than 100K tokens."

> "By default, a Haiku 5.5 session compacts near 400K tokens, or later in some cases. To compact earlier, set a smaller auto-compact window for the model."

**기본 설정이 5배 구간 안에서 한참 더 달리게 둔다는 뜻임.** 단가가 갈리는 지점이 100K 인데 compaction 은 약 367K 에서 돌므로, 그 사이 구간의 요청은 전부 비싼 쪽 단가로 나감. 400K 로 내려온 것이 Haiku 5.5 에서는 **충분히 내려온 것이 아님.**

싸게 쓰려고 Haiku 5.5 를 고른 세션이면 `/autocompact` 를 직접 걸어야 함. 문서가 받는 최소값이 **100,000 토큰**이므로 `/autocompact 100k` 가 가능한 가장 낮은 설정임. 그 아래로는 설정할 수 없고, 그래서 **5배 구간을 완전히 피하는 설정은 없음.** 캐시 재구축이 늘어나는 쪽과 저울질해야 하는 것도 그대로임.

## 창을 설정하는 네 자리와 우선순위

문서가 적은 순서를 높은 쪽부터 정리하면 이렇게 됨.

| 순위 | 수단 | 범위 |
|---|---|---|
| 1 | `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 환경변수 | 그 환경에서 뜨는 세션 전부. 명령·플래그·설정 키를 전부 이김 |
| 2 | `--autocompact` 플래그 | 그 실행 하나. **managed settings 까지 덮음**, 저장은 안 됨 |
| 3 | `/autocompact <값>` 또는 `/config` 의 **Auto-compact window** 행 | 현재 모델. 사용자 설정의 `modelSettings` 에 모델별로 저장됨 |
| 4 | 설정 파일의 `autoCompactWindow` | 모든 모델. 같은 파일 안에서는 3번이 우선 |

`/config` 행은 **v2.1.334 이상**에서 보이고, 모델별 저장(`modelSettings.autoCompactWindow`)은 **v2.1.288 이상**임. `"auto"` 를 넣으면 모델에 맞춰진 창으로 되돌아감.

그리고 어느 경로로 넣어도 **모델 컨텍스트 창에서 상한이 걸림.**

> "Whichever way you set the window, Claude Code caps it at the model's context window."

여기 함정이 하나 있음. 명령과 환경변수가 **같은 숫자를 다르게 읽음.**

| 입력 | 해석 |
|---|---|
| `/autocompact 200` | **200,000 토큰** (100~1000 은 천 단위로 읽음) |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200` | **200 토큰.** 최소값 미달이라 100K 로 올려 받고 경고가 뜸 |

문서가 못을 박아 뒀음.

> "A number with no suffix is read as that many tokens, so `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200` means 200 tokens even though `/autocompact 200` means 200,000."

**CI 스크립트에서 터미널 습관대로 쓰면 걸리는 자리임.** `k`·`M` 접미사는 **v2.1.304 이상**에서 환경변수에도 통함. 서브에이전트 하나에만 창을 다르게 주는 경로도 문서가 따로 적어 뒀는데, 이 문서는 거기까지 확인하지 않았음.

## 고정 임계값이라는 축에서 보면 후퇴임

이 저장소에 [SelfCompact](./2026-06-22-self-compacting-agents.md)가 있음. 그 논문의 측정 결과를 한 줄로 줄이면 **"언제 줄이는가가 줄이는가보다 결과를 더 크게 가른다"** 이고, 지는 쪽으로 측정된 것이 **토큰 임계값에 닿으면 요약하는 방식**임. 진행 중인 계산의 중간 결과를 날려 버리기 때문임. 그 문서는 이미 [서버측 compaction](./2026-09-20-claude-api-compaction.md)의 threshold 모드 기본값 **`input_tokens` 150,000** 을 같은 패턴으로 지목해 뒀음.

이번 변경은 그 축에서 **같은 방식을 유지한 채 임계값을 낮춘 것**임. Claude Code 의 auto-compact 는 여전히 토큰 수로 발동하고, 400K 는 1M 보다 **더 자주 닿는 임계값**임. 그러니까 SelfCompact 가 측정한 손실, 즉 나쁜 자리에서 요약해서 생기는 손실은 **늘어나는 쪽**임. 비용은 줄고 그 손실은 늘어나는 교환인데, 릴리스 노트도 문서도 비용 쪽만 적음.

다만 Claude Code 쪽이 그 손실을 전부 방치하는 것은 아님. 무엇이 살아남는지를 문서가 표로 적어 뒀고, 로컬 하네스라서 디스크에서 다시 읽어 올 수 있는 것이 많음. 요약을 건너 살아나는 것 중 이번 변경에서 중요한 것 셋.

- **읽거나 고친 파일을 최근 수정 순으로 다섯 개까지 다시 읽음.** 단 **5,000 토큰을 넘는 파일은 내용 없이 경로 참조로만** 돌아옴(`Read` 가 아니라 `Referenced file` 로 표시됨). 큰 Swift 파일을 보던 중에 compaction 이 돌면 그 파일은 사실상 사라짐
- **발동한 스킬 본문은 다시 주입되지만 스킬당 5,000 토큰, 합계 25,000 토큰 상한이고 오래된 것부터 버림.** 잘릴 때 앞쪽을 남기므로 **중요한 지시를 `SKILL.md` 위쪽에 두라**고 문서가 적음
- **`paths:` 프론트매터가 붙은 규칙과 하위 디렉터리의 CLAUDE.md 는 요약돼 사라짐.** 꼭 살려야 하는 규칙은 `paths:` 를 떼거나 프로젝트 루트 CLAUDE.md 로 옮기라고 적음. compaction 이 잦아지면 **경로 범위 규칙이 사라지는 횟수도 같이 잦아짐**

마지막 줄은 이번 변경과 직접 맞물림. 경로 범위 규칙은 지시 파일을 작게 유지하려고 쓰는 수단인데, 위에서 본 대로 지시 파일을 작게 유지하는 것은 창이 올라가지 않게 하는 수단이기도 함. **같은 선택이 한쪽에서는 이득이고 다른 쪽에서는 손실임.** 어느 쪽이 큰지는 레포마다 다르고, 문서가 답을 주지 않음.

## 유휴 compaction 은 별개 축이고 200K 에서 돎

창을 400K 로 내린 것과 섞이기 쉬운 설정이 하나 더 있음. `idleCompaction` 임. **기본이 켜져 있고**, 조건을 전부 만족하는 대화를 **자리를 떠난 동안 요약함.**

| 조건 | 값 |
|---|---|
| 세션 | 대화형 터미널, VS Code 채팅 패널, Desktop 의 Code 탭(로컬 또는 SSH) |
| auto-compaction | `autoCompactEnabled` 가 켜져 있어야 함 |
| 프롬프트 캐시 | **1시간 TTL** 위의 대화여야 함 |
| 크기 | 컨텍스트가 **기본 200,000 토큰**에 닿았어야 함 (`CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` 로 변경) |
| 유휴 시간 | 마지막 요청에서 **약 1시간**, 그 동안 기계가 깨어 있어야 함 |

**발동 기준이 200K 이므로 400K 창보다 먼저임.** 즉 점심 먹고 돌아온 세션은 auto-compact 창에 닿기 전에 이미 요약돼 있을 수 있고, 문서도 "설정한 크기보다 아래에서 compaction 될 수 있다"고 적음. `/autocompact 1M` 으로 창을 되돌려 놓아도 이쪽은 따로 끄지 않으면 그대로 돎.

끄는 방법은 `idleCompaction: false` 이거나 `/config` 의 **Idle compaction** 행임(**v2.1.302 이상**). 터미널 쪽 단서는 `Compacted while idle, before the prompt cache expired` 로 시작하는 줄임. **1시간 TTL 조건이 붙어 있다는 것이 성격을 말해 줌.** 캐시가 만료되기 직전에 요약해서, 어차피 버려질 캐시로 요약 비용을 치르는 설계임.

## 자동 compaction 이 실패하는 쪽도 같이 손봄

v2.1.336 이 **"자동 compaction 이 포기한 시점을 알리는 줄"** 을 붙였음. 그 전까지는 포기해도 화면에 그 사실이 안 적혔다는 뜻으로 읽힘. 에러 문서가 실패 모양을 몇 가지로 갈라 적어 둔 것과 같이 보면 자리가 잡힘.

| 모양 | 뜻 |
|---|---|
| `Context limit reached · /compact or /clear to continue` | 대화형 세션에서 `Prompt is too long` 이 보이는 형태 |
| `… · auto-compact is off · /config to turn it on` | 사용자 설정에서 auto-compact 를 꺼 둔 경우에만 붙음 (**v2.1.235 이상**) |
| `Prompt is too long · automatic compaction failed: <원인>` | 자동 compaction 이 **다른 에러로** 실패함. 원인을 먼저 풀어야 `/compact` 도 됨 (**v2.1.229 이상**) |

그리고 v2.1.334 가 고친 항목 둘이 이 자리에 직접 붙음. **응답이 글자를 쓰기 전에 출력 토큰 상한에 닿은 경우** 불필요한 auto-compaction 이나 거짓 "Prompt is too long" 이 나던 것, 그리고 **auto-compact 를 꺼 둔 세션에서 `/context` 가 compact 버퍼를 사용 중인 공간으로 그리던 것**임. 둘 다 "계기판이 거짓말을 하던" 쪽이고, 이번 주 변경의 성격이 창 크기 하나가 아니라 **창과 그 창을 읽는 눈금을 같이 손본 것**이라는 걸 보여줌.

v2.1.334 가 고친 것 중에 `/compact` 와 auto-compact 가 **모델의 초안 메모를 대화 요약 앞에 남기던 것**도 있음. 요약 품질 쪽 문제이고, 이 저장소가 [서버측 compaction](./2026-09-20-claude-api-compaction.md)에서 "무엇을 버릴지를 서버가 정한다"고 적은 것의 로컬 버전임. 로컬이라 고칠 수 있었다는 차이가 있음.

## 지금 할 일

창을 되돌릴지 말지는 레포마다 다르고 문서도 `auto` 를 권장으로 적음. 되돌리기 전에 먼저 확인할 것이 셋임.

1. **`/autocompact` 를 값 없이 쳐서 현재 창을 봄.** 400K 가 아니면 위의 "늦게 compaction 되는 네 가지" 중 어디에 걸린 것인지 확인. 특히 `Raised this conversation's auto-compact window` 안내가 떴으면 **창을 올려 받은 게 아니라 지시 파일이 큰 것**임
2. **상태줄 스크립트의 분모를 확인함.** `used_percentage` 를 쓰는 스크립트가 있으면 지금 400K 기준으로 돌고 있음. 모델 창 기준으로 보려면 `total_input_tokens * 100 / context_window_size` 로 바꿈. 임계값을 그대로 둘지는 **무엇을 경고하려던 것인지**에 달려 있음. 컨텍스트가 터지는 것을 경고하려던 것이면 바꿀 필요가 없고, compaction 이 임박한 것을 경고하려던 것이면 지금 쪽이 오히려 맞음
3. **Haiku 5.5 를 쓰는 세션이 있으면 `/autocompact 100k` 를 검토함.** 기본값은 5배 단가 구간을 한참 달림

그리고 롤아웃이 균일하지 않으므로 **버전만 보고 창을 단정하지 말 것.** 같은 v2.1.334 라도 직접 Anthropic API 를 타면서 텔레메트리를 켜 둔 세션은 아직 400K 가 아닐 수 있음.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [서버측 compaction](./2026-09-20-claude-api-compaction.md) | 같은 일을 서버가 하는 경로. 재작성 비용이 요약 하나 길이로 상한이 잡히고 `usage.iterations` 로 몫이 보이는데, **Claude Code 의 로컬 compaction 에는 둘 다 없음** |
| [SelfCompact](./2026-06-22-self-compacting-agents.md) | 고정 토큰 임계값이 지는 쪽이라고 측정한 논문. 이번 변경은 **방식을 유지한 채 임계값만 낮춘 것**이라 그 손실은 늘어나는 방향 |
| [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md) | "가지치기의 역설". compaction 이 2.5배 잦아지면 캐시 재구축도 같이 잦아짐 |
| [Cache diagnostics](./2026-09-23-prompt-cache-diagnostics.md) | compaction 이 `expected_rebuilds` 로 잡히는 자리. 그 문서가 **서버측 compaction 을 켠 대화의 진단 동작을 미확인으로** 남겨 둔 것과 같은 공백이 로컬 쪽에도 있음 |
| [Claude Haiku 5.5](../models/2026-10-07-claude-haiku-5-5.md) | 100K 에서 단가가 5배인데 기본 compaction 지점이 약 367K 임. 400K 가 이 모델에는 **충분히 낮지 않음** |
| [Claude Code 의 effort 해석 순서](./2026-10-27-claude-code-effort-resolution.md) | 같은 `modelSettings` 키 안에 effort 와 `autoCompactWindow` 가 모델별로 나란히 저장됨. 그 문서가 다루지 않겠다고 적은 compaction 축이 이 문서임 |
| [Usage and Cost Analytics API](./2026-10-29-usage-cost-analytics-api.md) | 12-01 전후를 갈라 보는 수단. 다만 **4시간(최대 24시간) 지연**과 월말 이후 수정 때문에 직후 수치로 결론을 내면 안 됨 |
| [대규모 AI 코딩 비용 관리](./2026-08-07-managing-ai-coding-costs.md) | 레버 4 가 "compaction·압축을 더 자주"임. 하네스 기본값이 그 레버를 **사용자 대신 당긴 사례**이고, 같은 레버의 캐싱 항목과 방향이 반대인 것도 그 글에 이미 있음 |
| [/doctor prompt-audit](../prompting/2026-09-25-claude-md-prompt-audit.md) | 지시 파일을 줄이는 이유에 창 크기 축이 붙음. "Autocompact is thrashing" 이 이제 범인 파일을 지목함 |

## 짚어야 할 것

- **릴리스 노트와 공식 문서만 읽었고 직접 돌려보지 않았음.** 400K 가 실제로 적용된 세션을 띄워 `/autocompact` 로 확인하거나, compaction 전후의 캐시 수치를 재 보지는 않았음. 약 367K·약 967K 라는 숫자도 문서 문언이고 측정값이 아님
- **"일찍 compaction 하면 긴 세션이 토큰을 덜 쓴다"는 주장의 수치가 없음.** Anthropic 은 방향만 적었고, 늘어난 캐시 재구축 비용을 빼고도 남는지는 어느 문서에도 없음. **확인할 수 없었음.** 이 문서가 "비용이 준다"고 읽히면 안 됨
- **롤아웃 범위를 확인할 수 없었음.** 릴리스 노트가 "rolling out; on now with third-party providers or telemetry off" 까지만 적음. 직접 Anthropic API 를 타면서 텔레메트리를 켠 세션이 언제 400K 로 넘어가는지, 지금 넘어갔는지는 문서에 없음
- **`-p` 와 SDK 실행에 적용된다는 것은 릴리스 노트 한 줄뿐임.** CI 에서 긴 대화를 굴리는 구성이 조용히 400K 로 내려갔을 수 있는데, 그 경로의 동작을 따로 적은 문서를 찾지 못했음
- **"약 367K" 와 "약 180K" 의 근거가 공개돼 있지 않음.** 400K 의 92%, 그리고 창을 올리는 지시 파일 임계값인데, 왜 그 값인지는 문서에 없음
- **상태줄 분모 변경을 `/context` 쪽 표시와 대조하지 못했음.** 릴리스 노트가 "like `/context`" 라고 적었으므로 `/context` 는 그 전부터 auto-compact 창 기준이었던 것으로 읽히는데, 그 시점이 언제부터인지는 **확인할 수 없었음**
- **서브에이전트별 auto-compact 창은 다루지 않았음.** 문서가 별도 경로로 적어 뒀지만 이 문서에서 확인하지 않음
- **엔터프라이즈 배포 쪽 설정은 범위에서 뺐음.** managed settings 로 조직 전체 창을 고정하는 경로가 문서에 있으나 이 저장소의 관심 밖임
- 원문 릴리스 노트와 문서 본문에 독자나 도구를 향한 지시문·명령문은 없었음

## 유효기간

**2026-12-04 확인 기준이고 Claude Code 최신 릴리스가 v2.1.336 시점임.** 릴리스가 하루에 하나씩 올라오는 프로젝트라 버전 번호는 읽는 시점에 이미 낡았다고 보는 게 맞음. 위 표를 갱신하려 들지 말고 [Model configuration](https://code.claude.com/docs/en/model-config)의 `Context window and auto-compaction` 절을 다시 읽는 편이 빠름. 다시 볼 때 확인할 것 넷. **`auto` 값이 400K 에서 또 움직였는지**(문서가 "Anthropic continues to evaluate `auto` for future models and can set a different window" 라고 적어 둠), **롤아웃이 전 경로로 끝났는지**, **"일찍 compaction 하면 싸다"는 주장에 수치가 붙었는지**, 그리고 **상태줄 `used_percentage` 의 분모가 또 바뀌었는지.** 버전별 변경은 `gh api repos/anthropics/claude-code/releases` 로 받아 `autocompact`·`auto-compact`·`400k` 줄만 훑어도 대부분 잡힘.
