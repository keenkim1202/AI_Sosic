---
title: limited 샌드박스에서 Claude API 호출이 거부됨, allowed_hosts 를 고쳐도 안 풀리는 403
source: https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls
author: Anthropic
published: 2026-12-15
collected: 2026-12-15
tags: [agent-security, sandboxing, permissions, claude, migration, guardrail]
---

출처: [Claude API restrictions in limited sandboxes](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls) · [Calls that fail](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/rejected-calls) · [Troubleshooting](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/troubleshooting) · [Migration](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/migration) · [API 릴리스 노트](https://platform.claude.com/docs/en/release-notes/api) (2026-12-15 항목, 전부 **2026-12-15 확인**). 프론트매터의 `published` 는 릴리스 노트 항목 날짜임. 문서 페이지 넷에는 발행일이 없고, 본문이 기준으로 삼는 전환일은 **2026-12-14** 임

## 요약

Claude Managed Agents 의 `limited` 네트워킹 샌드박스에서 **Claude API 자체가 일부 호출을 거부하기 시작**했음. 릴리스 노트가 2026-12-15 에 "has started to reject more calls" 로 적었고, 문서 넷이 같이 올라왔음. 핵심은 이게 **네트워크 허용 목록 문제가 아니라는 것**임. 문서의 첫 예가 그 모양인데, `api.anthropic.com` 이 `allowed_hosts` 에 있고 키도 멀쩡한데 **회사의 두 번째 Claude 조직 키로 Messages API 를 부르면 403** 임. 트러블슈팅 문서가 못을 박음. **"These errors come from the Claude API, so adding hostnames to `allowed_hosts` does not fix them."**

판정 축이 둘임. **호출이 무엇을 하는가**, 그리고 **키를 어느 조직이 소유하는가.** 세션을 돌리는 조직(워크스페이스 전부 포함)의 키로도 실패하는 호출이 있고, 다른 조직 키일 때만 실패하는 호출이 있음. 그리고 전환이 한 번에 오지 않음. **2026-12-14 이전에는 "already fails" 로 표시된 것만 실패했고 나머지는 그 날짜부터 단계적으로** 샌드박스에 도착함. 즉 **지금 되는 호출도 옮겨야 하는 호출일 수 있음.**

가장 밟기 쉬운 함정은 에러 메시지 자체임. 403 메시지가 full 또는 unrestricted 네트워크 샌드박스를 쓰라고 제안하는 형태로 끝날 수 있는데, 문서가 **그 제안을 따르지 말라고 경고**함. 두 번째 함정은 조직 키 교체임. 다른 조직 키를 세션 조직 키로 바꿔 끼우면 에러는 사라지지만 **그 호출에는 에이전트의 툴 설정·승인·예산이 적용되지 않음.**

## 축 하나, 키를 어느 조직이 소유하는가

문서가 조직을 둘로 가름. **세션의 조직**은 그 세션을 돌리는 조직이고 그 조직의 워크스페이스 전부가 여기 들어감. **다른 조직**은 그 밖의 모든 Claude 조직이고, **같은 회사가 소유한 두 번째 조직도 다른 조직임.** 이 줄이 이 변경의 중심임. 조직을 나눠 쓰는 것 자체가 흔한 구성이라, 평소 쓰던 키가 그대로 403 이 되는 경로가 여기서 생김.

문서가 든 대비가 둘뿐이라 그대로 옮김.

| 샌드박스에서 부른 호출 | 세션 조직의 키 | 다른 조직의 키 |
|---|---|---|
| 메모리 스토어 삭제 | 실패 | 실패 |
| 세션 읽기 | 영향 없음 | 실패 |

읽기가 영향 없음에서 실패로 넘어가는 줄이 포인트임. **같은 엔드포인트가 키 소유 조직만으로 갈림.**

## 축 둘, 호출이 무엇을 하는가

어느 조직 키로도 실패하는 쪽부터임. 괄호 안은 그 에러가 언제부터 오는지로, 문서 표현을 그대로 옮긴 것임.

| 호출 | 세션 조직 키 | 다른 조직 키 |
|---|---|---|
| fallback credit 리딤(일부 Messages API 요청) | 400 | 400 또는 403 |
| 에이전트·세션·환경·deployment 생성 또는 수정 | 400 (나중 날짜부터) | 400 또는 403 |
| 세션 이벤트 전송, deployment 실행 또는 unpause | 400 (나중 날짜부터) | 400 또는 403 |
| 세션에 파일 추가, 레포 토큰 로테이션 | 400 (나중 날짜부터) | 400 또는 403 |
| `mcp_oauth` vault 자격증명 생성·수정에 `refresh` 블록 포함 | **403 (이미 실패함)** | **403 (이미 실패함)** |
| `mcp_oauth`·`static_bearer` 자격증명 생성 또는 `auth` 수정, `refresh` 없음 | 403 (나중 날짜부터) | 403 |
| `environment_variable` 자격증명 생성 또는 `auth` 수정 | 403 (나중 날짜부터) | 403 |
| `mcp_oauth` 자격증명 검증 | **400 (이미 실패함)** | **400 또는 403 (이미 실패함)** |
| 메모리 스토어·메모리 생성·수정·삭제, 아카이브, 버전 리댁션 | **403 (이미 실패함)** | **403 (이미 실패함)** |

다른 조직 키일 때만 실패하는 쪽은 사실상 전면임. 파일 업로드·다운로드가 **404**, 그 밖의 Files API 와 Messages·Message Batches·Models API 류가 **403**, 에이전트·세션·환경·deployment 의 **읽기를 포함한** 나머지 요청이 403, vault 와 자격증명의 생성·읽기·수정·아카이브가 403, 메모리 스토어·메모리·버전 읽기가 403(나중 날짜부터), 그리고 **Claude Code routine 을 트리거하는 요청**이 403 임. 마지막 줄은 routine 의 토큰이 키로 세어진다는 단서가 붙어 있음.

여기서 운영상 가장 중요한 줄은 **이미 실패하는 셋**임. vault 자격증명 쓰기 일부, 자격증명 검증, 그리고 **메모리 스토어 쓰기 전부.** 샌드박스 안에서 에이전트가 자기 메모리를 API 로 정리하게 짜 뒀다면 그건 어제오늘 문제가 아니라 **이미 깨져 있는 코드**임.

## 어디까지가 아직 안 걸리는가

세션 조직 키 기준으로 문서가 "영향 없음" 으로 나열한 것들임.

- 에이전트·세션·환경·deployment 의 **읽기와 아카이브**
- 세션·환경 **삭제**, 세션 리소스 읽기와 삭제
- vault 의 생성·읽기·수정·아카이브·삭제 **전부**
- vault 자격증명의 읽기·아카이브·삭제
- 자격증명에서 `display_name` 이나 `metadata` **만** 바꾸는 수정

경계가 거칠게는 **쓰기 대 읽기**인데 깔끔하지 않음. 세션·환경 삭제는 통과하는데 생성·수정은 막히고, vault 본체는 다 통과하는데 그 안의 자격증명 쓰기는 막힘. 외우지 말고 표를 보는 게 맞는 종류임.

그리고 **마운트된 메모리 스토어는 그대로 돎.** 메모리 제한은 Claude API 호출에만 걸리는 것이라, `/mnt/memory/` 아래 파일 읽기·쓰기는 각 스토어의 접근 모드가 허용하는 만큼 그대로임. 메모리를 API 로 만지던 코드를 마운트 경로 쪽으로 옮길 여지가 여기 있음.

## 에러 메시지로 역추적하기

404 를 뺀 나머지는 메시지 문구로 원인이 갈림.

| 상태 | 메시지 | 어떤 호출인가 |
|---|---|---|
| 400 | `cannot be redeemed from a sandbox with restricted network access; retry without it` 포함 | fallback credit 리딤 |
| 400 | `Requests sent from a sandbox with restricted network access are not allowed to validate a credential.` 로 시작 | `mcp_oauth` 자격증명 검증 |
| 400 | `Requests sent from a sandbox with restricted network access are not allowed to use this endpoint.` 로 시작 | 그 밖의 400 호출 |
| 403 | `The organization that sent this request is not allowed from this sandbox.` 로 시작 | 다른 조직 키 때문에 실패한 vault 계열 |
| 403 | `Requests sent from a sandbox with restricted network access are not allowed to set` 으로 시작 | `auth` 에 무엇을 넣었는지 때문에 실패한 자격증명 요청 |
| 403 | `This credential's organization is not allowed from this sandbox or network.` 로 시작 | 다른 조직 키 때문에 실패한 메모리 계열 |
| 403 | `Requests sent from a sandbox with restricted network access are not allowed to create, change or delete memory stores or memories.` 로 시작 | 그 밖의 메모리 변경 요청 |
| 403 | `Access restricted by network policy. Contact IT Administrator.` | 그 밖의 403 호출 |
| 404 | 원인을 말하지 않음 | 파일 업로드·다운로드 |

**404 줄이 이 표에서 제일 나쁨.** 문서 스스로 "The message does not name the cause, so this error can look like a missing file" 이라고 적음. 다른 조직 키로 파일을 올리거나 받으면 권한 에러가 아니라 **파일이 없는 것처럼 보임.** 업로드 직후 다운로드가 404 로 떨어지는 증상을 경쟁 상태나 전파 지연으로 오해하기 딱 좋은 자리임.

그리고 호스트 이름이 찍힌 403 은 **이 표와 다른 에러**임. 그쪽은 환경의 허용 호스트 문제라 [에이전트 웹 egress 통제 3층](./2026-10-07-managed-agents-web-egress.md)의 1층 이야기로 돌아감. 두 403 을 가르는 단서가 메시지에 호스트가 찍혀 있는지 하나뿐임.

## 고치는 방법, 그리고 두 개의 하지 말 것

문서의 처방은 하나임. **호출을 샌드박스 밖으로 옮길 것.** 대체 경로는 호출이 뭘 하느냐로 갈림.

- **결과를 세션 중에 에이전트가 써야 하는 호출:** 애플리케이션이 돌리고 **입력을 검사하는 좁은 custom tool** 로 감쌈
- **에이전트 사이로 작업을 넘기는 호출:** 에이전트들이 세션 조직에서 돌 수 있고 샌드박스·파일·vault 자격증명을 **안전하게 공유할 수 있을 때만** multiagent orchestration 으로 대체. 아니면 다른 선택지를 씀
- **self-hosted worker 의 호출:** worker 를 자기 인프라에서 돌림. `limited` 샌드박스 안에서 돌면 **툴 결과를 세션 이벤트로 보내기 때문에** 위 표의 세션 이벤트 줄에 그대로 걸림
- **나머지 전부:** 자기 머신·CI·서버에서 부름

하지 말 것 둘이 경고 블록으로 붙어 있고 둘 다 "에러는 사라지는데 더 나빠지는" 종류임.

**하나. `unrestricted` 로 돌리지 말 것.** 메시지가 full 또는 unrestricted 네트워크 접근을 가진 샌드박스를 쓰라는 제안으로 끝나더라도 따르지 말라고 문서가 적음. `unrestricted` 면 샌드박스 안의 무엇이든 밖으로 나갈 수 있음. **에러 메시지가 안내하는 해결책을 같은 회사의 다른 문서가 경고로 막고 있는 모양**이고, 이건 에러 문구가 고쳐지기 전까지 남는 함정임.

**둘. 다른 조직 키를 세션 조직 키로 바꿔 끼우지 말 것.** 이유가 명확함. **"The agent's tool settings, approvals, and budget do not apply to calls that sandbox code makes with such a credential."** 샌드박스 코드가 그런 자격증명으로 부르는 호출에는 툴 설정도 승인도 예산도 안 걸림. 403 을 없애려다 **승인 경계를 통째로 우회하는 경로를 만드는 것**이고, 이 저장소가 [Managed Agents 의 auto 권한 정책](./2026-09-10-managed-agents-auto-permission.md)에서 정리한 판정 구조가 그 경로에서는 아무 일도 안 함.

여기에 자잘하지만 복구 불가능한 함정이 하나 더 있음. **샌드박스에서 vault 나 자격증명을 아카이브·삭제해서 교체하려 들지 말 것.** 지우는 호출이 성공하고 새로 저장하는 호출이 실패하면 **옛 자격증명을 다시 쓸 수 없음.** 위 표에서 vault 삭제는 통과하고 자격증명 쓰기는 막히니까, 정확히 그 순서로 깨지게 돼 있음.

## 키를 찾는 쪽

마이그레이션 문서가 검색어를 줌. 이쪽은 그대로 쓸 값어치가 있음.

| 자격증명 | 검색어 |
|---|---|
| API 키와 Claude Code routine 토큰 | `ANTHROPIC_API_KEY`, `sk-ant-`, `claude_code/routines` |
| Claude API 액세스 토큰 | `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_PROFILE`, `fdrl_` |
| self-hosted worker 자격증명 | `ANTHROPIC_ENVIRONMENT_KEY`, `ANTHROPIC_WORK_SECRET` |

찾는 범위가 코드만이 아님. 세션이 쓰는 **파일·레포·에이전트 프롬프트·deployment**, 그리고 **vault 자격증명 안에 들어 있는 API 키**까지임. 어느 조직 키인지는 **샌드박스 밖에서 한 번 불러 `anthropic-organization-id` 응답 헤더를 읽는 것**으로 판정하고, 콘솔의 Organization ID 와 다르면 다른 조직임.

주의가 하나 붙어 있는데 실수하기 쉬움. **`/v1/claude_code/routines/` 로 가는 토큰은 테스트해 보면 안 됨.** 유효한 요청이 곧 **run 을 시작시킴.** 키 점검 스크립트를 돌릴 때 routine 토큰만 따로 빼야 하는 이유임.

마지막으로 문서가 이 작업을 끝이 아니라고 적음. 위 단계는 **다른 조직 키만** 치우고, 세션 조직 키는 남겨 둠. 그쪽도 별도 작업으로 호출을 옮기고 키를 치우라고 하는데, **vault 에 들어 있어도 마찬가지**라고 적은 게 눈에 띔.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [에이전트 웹 egress 통제 3층](./2026-10-07-managed-agents-web-egress.md) | 같은 `limited` 환경의 다른 층. 그 문서는 `allowed_hosts` 가 막는 403, 이 문서는 **그 목록을 통과한 뒤 API 가 막는 403** 임. 호스트 이름이 찍히는지로 가름 |
| [Managed Agents 의 auto 권한 정책](./2026-09-10-managed-agents-auto-permission.md) | 조직 키 교체 금지의 근거. 툴 설정·승인·예산이 그 경로에서는 적용되지 않음 |
| [거절 응답의 청구와 fallback](../practices/2026-09-24-refusal-billing-and-fallback.md) | fallback credit 리딤이 거부되는 줄. 그 문서의 재시도 사다리에 **"샌드박스에서는 리딤 자체가 400"** 이 한 칸 더 붙음 |
| [Managed Agents 의 동적 워크플로](../agents/2026-10-09-managed-agents-dynamic-workflows.md) | 세션 안에서 run 을 만들고 넘기는 쪽. 샌드박스 코드가 API 로 세션·run 을 만들던 패턴이 이번에 막히는 경로임 |

## 짚어야 할 것

- **공지가 전환일보다 늦음.** 문서 셋이 "2026-12-14 이전에는 많은 호출을 받아주니 그 전에 옮기라" 는 문장을 달고 있는데, 릴리스 노트 항목은 **2026-12-15** 임. 읽는 시점에 이미 지난 기한을 안내받는 모양이고, 그 사이에 깨진 호출은 공지 전에 깨진 것임
- **표가 전부가 아님.** 거부 목록 문서가 스스로 "The tables do not list every call that the API rejects" 라고 적음. 즉 **이 표만으로 내 코드가 안전한지 판정할 수 없음.** 마이그레이션 문서도 "지금 되더라도 옮기라" 로 같은 말을 함
- **"나중 날짜부터" 에 날짜가 없음.** 단계적 적용이라는 것만 있고 어느 호출이 언제 막히는지가 없음. 400 으로 떨어지는 시점을 예측할 방법은 **확인할 수 없었음**
- **에러 문구와 권고가 충돌함.** 403 메시지가 unrestricted 샌드박스를 제안하는 형태로 끝날 수 있는데 트러블슈팅 문서가 그걸 막음. 제안 문구의 정확한 전문은 문서에 인용돼 있지 않아 **확인할 수 없었음**
- **`Access restricted by network policy. Contact IT Administrator.`** 가 기본 메시지라는 점. 혼자 쓰는 규모에서는 연락할 IT 관리자가 없고, 실제 원인도 네트워크 정책이 아니라 호출 종류와 키 소유 조직임. 메시지가 원인을 가리키지 않음
- **best-effort 모드의 예외.** fallback credit 을 best-effort 로 쓰면 이 400 이 안 나오고, 어시스턴트 메시지를 덧붙이지 않은 재시도가 **정상 가격**으로 돎. Claude Code 와 Claude Agent SDK 는 크레딧 없이 알아서 재시도함. 즉 이 줄에 직접 걸리는 쪽은 **자체 재시도 로직을 짠 경우**임
- 이 기능군 전체가 **베타**(`managed-agents-2026-04-01`)임. 필드 이름과 에러 문구가 더 움직일 수 있음

## 유효기간

**2026-12-15 확인 기준이고 단계적 적용이 막 시작된 구간임.** 날짜가 박힌 사실(2026-12-14 전환, 릴리스 노트 항목)은 낡지 않지만 **표의 "나중 날짜부터" 칸은 전부 움직이는 값**임. 다시 볼 때 확인할 것 셋. **그 칸들이 "이미 실패함" 으로 바뀌었는지**(바뀌면 위 두 표를 다시 받아야 함), **거부 목록 표에 줄이 더 붙었는지**(문서가 전부가 아니라고 적어 둔 부분임), 그리고 **403 에러 문구에서 unrestricted 제안이 빠졌는지.** 셋째가 이 문서에서 가장 위험한 함정이라 가장 먼저 고쳐질 자리로 봄. 출발점은 [API 릴리스 노트](https://platform.claude.com/docs/en/release-notes/api)에서 sandbox 와 Managed Agents 항목이 더 붙었는지임.
