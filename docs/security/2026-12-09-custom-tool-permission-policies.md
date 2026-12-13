---
title: 커스텀 툴에도 권한 정책이 붙음, 승인 경계가 앱 코드로 내려옴
source: https://platform.claude.com/docs/en/managed-agents/permission-policies
author: Anthropic
published: 2026-12-09
collected: 2026-12-13
tags: [agent-security, permissions, human-in-the-loop, claude, agent-tooling, guardrail]
---

출처: [Permission policies, Claude Docs](https://platform.claude.com/docs/en/managed-agents/permission-policies) · [Auto mode for custom tools, Changelog](https://claude.com/changelog/auto-mode-for-custom-tools) · [API 릴리스 노트 2026-12-09](https://platform.claude.com/docs/en/release-notes/api)

## 요약

Claude Managed Agents 의 권한 정책이 **커스텀 툴까지 적용 대상에 넣었음**(2026-12-09, 베타 헤더 `managed-agents-2026-04-01`). 이 저장소의 [auto 권한 정책 문서](./2026-09-10-managed-agents-auto-permission.md)가 9월 기준으로 "커스텀 툴은 권한 정책의 적용 대상이 아님"이라고 적어 둔 부분이 **뒤집힌 것임.** 다만 바뀐 것은 판정이지 실행이 아님. **커스텀 툴은 여전히 내 애플리케이션이 돌리므로, 서버 판정을 읽고 따르는 책임도 내 코드에 남음.** 그래서 정책만 걸고 분기 코드를 안 쓰면 **거부된 호출이 그대로 실행됨.** 기본값은 **`always_allow`** 이고, 그 기본값이 **이제 API 응답에 실려 나옴.** 구버전 `ant` 로 `ant apply` 를 돌리기 전에 CLI 를 올려야 하는 이유가 이것임.

## 무엇이 바뀌었나

정책 세 값 자체는 그대로고, 적용 대상이 셋으로 늘었음.

| 대상 | API 기본값 | 실행 주체 |
|---|---|---|
| agent 툴셋(`agent_toolset_20260401`) | `always_allow` | 서버 |
| MCP 툴셋(`mcp_toolset`) | `always_ask` | 서버 |
| **커스텀 툴(`custom`)** | **`always_allow`** | **내 애플리케이션** |

마지막 줄이 이번에 생긴 것임. 그리고 문서가 `auto` 절에 한 줄을 박아 뒀음. **"No toolset uses `auto` by default in the API."** 9월 문서가 재확인 과제로 남긴 "어느 툴셋의 기본값이 `auto` 로 바뀌었는지"에 대한 답이 **아직 어느 쪽도 아님**으로 유지됐다는 뜻임. 단 Amazon Bedrock 은 예외인데 아래에서 따로 봄.

## 커스텀 툴에 정책을 거는 법

툴셋처럼 `default_config` 나 `configs` 가 아니라 **커스텀 툴 정의 안에 `permission_policy` 를 직접 넣음.**

```json
{
  "type": "custom",
  "name": "add_ticket_note",
  "description": "Add an internal note to one support ticket and return the note ID.",
  "input_schema": {
    "type": "object",
    "properties": {
      "ticket_id": {"type": "string", "description": "The ticket ID"},
      "note": {"type": "string", "description": "The text of the note"}
    },
    "required": ["ticket_id", "note"]
  },
  "permission_policy": {"type": "auto"}
}
```

여기에 설계에 바로 영향을 주는 문장이 하나 붙어 있음. **`auto` 일 때 서버는 툴의 이름과 description 에 의존해서 판정함.** 그래서 문서가 "이 툴이 무엇을 바꾸는지 description 에 적으라"고 요구함. 지금까지 description 은 모델이 툴을 고를 때 읽는 문자열이었는데, 이제 **같은 문자열이 권한 판정의 입력**이 됨. 모델 유도용으로 짧게 줄여 둔 description 이 그대로 판정 품질을 떨어뜨리는 자리임. 반대로 description 을 쓰는 쪽이 신뢰 경계 바깥이라면(플러그인이나 사용자 정의 툴을 받는 구조) 판정면이 그쪽으로 열림.

## 분기 코드를 안 쓰면 아무것도 안 막힘

문서가 커스텀 툴 절 첫 문단을 경고로 시작함.

> Before you set a policy on a custom tool, make sure your application acts on each call's outcome. Otherwise, it can run denied calls or calls that are waiting for approval.

즉 서버가 `deny` 를 내려도 **실행을 멈추는 주체는 서버가 아니라 내 앱임.** agent 툴셋이나 MCP 툴셋에서는 서버가 아예 안 돌리므로 정책을 거는 것만으로 효과가 났는데, 커스텀 툴은 **정책을 거는 것과 지키는 것이 분리돼 있음.** `agent.custom_tool_use` 이벤트의 `evaluated_permission` 값마다 할 일이 이렇게 갈림.

| 값 | 앱이 할 일 |
|---|---|
| `allow` | 툴을 돌리고 결과를 보냄 |
| `ask` | 먼저 승인·거부를 받고, 승인한 경우에만 돌림 |
| `deny` | 호출을 건너뜀. 에이전트는 거부됐다는 툴 결과를 받음 |

인터럽트 등으로 **실행 전에 닫힌 호출은 건너뛰라**는 항목도 같이 있음.

이 분기를 대신 해 주는 경로도 문서가 밝혀 뒀음. **Python SDK 2.16.0, TypeScript SDK 1.16.0, Go SDK 2.17.0 이상의 tool runner 와 environment worker** 가 이 로직을 처리함. 단 `ask` 호출의 confirmation 전송은 여전히 앱 몫임. 그리고 반대 방향의 경고가 더 중요함. **구버전 tool runner 와 environment worker 는 거부된 호출을 그냥 돌릴 수 있음.** 정책부터 켜고 SDK 를 나중에 올리는 순서로 가면, 정책을 걸어 둔 기간 전체가 "막힌 줄 알았는데 안 막힌" 구간이 됨. 문서의 처방은 **SDK 를 먼저 올리는 것**임.

## 응답 모양이 조용히 바뀐 것

릴리스 노트가 한 줄로 적어 둔 부분인데 운영에 먼저 걸림.

> API responses now show `always_allow` on custom tools with no policy, so update `ant` before your next `ant apply`.

정책을 안 건 커스텀 툴도 **응답에 `always_allow` 가 실려 나오게 됨.** 즉 요청을 안 바꿔도 응답 스키마가 달라졌음. `ant apply` 처럼 서버에서 받은 설정과 로컬 선언을 비교해 적용하는 도구는 **모르는 필드를 보고 틀어질 수 있는 자리**이고, 그래서 CLI 를 먼저 올리라고 적힌 것임. 직접 파싱하는 클라이언트도 같은 범주임. 9월 문서가 "모르는 `evaluation.type` 과 `reason_code` 를 견디게 작성하라"고 옮겨 둔 요구가 **툴 정의 쪽에도 똑같이 적용된 사례**로 읽으면 됨.

## 같은 reason_code 가 승인 대기와 거부 양쪽에 붙음

`auto` 판정 결과 표가 네 줄로 정리됐고, 9월 시점에는 없던 줄이 하나 있음.

| `evaluation` | 상위 `evaluated_permission` | 의미 |
|---|---|---|
| `{"type": "auto", "evaluated_permission": {"type": "allow"}}` | `allow` | 서버가 안전하다고 판정 |
| `{"type": "auto", "evaluated_permission": {"type": "ask", "reason_code": "indeterminate"}}` | `ask` | 판정이 서지 않아 승인 대기 |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "high_risk"}}` | `deny` | 고위험으로 판정 |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "indeterminate"}}` | `deny` | **판정 없이 거부.** 조직의 크레딧이 떨어졌거나 지출 한도에 걸린 경우가 예로 적힘 |

