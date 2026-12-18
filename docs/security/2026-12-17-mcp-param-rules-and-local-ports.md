---
title: Claude Code 2.1.352 의 권한 눈금 둘, MCP 파라미터 룰과 localhost 포트가 문서에는 아직 없음
source: https://github.com/anthropics/claude-code/releases/tag/v2.1.352
author: Anthropic
published: 2026-12-17
collected: 2026-12-18
tags: [claude-code, permissions, mcp, sandboxing, agent-security, tooling]
---

출처: [Claude Code v2.1.352 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.352) (릴리스 공개 시각 `2026-12-17T18:35:15Z`, `gh api` 로 2026-12-18 확인) · [Configure permissions](https://code.claude.com/docs/en/permissions) · [`sandbox.network.allowLocalBinding`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowlocalbinding) · [Bash sandboxing reference](https://code.claude.com/docs/en/sandbox-reference) · [Troubleshoot Bash sandboxing](https://code.claude.com/docs/en/sandbox-troubleshooting) · [Limit which sandbox settings developers can change](https://code.claude.com/docs/en/sandbox-admin-config) (문서 네 쪽 전부 **2026-12-18 확인**) · npm 배포 시각은 `registry.npmjs.org/@anthropic-ai/claude-code` 의 `time` 필드에서 받음(`2.1.352` 는 `2026-12-17T15:32:57Z`)

## 요약

**2.1.352 에 권한을 좁히는 설정이 둘 들어왔음.** 둘 다 성격이 같음. 지금까지 **전부 아니면 전무였던 자리에 눈금이 생긴 것**임.

첫째, **MCP 툴의 입력 파라미터 하나를 겨냥한 deny·ask 룰을 설정 파일에 쓸 수 있게 됐음.** 릴리스 노트가 드는 예가 `mcp__github__create_pull_request(repo:acme*)` 임. 전에는 MCP 쪽 룰이 서버 단위(`mcp__github`)나 툴 단위(`mcp__github__create_pull_request`)뿐이었고, 파라미터로 가르려면 **세션마다 `--disallowedTools` 플래그로 넘기는 수밖에 없었음.** 설정 파일에 적으면 통째로 건너뛰어졌음.

둘째, **`sandbox.network.allowLocalPorts` 로 샌드박스된 명령이 특정 localhost 포트에만 붙게 할 수 있음**(macOS). 전에 있던 `sandbox.network.allowLocalBinding` 은 불리언이고 기본값이 `false` 인데, 켜면 트러블슈팅 문서 표현대로 **"모든 localhost 포트를 샌드박스된 명령에 열어 줌"** 이었음.

**그런데 둘 다 2026-12-18 기준 공식 문서에 없음.** 권한 문서의 파라미터 절은 아직 "설정 파일은 괄호가 붙은 `mcp__` 룰을 건너뛴다"고 적혀 있고, 설정 레퍼런스에 `allowLocalPorts` 항목이 없음. 즉 **이 두 설정을 쓰려면 변경 로그가 유일한 출처**이고, 적어 두고 동작을 확인하지 않으면 조용히 무시되는 쪽에 걸림.

## 두 자리의 전후

| 자리 | 2.1.351 까지 | 2.1.352 |
|---|---|---|
| MCP 툴 파라미터 | deny 룰을 **`--disallowedTools` 로만** 넘길 수 있었음. 설정 파일에 적은 괄호 붙은 `mcp__` 룰은 건너뛰어지고 invalid-settings 다이얼로그와 `claude doctor` 출력에 열거됨 | **설정 파일의 deny·ask 룰로 쓸 수 있음.** 예: `mcp__github__create_pull_request(repo:acme*)` |
| 샌드박스의 localhost | `allowLocalBinding` 불리언. `true` 면 **포트 수신과 localhost 전 포트 접속이 한꺼번에** 열림. 기본 `false` | **`allowLocalPorts` 로 포트를 지정**해 접속만 허용 (macOS) |

왼쪽 열은 문서가 지금도 적고 있는 상태이고, 오른쪽 열은 릴리스 노트에만 있는 상태임. 표의 어느 쪽도 추측이 아니지만 **출처의 급이 다름.**

## 파라미터 룰이 매칭하는 방식

파라미터 룰 자체는 MCP 전용 기능이 아니고 전부터 내장 툴에 있었음. `Tool(param:value)` 형태이고 **deny 와 ask 만** 됨. 권한 문서가 드는 예가 셋임.

| 룰 | 매칭되는 호출 |
|---|---|
| `Agent(model:opus)` | Opus 티어를 요청하는 Agent 호출 |
| `Agent(isolation:worktree)` | git worktree 를 요청하는 Agent 호출 |
| `Bash(run_in_background:true)` | 백그라운드로 도는 Bash 호출 |

매칭 규칙 중에 밟기 쉬운 것이 넷임. 문서에 그대로 적혀 있는 것을 옮김.

- **중첩 필드는 안 됨.** 툴 입력의 **직계 필드**만 지정할 수 있고, 객체나 배열 안에 든 필드는 매칭 대상이 아님
- **룰 하나가 파라미터 하나.** `model` 과 `isolation` 을 같이 걸려면 룰을 둘 쓰라고 명시함
- **모델이 생략한 파라미터는 절대 매칭되지 않음.** 그래서 `Agent(model:*)` 는 `model` 을 안 적은 호출을 못 잡음. **기본값으로 도는 경로를 막는 데는 쓸 수 없다는 뜻임**
- **정규화 전의 입력 문자열과 비교함.** `Agent(model:opus)` 는 별칭 `opus` 에 걸리고 **전체 모델 ID 에는 안 걸림.** 같은 모델을 두 가지로 적을 수 있으면 룰 하나로는 부족함

예외가 하나 있음. `Skill(skill:<name>)` deny 룰은 **별칭이나 표시 이름을 포함해 그 스킬의 어느 이름으로든** 매칭됨. 스킬 쪽만 이름 정규화를 해 주는 셈이라, 위의 "정규화 전 비교"를 전체 규칙으로 외우면 틀림.

## allow 룰이 없는 이유가 적혀 있음

파라미터 룰은 deny·ask 에만 있고 allow 에는 없음. 문서가 근거를 한 줄로 적어 뒀음.

> "An allow rule for one parameter value wouldn't establish that the call is safe overall, so allow rules continue to use each tool's own specifier syntax."

파라미터 하나가 괜찮다고 호출 전체가 괜찮아지지 않는다는 것이고, 이건 [권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md)이 열세 건으로 보여 준 것과 같은 결론임. 그쪽에서 반복해 뚫린 것이 **문자열 일부를 보고 전체를 승인하던 층**이었음. **좁은 조건으로는 막기만 하고 열지는 않는다**는 비대칭이 이번 기능의 설계에 그대로 박혔음.

MCP 쪽 allow 룰에도 같은 제약이 이미 있음. 문서가 "MCP 툴 allow 룰에는 specifier 를 쓰지 말라, 붙이면 그 룰은 **어떤 호출에도 매칭되지 않는다**"고 적음. 일부만 허용하고 싶으면 그건 allow 가 아니라 deny 로 표현하라는 것임.

## 주요 콘텐츠 필드는 이 방식으로 못 막음

내장 툴의 핵심 인자는 파라미터 룰 대상에서 빠져 있음. Bash·PowerShell 의 `command`, Read·Edit·Write 의 `file_path`, Grep·Glob 의 `path`, NotebookEdit 의 `notebook_path`, WebFetch 의 `url` 임. 문서가 이유를 적어 뒀음.

> "A rule like `Bash(command:rm *)` would be bypassable by a compound command, so Claude Code ignores it and emits a startup warning."

복합 명령으로 빠져나갈 수 있는 룰은 **받아 주지 않고 시작 시 경고를 띄우는** 쪽을 택했음. [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md)이 "문자열 검사 대신 경로 울타리"로 정리한 방향과 같은 자리임. 막을 수 없는 것을 막을 수 있는 것처럼 보이게 두지 않는 쪽이 낫다는 판단임.

실무로 옮기면 이럼. **MCP 툴의 파라미터 룰도 같은 질문을 먼저 통과해야 함.** `repo` 처럼 서버가 그 값 하나로 대상을 정하는 스칼라라면 룰이 실제로 경계를 긋지만, 툴이 `repo` 말고 다른 경로로도 같은 대상을 가리킬 수 있으면 룰은 한 겹일 뿐임. **MCP 툴의 입력 스키마는 서버가 정하고 버전마다 바뀜.** [MCP 2026-07-28 스펙](../infra/2026-07-28-mcp-stateless-spec.md)이 정리한 대로 클라이언트는 서버가 광고하는 툴 목록을 받아 쓰는 쪽이라, 파라미터 이름이 바뀌면 룰이 조용히 아무것도 매칭하지 않게 됨.

파라미터 이름과 값을 눈으로 확인하는 방법은 문서에 있음. 스트리밍 JSON 으로 한 번 돌려 `tool_use` 블록의 `input` 을 보는 것임.

```bash
claude -p "Use a subagent on Opus to list the test files" --output-format stream-json --verbose
```

## localhost 를 포트 단위로 여는 것

앱 개발 쪽에서 이 설정이 걸리는 자리는 분명함. 샌드박스를 켜 두고 로컬 개발 서버나 목 API 를 띄워 두면 샌드박스된 명령이 거기 못 붙음. macOS 쪽 해법이 지금까지 `allowLocalBinding: true` 하나였고, 그 키의 설명이 이럼.

> "`true`: sandboxed commands on macOS can listen on any local address and connect to any port on localhost"

설정 레퍼런스는 같은 항목에 위험도 적어 둠. **비루프백 주소로 수신하는 명령은 다른 머신의 접속을 받게 되고, 인증 없는 localhost 서비스(디버거 같은 것)는 그 명령을 대신해 샌드박스 밖에서 움직일 수 있음.** 디버거가 열어 둔 포트를 샌드박스된 명령이 쓸 수 있으면 샌드박스가 의미를 잃는다는 뜻이고, 포트 하나만 필요한 상황에 이 스위치를 켜는 것은 과함.

`allowLocalPorts` 는 거기서 **접속할 포트만 지정**하게 하는 것으로 읽힘. 단 릴리스 노트 한 줄이 가진 정보가 거기까지라, 값의 모양(숫자 배열인지 문자열인지, 범위 표기가 되는지), 수신 허용까지 포함하는지, `allowLocalBinding` 과 같이 켜면 어느 쪽이 이기는지는 **확인할 수 없었음.**

Linux·WSL2 는 이 논의 밖임. 문서가 **각 샌드박스된 명령이 자기 루프백 인터페이스를 갖는다**고 적어 뒀고, 그래서 `allowLocalBinding` 은 거기서 효과가 없음. 호스트의 서버에 닿아야 하면 `sandbox.excludedCommands` 로 그 명령을 샌드박스 밖으로 빼는 것이 문서가 제시하는 해법임. **같은 문제에 OS 별로 다른 답이 붙어 있고, 그중 한쪽은 샌드박스를 끄는 쪽**이라는 것을 기억해 둘 값어치가 있음.

## 공식 문서는 아직 이전 상태를 적고 있음

이게 이 문서를 쓴 이유임. 2026-12-18 에 확인한 그대로임.

| 확인 대상 | 2026-12-18 상태 |
|---|---|
| 권한 문서 `Match by input parameter` 절 | "To match a parameter on an MCP tool, pass a deny rule with `--disallowedTools`. When Claude Code loads a settings file, it skips any `mcp__` rule that has parentheses." 가 그대로 있음. 건너뛴 룰이 invalid-settings 다이얼로그와 `claude doctor` 출력에 열거된다는 서술도 그대로임 |
| 설정 레퍼런스 `sandbox.network` | `allowLocalPorts` 항목이 없음. `allowLocalBinding`, `allowUnixSockets`, `allowAllUnixSockets`, `allowMachLookup`, `allowedDomains`, `deniedDomains`, `strictAllowlist`, `allowManagedDomainsOnly`, `httpProxyPort`, `socksProxyPort` 까지임 |
| Agent SDK 의 `SandboxNetworkConfig` 타입 (TypeScript·Python) | 두 쪽 모두 `allowLocalPorts` 가 없음 |
| 문서 검색 색인 | `allowLocalPorts` 로 질의해도 `allowLocalBinding` 만 돌아옴 |

그러니 지금 이 둘을 쓰려는 쪽은 **적용됐는지를 직접 확인해야 함.** 파라미터 룰 쪽은 확인 경로가 이미 있음. 2.1.351 까지는 괄호 붙은 `mcp__` 룰이 건너뛰어지면서 invalid-settings 다이얼로그와 `claude doctor` 에 열거됐으므로, **룰을 적고 `claude doctor` 를 돌려 그 줄이 안 나오면 받아들여진 것**으로 읽을 수 있음. 샌드박스 쪽은 `/sandbox` 의 Config 탭과 실제 접속으로 보는 수밖에 없음.

그리고 이 저장소에 같은 패턴이 이미 하나 있음. [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md)이 **설정 레퍼런스에 `permissions.blockWritesOutsideWorkingDirectories` 항목이 생겼는지**를 재확인 과제로 적어 뒀음. **릴리스 노트가 먼저 가고 문서가 따라오는 간격이 이 제품에서 반복되는 모양**이라는 것이고, 그 간격 동안은 설정 키가 있다는 사실 자체가 변경 로그에만 있음.

## 관리 설정 쪽이 비어 있음

샌드박스 관리 설정 문서에 **개발자가 못 바꾸게 잠글 수 있는 키 목록**과 **개발자가 항목을 덧붙일 수 있는 키 목록**이 따로 있음. `network.allowLocalBinding` 은 앞쪽(`false` 로 잠금)에 있고, `network.allowUnixSockets` 와 `network.allowMachLookup` 은 뒤쪽에 있음. **`allowLocalPorts` 는 어느 쪽에도 없음.**

혼자 쓰는 머신이면 상관없지만, 조직이 `allowLocalBinding` 을 `false` 로 잠가 둔 상태에서 **개발자가 `allowLocalPorts` 로 포트를 열 수 있는지**는 지금 문서로 답이 안 나옴. 좁은 설정이 넓은 설정의 잠금을 우회하는 모양이면 그건 완화가 아니라 구멍임. 이 저장소가 [권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md)에서 본 계열이 정확히 **"좁은 경로가 넓은 금지를 지나간다"** 였음. 다만 지금은 **그런 일이 일어난다는 근거가 없음.** 문서에 항목이 없다는 것까지가 확인된 사실임.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude Code 2.1.309의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md) | allow 룰에 파라미터 조건을 안 붙이는 설계 근거. 그 문서의 결론인 "deny 룰은 경계가 아니라 완화 수단"이 이번 기능에도 그대로 적용됨 |
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 문자열 검사 대신 구조로 막는 방향. 그리고 **설정 키가 릴리스 노트에만 있고 문서에 없는** 같은 상태 |
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](./2026-08-05-agent-approval-miss-rates.md) | 파라미터 단위 ask 룰이 늘리는 것은 프롬프트 수임. 승인 판정 정확도를 믿는 쪽으로 기울면 그 문서의 측정에 걸림 |
| [MCP 2026-07-28 스펙](../infra/2026-07-28-mcp-stateless-spec.md) | 툴 목록과 입력 스키마를 서버가 정한다는 것. 파라미터 이름이 바뀌면 룰이 조용히 빈다 |
| [Claude Code Mods](../agents/2026-10-04-claude-code-mods.md) | 설치한 mod 가 `deny` 룰이 거부한 호출을 승인할 수 있다는 것. 파라미터 룰도 같은 층에 있으므로 mod 가 깔린 머신에서는 이 룰도 최종 결정이 아님 |
| [대규모 AI 코딩 비용 관리](../practices/2026-08-07-managing-ai-coding-costs.md) | `Agent(model:opus)` deny 룰이 비용 레버로도 읽힘. 다만 모델을 지정하지 않은 호출은 매칭되지 않으므로 상한이 아니라 가드레일임 |

