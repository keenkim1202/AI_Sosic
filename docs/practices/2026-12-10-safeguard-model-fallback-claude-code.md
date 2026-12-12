---
title: 세이프가드가 모델을 갈아 버릴 때, Claude Code 의 내용 기반 폴백이 세션에 남기는 것
source: https://code.claude.com/docs/en/model-config
author: Anthropic
published: 2026-12-10
collected: 2026-12-12
tags: [claude-code, claude, routing, guardrail, effort, prompt-caching, llm-cost]
---

출처: [Model configuration, Claude Code Docs](https://code.claude.com/docs/en/model-config) (`Automatic model fallback` 절) · [`switchModelsOnFlag`, Settings reference](https://code.claude.com/docs/en/settings-reference#switchmodelsonflag) · [Claude Code v2.1.345 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) (`gh api` 로 받은 `published_at` 이 **2026-12-10T22:04:55Z**) · [Why Claude switched models in your conversation with Fable models](https://support.claude.com/en/articles/15363606) · [Opus 5 / Opus 5.5 쪽 같은 문서](https://support.claude.com/en/articles/16049681-why-claude-switched-models-in-your-conversation-with-opus-5-or-opus-5-5) (전부 **2026-12-12 확인**)

## 요약

세이프가드 분류기가 요청을 플래그하면 Claude Code 가 그 요청을 **폴백 모델에서 다시 돌리고, 세션이 그 모델에 그대로 남음.** 모델이 과부하일 때 한 턴만 갈아타는 `fallbackModel` 체인과는 별개 장치이고, 문서가 전자를 **내용 기반(content-based)**, 후자를 **가용성 기반**으로 갈라 적음. **2026-12-10 의 v2.1.345** 가 여기에 **cryptanalysis 범주**를 추가했고, 매핑은 **Fable 5.2 → Fable 5.1, Opus 5.5 → Opus 5** 임.

실무에서 걸리는 것은 범주가 아니라 전환 뒤에 남는 것들임. 셋임. **세션 모델이 바뀐 채 유지되고**, **effort 는 플래그된 요청이 돌던 레벨을 그대로 끌고 가고**(Opus 5.5 의 `medium` 이 기본이 `high` 인 Opus 4.8 에서도 `medium` 으로 남음), **서브에이전트는 물어보지 않음.** 그리고 분류기는 내가 방금 쓴 메시지만 보지 않음. 문서 표현이 "The checks also review everything the model reads, not just your latest message" 라서, **CLAUDE.md 와 git status 가 실려 가는 세션 첫 요청이 플래그될 수 있음.**

## 범주별 폴백 대상

내용 기반 폴백의 대상 모델은 **Fable 계열, Opus 5.5, Sonnet 5.5, Opus 5** 넷임. 폴백 대상은 "무엇이 플래그됐나" 가 아니라 **"어느 모델이 거절했나"** 로 갈림.

| 거절한 모델 | 사이버 | 생물 | cryptanalysis |
|---|---|---|---|
| Fable 5.2 | Opus 4.8 | Opus 5 | **Fable 5.1** |
| Fable 5.1 · Fable 5 | Opus 4.8 | Opus 5 | 문서에 매핑 없음 |
| Opus 5.5 | Opus 4.8 | Opus 5 | **Opus 5** |
| Sonnet 5.5 | Sonnet 5 | **거절로 끝남** | 문서에 매핑 없음 |
| Opus 5 | Opus 4.8 | **거절로 끝남** | 문서에 매핑 없음 |

Sonnet 5.5 의 생물 플래그와 Opus 5 의 생물 플래그가 폴백 없이 거절로 끝나는 이유를 문서가 각각 적어 둠. 앞은 생물 폴백 모델이 없어서, 뒤는 **Opus 5 자신이 생물 분류기를 돌리고 그 아래가 없어서**임. 그래서 Fable 이나 Opus 5.5 에서 생물 쪽 작업을 하면 **첫 플래그에서 Opus 5 로 내려가고, 그다음 플래그부터는 거절만 돌아옴.** 추론을 꺼내라고 밀어붙이는 요청(distillation, `reasoning_extraction`)은 폴백 자체가 없음. 이 저장소의 [Claude Opus 5.5](../models/2026-09-22-claude-opus-5-5.md)가 API 쪽에서 같은 범주를 이미 정리해 둠.

Fable 계열의 세이프가드 층위는 [Claude Fable 5.1](../models/2026-09-01-claude-fable-5-1.md)에 적어 둔 대로 Mythos 와 능력이 같고 심사 프로그램만 다른 축임. 위 표는 심사를 통과하지 않은 기본 상태 기준임.

## 첫 요청이 플래그되는 자리

이 절이 이 문서에서 제일 실무적임. 문서가 직접 적음. **세션의 첫 요청이 플래그될 수 있고**, 이유는 그 요청이 워크스페이스 컨텍스트, 즉 **CLAUDE.md 내용과 git status** 를 싣고 가기 때문임. 보안이나 생물 쪽 자료가 들어 있는 저장소는 **그 컨텍스트만으로 분류기를 건드림.**

문서가 같이 준 진단 경로가 `claude --safe-mode` 임. 커스터마이징(CLAUDE.md, 스킬, MCP 서버, 훅)을 끈 세션으로 띄워서 **플래그의 원인이 내 설정인지 가름.** 단 **git status 와 디렉터리 이름은 그래도 들어감.**

여기서 [CLAUDE.md 프롬프트 감사](../prompting/2026-09-25-claude-md-prompt-audit.md)와 방향이 맞물림. 그쪽은 낡은 지시와 모순을 빼라는 얘기였는데, 이 문서 기준으로는 **CLAUDE.md 가 모델 선택까지 바꿀 수 있는 입력**이라는 항목이 하나 더 붙음. 지시 파일을 줄이는 작업이 토큰만 아끼는 게 아님.

그리고 문서가 못을 박아 둔 문장 하나. 공격 보안, CTF, 생물 인접 코드베이스는 **"expected routing for these domains, not an account flag"** 임. 계정에 표시가 붙는 게 아니라 라우팅이 그렇게 도는 것임.

## 전환 뒤에 남는 것 셋

**1. 세션 모델.** 폴백이 한 번 일어나면 세션이 폴백 모델에서 계속 돎. 되돌리려면 `/model` 을 직접 쳐야 함. 지원 문서 쪽이 덧붙인 것이 더 고약한데, 원래 모델로 돌아가도 **플래그된 요청이 대화에 남아 있으면 같은 폴백이 또 걸림.** 그래서 프롬프트를 고쳐서 재시도하는 쪽을 권함.

**2. effort.** 전환 시점의 레벨이 폴백 모델로 그대로 넘어감. 문서의 예시가 **Opus 5.5 의 기본 `medium` 이 Opus 4.8 에서도 `medium`** 으로 남는다는 것이고, **Opus 4.8 자신의 기본은 `high`** 임. 즉 전환 뒤 세션은 폴백 모델의 기본보다 **한 단 아래**에서 돌 수 있음. [Claude Code 의 effort 해석 순서](./2026-10-27-claude-code-effort-resolution.md)가 "같은 모델도 하네스와 API 에서 기본값이 갈린다" 를 정리해 둔 그 자리에 경로가 하나 더 생긴 셈임. 레벨이 다시 풀리는 조건도 문서에 있음. **내가 직접 레벨을 고르거나, `/model` 로 모델을 고르거나, 세션을 나중에 이어 받으면** 끌려온 레벨이 끝남. 한 턴짜리(`ultrathink`, 스킬 프런트매터의 `effort`)는 그 턴까지만임. 현재 값은 `/effort status` 로 확인함.

**3. 프롬프트 캐시.** 문서가 내용 기반 폴백에 대해서는 캐시를 언급하지 않음. 가용성 기반 체인 쪽에만 "한 턴 콜드 캐시" 가 적혀 있음. 다만 캐시가 모델별이라는 것은 이 저장소가 [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md)에서 정리한 전제이고, 내용 기반 폴백은 **세션이 새 모델에 머물기 때문에** 한 턴이 아니라 그 뒤 대화 전체가 새 모델 캐시 위에서 돎. 긴 세션에서 전환이 일어나면 prefix 를 한 번 다시 write 하게 된다는 뜻임. **문서에 적힌 서술이 아니라 두 사실을 합친 추론임.**

## 묻게 만들기, 그리고 못 묻는 자리

`/config` 의 **Switch models when a message is flagged** 에서 **Ask each time** 을 고르거나 설정 파일에 `switchModelsOnFlag: false` 를 넣으면, 전환 직전에 멈추고 **폴백 모델로 갈지 프롬프트를 고쳐 재시도할지** 묻게 됨. 기본값은 **unset 이고 동작은 자동 전환**임. 대화형 세션에서 첫 전환 때 "앞으로 자동으로 할까" 를 한 번 물을 수 있고, 거기서 고른 값이 사용자 설정에 그 키로 저장됨. 질문을 그냥 닫으면 아무것도 저장되지 않고 다음에 또 물음.

**Ask each time 으로 둬도 못 묻는 자리가 있음.** 문서가 나열한 것들임.

| 자리 | 일어나는 것 |
|---|---|
| 폴백 모델이 없는 범주 | 질문 없이 거절로 끝남 (Opus 5 · Sonnet 5.5 의 생물) |
| 비대화형(`-p`)과 대화를 띄울 수 없는 SDK | 질문 없이 턴이 거절로 끝남 |
| Agent 툴이 띄운 서브에이전트 | 묻지 않음. **서브에이전트가 실패함** |
| 모바일 앱의 클라우드 세션 | 프롬프트를 고쳐 재시도하는 선택지가 없음. 모델을 갈거나 데스크톱에서 이어야 함 |
| `availableModels` 가 폴백 대상을 막은 경우 | 질문 없이 거절로 끝나고 세션 모델은 그대로 |

서브에이전트 줄이 가장 조용한 실패임. **Ask each time** 상태에서 서브에이전트의 요청이 플래그되면 `Agent terminated early due to an API error` 와 거절 메시지로 끝나고, 그 에러를 받은 본 대화의 Claude 가 **미완성 작업을 어떻게 할지 스스로 판단함.** 서브에이전트도 전환하게 하려면 **Switch automatically** 를 골라야 하는데, 그러면 **본 대화도 묻지 않고 전환됨.** 둘을 따로 둘 수 없음. v2.1.318 이전에는 어느 쪽을 골랐든 서브에이전트가 폴백 모델로 재시도했음.

`availableModels` 줄도 같이 봐야 함. 조직이나 내 설정이 모델 목록을 좁혀 두면 **폴백 대상이 목록 밖이라 전환이 아예 일어나지 않고**, 거절이 일반 에러로 보임. 모델을 좁히는 설정이 거절률을 올리는 경로임.

## 서드파티 배포에서는 식별부터

Bedrock, Google Cloud Agent Platform, Microsoft Foundry 에서는 모델 ID 가 공급자별이라, **Claude Code 가 거절한 모델과 폴백 대상 둘 다를 알아볼 수 있을 때만** 전환이 돎. 문서가 요구하는 것은 소스 모델 핀(`ANTHROPIC_DEFAULT_FABLE_MODEL`, 전체 모델 ID, `modelOverrides`)과 **해석되는 Opus 타깃**(`ANTHROPIC_DEFAULT_OPUS_MODEL` 또는 공급자 목록의 Opus 4.8 항목)임. Opus 타깃이 없으면 **Sonnet 5.5 를 포함해 모든 소스 모델에서 폴백이 꺼짐.** 그리고 폴백 모델의 컨텍스트 창이 세션보다 작으면 전환하지 않음. 이쪽 공급자에서는 소스 모델이 기본으로 1M 창에서 도니까 **같이 1M 인 모델을 핀으로 박아야** 함.

## API 를 직접 칠 때와 갈리는 지점

지원 문서가 명시함. **API 에서는 자동 전환이 기본으로 안 켜져 있음.** 개발자가 `fallbacks` 를 설정해야 하고, 설정하기 전에는 **200 에 stop reason 으로 거절이 돌아옴.** 이 저장소의 [거절 청구와 fallback](./2026-09-24-refusal-billing-and-fallback.md)이 그 경로와 청구를 이미 정리해 뒀고, 이 문서는 그 위에 **하네스가 알아서 갈아 버리는 층**을 얹는 것임. 두 층을 섞어 읽으면 안 되는 이유가 하나 있음. API 쪽은 거절 범주별로 **폴백 크레딧**이 캐시 write 차액을 메워 주는 장치가 붙어 있는데, Claude Code 의 내용 기반 폴백에 그 크레딧이 적용되는지는 **위 출처들로 확인할 수 없었음.**

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [거절 청구와 fallback](./2026-09-24-refusal-billing-and-fallback.md) | 같은 거절을 API 층에서 다룸. 서버측 `fallbacks`, 폴백 크레딧, 200 으로 오는 거절의 과금 |
| [Claude Code 의 effort 해석 순서](./2026-10-27-claude-code-effort-resolution.md) | 전환 뒤 effort 가 폴백 모델의 기본을 따르지 않는 경로. 같은 `model-config` 문서의 다른 절임 |
| [Claude Opus 5.5](../models/2026-09-22-claude-opus-5-5.md) | 세이프가드 범주와 `reasoning_extraction` 거절이 폴백 없이 돌아오는 것 |
| [Claude Fable 5.1](../models/2026-09-01-claude-fable-5-1.md) | 모델을 갈아타면 thinking 블록이 조용히 버려지는 문제. 폴백도 모델을 갈아타는 경로임 |
| [CLAUDE.md 프롬프트 감사](../prompting/2026-09-25-claude-md-prompt-audit.md) | 지시 파일이 세션 첫 요청에 실려 분류기를 건드리는 입력이 됨 |
| [모델 은퇴 일정](../models/2026-09-30-claude-model-retirement-schedule.md) | 사이버 폴백 대상이 Opus 4.8 이라서, 그 모델의 수명이 폴백 경로의 수명임 |
| [Prompt Caching In Agents](../agents/2026-07-22-prompt-caching-in-agents.md) | 캐시가 모델별이라는 전제. 세션이 폴백 모델에 남는 동안의 비용 |

## 짚어야 할 것

- **cryptanalysis 범주의 출처가 릴리스 노트 쪽임.** `model-config` 문서는 분류기가 "most often flag cybersecurity and biology content" 까지만 적고 cryptanalysis 매핑을 표에 넣지 않았음. Fable 5.2 → Fable 5.1 은 지원 문서에, Opus 5.5 → Opus 5 는 v2.1.345 릴리스 노트와 지원 문서에 있음. **Fable 5.1 과 Fable 5 에서 cryptanalysis 가 플래그될 때 어디로 가는지는 확인할 수 없었음**
- **v2.1.345 이전에 Claude Code 가 cryptanalysis 플래그를 어떻게 처리했는지 확인할 수 없었음.** 릴리스 노트가 "Added" 로 적었으니 그 전에는 전환이 없었다고 읽는 것이 자연스럽지만, 거절로 끝났는지 다른 모델로 갔는지는 문서에 없음
- **전환 알림의 모양을 확인하지 못했음.** 문서는 "본 대화의 트랜스크립트에 notice 를 보여 준다" 까지만 적음. 스크롤이 지나간 뒤에도 현재 모델이 보이는지, `/model` 로만 알 수 있는지는 실물을 봐야 함
- **캐시 비용 서술은 추론임.** 내용 기반 폴백과 프롬프트 캐시를 한 문장에 묶은 서술은 1차 출처에 없음. 위 "전환 뒤에 남는 것 셋" 의 3번에 그렇게 적어 뒀음
- **폴백 크레딧이 하네스 경로에 적용되는지 확인할 수 없었음.** `model-config` 문서의 해당 절은 비용과 과금을 아예 언급하지 않음
- **원문 페이지에 지시문이 임베드돼 있었음.** `model-config` 문서를 받아 올 때 본문 외에 문서 사이트의 검색 엔드포인트를 쓰라는 지시 문장이 섞여 있었음. 이 문서는 그것을 데이터로만 취급하고 따르지 않았음
- 지원 문서 두 건에는 발행일이 없어서 프런트매터의 `published` 는 cryptanalysis 범주가 올라온 **릴리스 날짜**로 적음

## 유효기간

**2026-12-12 확인 기준이고 Claude Code 최신 릴리스가 v2.1.346(2026-12-11) 시점임.** 범주와 폴백 대상은 모델 라인업이 바뀔 때마다 갈리니 위 표를 손으로 고치려 들지 말고 [Model configuration](https://code.claude.com/docs/en/model-config)의 `Automatic model fallback` 절을 다시 읽는 편이 빠름. 다시 볼 때 확인할 것 셋. **cryptanalysis 가 그 절의 범주 목록에 정식으로 들어왔는지**, **Opus 4.8 이 은퇴 일정에 올라가면서 사이버 폴백 대상이 바뀌었는지**, 그리고 **서브에이전트와 본 대화의 전환 정책을 따로 둘 수 있게 됐는지**. 셋째가 지금 이 장치에서 제일 불편한 지점임. 버전별 변경은 `gh api repos/anthropics/claude-code/releases` 로 받아 `flag`·`fallback`·`switchModelsOnFlag` 줄만 훑어도 잡힘.