마지막 줄이 이번에 확인된 것이고, 여기서 두 가지가 따라 나옴.

첫째, **`indeterminate` 하나가 승인 대기와 거부 양쪽에 붙음.** `reason_code` 만 보고 분기하는 코드는 둘을 구분하지 못함. 갈라 보려면 `evaluated_permission.type` 을 같이 읽어야 함. 9월 문서는 `indeterminate` 를 승인 대기 쪽 코드로만 적어 뒀는데, 그 서술이 이제 절반만 맞음.

둘째, **과금 상태가 보안 판정 경로로 나옴.** 크레딧 소진과 지출 한도가 429 나 별도의 과금 에러가 아니라 **툴 호출 거부**로 떨어짐. 에이전트 입장에서는 `Permission to use {tool_name} has been denied.` 를 받고 다음 수를 찾으므로, **지갑이 빈 것과 그 호출이 위험한 것이 에이전트에게 같은 신호로 보임.** 비용 알림을 `auto` 거부율로 잡아 두면 고위험 판정과 섞이고, 반대로 보안 대시보드가 거부 급증을 경보로 쓰면 결제 사고에 보안 경보가 뜸. 둘을 가르는 유일한 표면이 이 `reason_code` 인데, 문서는 이 값을 **"클라이언트가 분기하고 감사 기록에 남기라고 있는 것이지 최종 사용자에게 보여줄 문구가 아니다"** 로 못 박아 뒀음. 사용자에게 "지금 결제 문제로 막혔다"를 보여주려면 그 매핑을 앱이 직접 들고 있어야 함.

## 플랫폼마다 갈리는 지점

| 플랫폼 | 이번 변경에서 다른 점 |
|---|---|
| Claude API, Claude Platform on AWS, Claude Models on Google Cloud(Anthropic managed) | 위 서술 그대로. 셋 다 베타 |
| Amazon Bedrock | **정책 없이 보낸 agent 툴셋과 MCP 툴셋이 `auto` 를 받음.** `auto` 가 없는 곳에서는 `always_ask`. 즉 기본값이 API 와 다름 |
| Amazon Bedrock, 자체 호스팅 | `agent.custom_tool_use` 이벤트에 `evaluated_permission` 이 **에이전트의 커스텀 툴 중 하나라도 `permission_policy` 를 설정한 경우에만** 실림 |