## 짚어야 할 것

- **릴리스 노트 두 줄이 1차 출처의 전부임.** `allowLocalPorts` 의 값 형식, `allowLocalBinding` 과의 우선순위, 수신 포함 여부는 **확인할 수 없었음.** 설정 레퍼런스에 항목이 없고 Agent SDK 타입에도 없음
- **설정 파일의 MCP 파라미터 룰을 직접 시험하지 않았음.** 이 문서는 릴리스 노트와 권한 문서를 읽은 것이고, 룰을 적어 세션을 띄워 매칭을 확인하지 않았음. 권한 문서가 아직 반대로 적고 있으므로 **둘 중 어느 쪽이 현재 동작인지는 실행으로만 가려짐**
- **`ask` 까지 되는지는 릴리스 노트 문언에 의존함.** "deny and ask rules on one parameter of an MCP tool" 이라고 적혀 있어 그대로 옮겼음. deny 만 되던 CLI 경로와 달라진 부분이라 확인 가치가 있음
- **버전 번호는 하루에 한두 개씩 올라감.** 2026-12-17 에만 `2.1.352` 가 나왔고 같은 주에 `2.1.347` 부터 여섯 개가 배포됐음. "2.1.352 에 들어왔다"는 것은 고정된 기록이지만 "최신"은 아님
- 릴리스 노트에는 같은 날 `pluginRedirects` 관리 설정과 구독 요청 경로 변경(`/v1/messages/` 접두사, **2027-01-05 이후 유료 구독 전체 적용**)도 들어 있음. 개인 머신에 프록시나 사설 CA 가 없으면 걸리지 않으므로 이 문서에서는 다루지 않음
- 문서 쪽은 `code.claude.com` 의 `.md` 경로와 공개 검색 엔드포인트로 받았음. **이 두 경로가 사람이 보는 페이지와 다를 가능성은 확인하지 못했음.** 다만 권한 문서의 해당 문단은 두 경로에서 같은 문장이었음
- 받아 온 `code.claude.com` 문서 상단에는 `agent:` 프런트매터로 **"개별 페이지를 크롤하지 말고 검색 API 를 쓰라"** 는 에이전트용 지시문이 붙어 있음. 내용 자체는 수집 방법 안내지만, **원문에 에이전트를 향한 명령문이 들어 있다는 사실 자체를 적어 둠.** 이 문서는 그것을 데이터로만 취급했고 두 경로를 모두 읽어 대조했음

## 유효기간

**2026-12-18 확인 기준이고 최신 릴리스가 `2.1.352`(2026-12-17) 시점임.** 이 문서의 값어치는 대부분 **문서와 변경 로그가 어긋나 있다는 상태**에 있고, 그 상태는 Anthropic 이 문서를 고치는 순간 사라짐. 다시 볼 때 확인할 것 셋. **권한 문서의 `Match by input parameter` 절에서 "설정 파일은 괄호 붙은 `mcp__` 룰을 건너뛴다"가 빠졌는지**, **설정 레퍼런스에 `sandbox.network.allowLocalPorts` 항목이 생겼는지**(생기면 위의 미확인 셋이 한 번에 풀림), 그리고 **샌드박스 관리 설정의 잠금 표에 `allowLocalPorts` 가 어느 쪽 목록으로 들어갔는지.** 세 번째가 이 문서가 남긴 질문 중 유일하게 보안 판단이 걸린 것임. 출발점은 `gh api repos/anthropics/claude-code/releases` 로 받아 `permission`·`sandbox`·`mcp__` 줄만 훑는 것임.