마지막 줄이 밟기 쉬움. 커스텀 툴 하나에만 정책을 걸어도 **그 에이전트의 모든 커스텀 툴 이벤트에 필드가 생기고**, 하나도 안 걸면 필드 자체가 없음. 필드 존재 여부로 "정책이 걸려 있다"를 판단하면 안 되고, **필드가 없을 때를 `always_allow` 로 읽는 기본값을 코드에 넣어 둬야 함.** 멀티 클라우드로 같은 이벤트 처리기를 돌리는 구조라면 여기서 갈림.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Managed Agents 의 auto 권한 정책](./2026-09-10-managed-agents-auto-permission.md) | **직접 갱신하는 관계임.** 그 문서의 "커스텀 툴은 권한 정책의 적용 대상이 아님"과 "`indeterminate` 는 승인 대기 쪽 코드"가 이번 변경으로 낡았음. 반면 `auto` 의 판정 근거(의도의 출처를 `user.message` 로 한정), 거부를 클라이언트가 못 뒤집는다는 점, "`auto` 는 사람 검문소가 아니다" 경고는 그대로 유효함 |
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](./2026-08-05-agent-approval-miss-rates.md) | 승인 경계를 어디에 둘지의 같은 문제. 이번 변경은 판정을 서버로 보내면서 **집행은 앱에 남겨서** 경계를 둘로 쪼갰음. 그 틈이 구버전 SDK 구간임 |
| [Managed Agents 의 웹 송신 제어](./2026-10-07-managed-agents-web-egress.md) | 같은 제품의 설정 표면이고, 거기서도 기본값(`networking`)이 조용히 바뀌는지가 재확인 과제였음. 이번에는 기본값이 아니라 **응답에 기본값이 드러나는 쪽**이 바뀐 사례 |
| [Managed Agents 의 동적 워크플로](../agents/2026-10-09-managed-agents-dynamic-workflows.md) | run 을 나열하는 엔드포인트가 없어 재접속 때 이벤트를 다시 긁어야 한다는 문제와 만남. 커스텀 툴 판정까지 이벤트 스트림에 들어오면서 놓치면 안 되는 이벤트가 늘었음 |
| [Claude Code 의 auto 모드 분류기](./2026-05-25-containing-claude-across-products.md) | 같은 회사가 같은 발상을 제품 쪽에 적용한 자리. 거기서는 분류기가 하네스 안에서 집행까지 하고, 여기서는 집행이 고객 코드로 내려감 |

## 짚어야 할 것

- **이 문서는 공식 문서·체인지로그·릴리스 노트만 읽고 정리한 것임.** 커스텀 툴에 `auto` 를 실제로 걸어 어떤 호출이 어느 쪽으로 가는지는 확인하지 않았음
- **`always_ask` 를 커스텀 툴에 걸었을 때의 전체 흐름을 커스텀 툴 기준으로 다시 적어 둔 곳은 못 찾았음.** 승인 요청 응답 절차는 `agent.tool_use`·`agent.mcp_tool_use`와 같은 `user.tool_confirmation` 경로로 묶여 서술돼 있고, 커스텀 툴에서 **승인 후 결과 전송과 confirmation 전송의 순서**가 문서에 따로 갈려 있지 않음. 확인할 수 없었음
- **description 이 판정 입력이 되면서 생기는 프롬프트 인젝션 면을 문서가 다루지 않음.** 9월 문서가 정리한 신뢰 경계는 `user.message` 였는데, 툴 정의 문자열은 그 경계 논의에 등장하지 않음. 툴 정의를 외부에서 받는 구조라면 스스로 판단해야 함
- **`auto` 검사 비용은 Anthropic 호스팅 Managed Agents 에서 청구되지 않는다고만 적혀 있음.** 다른 클라우드 플랫폼에서의 과금은 이 페이지로 **확인할 수 없었음**
- **거부율이나 오탐·미탐 수치가 여전히 없음.** 판정 주체가 분류기인지 모델인지도 밝혀져 있지 않고, 커스텀 툴이 들어오면서 판정면이 넓어졌는데 그에 대한 수치도 없음
- 베타임(`managed-agents-2026-04-01`). ZDR·HIPAA 둘 다 비적격으로 표시돼 있음(자체 호스팅의 Legacy ZDR 예외는 있음)

## 유효기간

**2026-12-13 확인 기준**이고 변경 자체는 **2026-12-09 릴리스 노트 항목**임. 베타라 필드 이름과 기본값이 움직임. 다시 볼 때 확인할 것 셋. **커스텀 툴의 기본값이 `always_allow` 에서 움직였는지**(움직이면 기존 앱의 동작이 조용히 바뀜), **`reason_code` 에 과금 사유를 가르는 값이 따로 생겼는지**(위 두 번째 판단이 그때 풀림), 그리고 **Bedrock·자체 호스팅의 `evaluated_permission` 조건부 노출이 무조건 노출로 바뀌었는지.** 출발점은 [API 릴리스 노트](https://platform.claude.com/docs/en/release-notes/api)에서 permission policy 항목이 더 붙었는지임. SDK 쪽은 각 저장소의 CHANGELOG 로 tool runner 버전을 대조하는 편이 빠름.
