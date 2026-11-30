---
title: Skills over MCP, 스킬을 서버가 배달하고 승인은 다이제스트에 묶임
source: https://modelcontextprotocol.io/extensions/skills/overview
author: Skills Over MCP Working Group (Model Context Protocol)
published: 2026-11-20
collected: 2026-11-30
tags: [mcp, skills, protocol, claude-code, agent-security, permissions, tooling]
---

출처: [Skills 확장 개요](https://modelcontextprotocol.io/extensions/skills/overview) · [SEP-2640 Skills Extension](https://modelcontextprotocol.io/seps/2640-skills-extension) (Status **Final**, Created 2026-04-23) · [ext-skills 저장소](https://github.com/modelcontextprotocol/ext-skills) · [Claude Code: Use skills from MCP servers](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers) · [Claude Code: Skills from MCP servers](https://code.claude.com/docs/en/skills#skills-from-mcp-servers) · [`disableDirectMcpSkills`](https://code.claude.com/docs/en/settings-reference#disabledirectmcpskills) (전부 **2026-11-30 확인**). 명세 페이지에 발행일 표시가 없어 `published` 는 `ext-skills` 의 유일한 릴리스 **v0.1.0(2026-11-20)** 날짜를 씀

## 요약

[Agent Skills 가 Linux Foundation 으로](2026-10-22-agent-skills-standard-aaif.md)가 "명세는 `SKILL.md` 포맷만 정하고 스킬이 **어디 있어야 하는지는 정하지 않는다**"로 남겨둔 자리에 세 번째 답이 들어옴. **내 디스크에 아예 두지 않고 MCP 서버가 배달하는 것**임. 공식 확장 `io.modelcontextprotocol/skills` 가 **SEP-2640 Final** 로 확정됐고, 서버는 `skills/list` 와 `skills/get` 둘을 구현하며 **본문은 기존 Resources 프리미티브(`resources/read`)로 내려옴.**

설계의 핵심은 발견이 아니라 **검증**임. `skills/list` 항목이 `SKILL.md` 와 모든 보조 파일의 **URI · SHA-256 다이제스트 · 바이트 크기**를 담은 매니페스트를 들고 오고, 호스트는 읽을 때마다 크기와 다이제스트를 대조하고 프론트매터를 **필드 단위로** 비교해야 함. 그리고 **승인이 매니페스트 전체에 묶임.** 파일 하나가 바뀌거나 늘거나 빠지면 승인이 **취소**되고 다시 받아야 함. 로컬 스킬에서 `~/.claude/skills/` 안의 파일을 조용히 고치면 다음 턴부터 다른 것이 돌던 것과 정반대 방향임.

Claude Code 는 이것을 **퍼블릭 베타**로 켰고 **v2.1.331 이상**이 필요함. 스킬 이름은 `<server>:<skill>` 이고 `/docs:pdf report.pdf` 처럼 커맨드로 부름. 다만 **쓸 수 있는 자리가 좁음.** 터미널과 데스크톱 앱의 로컬 세션뿐이고, **`claude -p`, Agent SDK, GitHub Actions, 클라우드 세션에서는 안 됨.** 즉 CI 파이프라인을 서버가 배달하는 스킬 위에 세울 수 없음.

## 기본 정보

| 항목 | 값 |
|---|---|
| 확장 식별자 | `io.modelcontextprotocol/skills` |
| SEP | 2640, Status **Final**, Extensions Track, Created 2026-04-23 |
| 저자 | Peter Alexander, Ola Hungerford, Sambhav Kothari, Aditya Kumar (Skills Over MCP Working Group) |
| 명세 저장소 | `modelcontextprotocol/ext-skills`, **Apache-2.0**, stars **847** |
| 릴리스 | **v0.1.0(2026-11-20)** 하나뿐. 최종 푸시 2026-11-29 |
| 요구 MCP 개정 | **2026-07-28 이상**, HTTP 또는 stdio |
| 스킬 포맷 | [Agent Skills 명세](https://agentskills.io/specification) 그대로 |
| Claude Code | 퍼블릭 베타, **v2.1.331 이상** |

저장소 수치는 **2026-11-30 에 `gh api repos/modelcontextprotocol/ext-skills` 로 받은 값**임. 표를 갱신하지 말고 다시 받을 것.

## 프로토콜이 정하는 것

서버는 `server/discover` 응답에서 `resources` 능력과 확장을 **둘 다** 선언해야 함. [MCP 2026-07-28 스펙](../infra/2026-07-28-mcp-stateless-spec.md)이 신설이라고 적어둔 `server/discover` 와 `extensions` 필드가 쓰이는 첫 실물 중 하나임.

```json
{
  "capabilities": {
    "resources": {},
    "extensions": {
      "io.modelcontextprotocol/skills": { "directoryRead": true }
    }
  }
}
```

`directoryRead` 는 선택이고 기본값이 `false` 임. 켜면 `resources/directory/read` 로 디렉터리의 직계 자식을 나열할 수 있음. 클라이언트는 서버가 선언하지 않으면 **호출하면 안 됨.**

메서드는 둘뿐임.

- **`skills/list`**: 페이지네이션과 캐싱을 지원함. 항목마다 `uri`(스킬의 `SKILL.md` 리소스 URI), `frontmatter`(YAML 프론트매터 **전체를 가공 없이**), `resources`(전체 파일 매니페스트 또는 생성 콘텐츠를 뜻하는 `"dynamic"`)가 들어감. 항목 하나로 메타데이터가 완결되므로 **`skills/get` 을 또 부를 필요가 없음**
- **`skills/get`**: URI 하나로 항목을 받음. 서버는 **목록이 비어 있거나 일부만 돌려줄 수 있어도** 자기가 서빙하는 모든 스킬에 대해 `skills/get` 에는 응답해야 함. 호스트는 목록에 없는 스킬도 URI 로 로드할 수 있어야 하고, 모르는 URI 는 `-32602`

본문은 새 메서드가 아니라 **`resources/read`** 로 받음. 그래서 Claude Code 문서도 "보조 파일을 MCP 리소스로 읽는다"로 적음. 목록·조회 응답에는 `resultType: "complete"` 와 `ttlMs`, `cacheScope` 가 **반드시** 들어가는데, 이 캐시 필드는 신선도와 공유 범위만 말하고 **콘텐츠 무결성은 보장하지 않음**을 명세가 따로 못 박아 둠.

정체성 규칙 하나가 중요함. **스킬의 정체성은 "서버 신원 + 스킬 URI" 쌍이고 이름은 라벨일 뿐 유일하지 않음.** 호스트는 레지스트리·승인·캐시 전부에서 둘을 같이 보존해야 하고, **URI 스킴만 보고 리소스를 스킬로 취급해서는 안 됨.** 서버는 `skill://` 을 쓰는 게 권고지 의무가 아님.

## 승인이 다이제스트에 묶이는 것

이 확장에서 실제로 읽을 값어치가 있는 부분임.

매니페스트는 `SKILL.md` 를 포함한 **모든** 파일의 URI, SHA-256 다이제스트, 바이트 크기를 담아야 함. 호스트의 의무는 셋임.

1. 파일 읽기를 **보존된 매니페스트에 있는 URI 로만** 제한
2. 쓰기 전에 **원시 바이트 크기와 SHA-256 을 검증**
3. `SKILL.md` 프론트매터를 파싱해 항목의 `frontmatter` 와 **필드 단위로 비교**

검증에 실패한 콘텐츠는 **쓰면 안 됨.** 그리고 저장된 승인은 **파일 URI 와 다이제스트의 완전한 집합에 묶임.** 파일이 바뀌거나 추가되거나 제거되면 그 승인이 **취소되고**, 호스트는 로드나 실행 전에 승인을 다시 받아야 함.

여기에 **선취 금지**가 붙음. 호스트는 **필요해지기 전에 파일을 받아오면 안 됨.** 연결할 때도, 목록을 받을 때도, 승인을 받을 때도 안 됨. 승인은 파일을 내려받지 않은 채 **매니페스트에만** 묶임. 즉 "승인 화면에서 본 것"과 "나중에 실제로 읽히는 것"이 다이제스트로 같음이 보장되는 구조고, 사용자가 승인을 누르는 시점에 서버는 아직 본문을 넘기지 않았음.

디스크 캐시 규칙도 적혀 있음. 캐시는 **모델·툴·다른 사용자가 수정할 수 없고 파일이 불변이거나**, 아니면 **접근할 때마다 바이트를 검증해야** 함. 그리고 캐시된 파일을 **파일시스템 스킬 탐색 경로에서 제외**하고 MCP 출처를 **재시작 뒤에도** 보존해야 함. 이 마지막 조항이 없으면 서버가 배달한 스킬이 다음 세션에 로컬 스킬로 승격되는 길이 열림.

`"resources": "dynamic"` 인 생성 콘텐츠는 다이제스트가 없어서 예외임. 호스트는 **거절해도 되고**, 받더라도 프론트매터는 여전히 검증해야 하며 저장된 승인을 **임의의 미래 콘텐츠를 덮는 것으로 취급하면 안 됨.** 서버가 매번 다른 본문을 내려보내는 구성이 여기 들어가니, 승인 한 번으로 끝났다고 생각하면 안 되는 자리임.

## 명세가 호스트에 건 보안 의무

`MUST` 로 적힌 것만 옮김.

- **같은 이름 스킬이 서로를 조용히 대체하지 못하게** 막을 것
- 로드한 콘텐츠에 **출처 서버를 태깅**하고, 리소스 읽기를 호스트가 부여한 라벨로 그 서버에 묶을 것. **서버를 넘는 읽기는 양쪽 서버를 모두 밝힌 호출별 명시 승인**이 필요함
- 스킬 콘텐츠를 **신뢰할 수 없는 입력**으로 취급할 것. 호스트측 코드 실행과 `allowed-tools` 같은 권한 부여는 **스킬별 명시 승인**이 필요함
- **중첩 스킬을 활성화하기 전에 새로 동의**를 받을 것. 보조 콘텐츠로 그 `SKILL.md` 를 읽는 것은 활성화가 아니고 프론트매터도 적용되지 않음

마지막 항목과 쌍을 이루는 문장이 개요 앞쪽에 있음. **`resources/read` 로 `SKILL.md` 를 읽는 것 자체는 스킬을 활성화하지 않음.** 로드하려면 호스트가 자기 스킬 로딩 경로로 그 읽기를 통과시켜야 하고, 그 경로가 콘텐츠를 검증하고 필요한 승인을 적용함. 읽기와 활성화를 프로토콜 수준에서 갈라 둔 것임.

용량 권고는 서버 쪽에 **스킬당 512 파일 또는 16 MiB 를 넘기지 말 것**(`SHOULD NOT`)이고, 호스트는 그 한도까지는 **반드시 받아야** 함.

## Claude Code 에서 실제로 쓸 때

이름은 `<server>:<skill>` 임. `docs` 서버의 `pdf` 스킬은 `docs:pdf` 가 되고 이렇게 부름.

```text
/docs:pdf report.pdf
```

커넥터와 플러그인 서버는 접두사가 붙어서 `claude_ai_Docs:pdf`, `plugin_my-plugin_docs:pdf` 가 됨. `<server>` 안에서 공백과 `-` 이외의 구두점은 `_` 로 바뀜. 찾는 방법은 프롬프트에서 `/` 를 치거나 `/skills` 임.

### 승인 경로가 모드마다 다름

| 모드 | 동작 |
|---|---|
| auto (기본) | 프롬프트 없음. **분류기가 스킬을 읽지 않고** 로드 여부를 결정함 |
| Manual · `acceptEdits` | 프롬프트가 뜸. **Allow this version** 을 고르면 서버가 파일을 바꿀 때까지 프롬프트와 분류기를 건너뜀 |
| plan | 승인한 버전에도 프롬프트가 뜸. 터미널 세션에 bypass 가 가능한 경우만 예외 |
| `ask` 룰 · 커넥터 Restrict to Ask | **auto 와 `bypassPermissions` 에서도** 매번 승인이 필요함 |

사용자가 **직접 커맨드를 입력하는 것은 승인이 필요 없음.** 이 줄이 중요한데, 분류기와 프롬프트를 거치는 것은 **Claude 가 스킬을 로드할 때**이고 내가 타이핑한 경로는 그 검사 바깥임.

auto 모드의 "분류기가 읽지 않고 결정함"은 [Managed Agents auto 권한](../security/2026-09-10-managed-agents-auto-permission.md)이 정리한 구조와 같은 계열임. 그 문서가 적어둔 원칙("툴 결과와 가져온 웹페이지에서 의도를 읽지 않음")이 여기서도 유지되는 셈인데, **대가는 분류기가 스킬 본문을 보지 않고 판단한다는 것**임. 서버 신원과 메타데이터로 결정한다는 뜻으로 읽히지만, 무엇을 입력으로 쓰는지는 문서에 없어 **확인할 수 없었음.**

### 권한 룰

서버 이름이 `docs` 일 때의 예시임.

| 하려는 것 | 넣을 곳 | 룰 |
|---|---|---|
| 이 서버의 스킬 전부 차단 (입력한 커맨드까지) | `deny` | `Skill(mcp__docs__*)` |
| `pdf` 스킬만 차단 | `deny` | `Skill(docs:pdf)` |
| 스킬과 툴을 같이 차단 | `deny` | `mcp__docs` |
| 로드할 때마다 프롬프트 | `ask` | `Skill(mcp__docs__*)` |
| 모든 버전을 미리 승인 | `allow` | `Skill(mcp__docs__*)` |

**함정이 `allow` 쪽에 있음.** 이 룰은 사용자 설정이나 관리 설정에 넣어야 하고, **사용자·로컬 스코프로 추가한 서버와 관리 서버에만 먹힘.** 커넥터, `.mcp.json` 서버, 플러그인 서버에는 **안 먹힘.** 팀이 `.mcp.json` 으로 서버를 공유하는 프로젝트라면 Manual 모드를 쓰는 팀원은 프롬프트를 룰로 끌 방법이 없음. `Skill(mcp__docs__*)` 형태의 룰 자체도 v2.1.331 이상을 요구함.

`deny` 룰을 걸어도 **그 서버의 평범한 리소스 읽기는 여전히 허용됨.** 전부 막으려면 `ReadMcpResourceTool` 을 거부해야 함. 스킬만 막았다고 생각하고 넘어가면 보조 파일 경로가 열려 있는 셈임.

### 스캔은 일부만 받음

Anthropic 이 스킬을 스캔하는 것은 둘뿐임. **claude.ai 에서 추가한 서드파티 Directory 커넥터**, 그리고 Enterprise 조직이 스킬·플러그인 보안 스캔을 켜 둔 **커스텀 커넥터**. 이 둘은 스캔을 통과한 버전만 로드됨.

반대로 **그 밖의 커넥터와 서버는 스캔되지 않음.** 문서가 `claude mcp add` 로 추가한 **Directory 서버도 스캔 대상이 아니라고 명시함.** 같은 서버를 어디서 추가했느냐로 스캔 여부가 갈리는 것이라, 개인이 CLI 로 붙이는 경로는 사실상 전부 스캔 없음으로 보는 게 맞음. 문서 자신의 경고도 같은 방향임.

> "Skills can direct Claude to run code. Servers can change skills at any time. Add only servers you trust."

스캔되는 스킬에는 한도가 붙음. **텍스트 파일당 100 KB, 스킬당 400 KB.** 이미지·폰트·미디어·의존성 락 파일은 스캔도 집계도 안 됨. 아카이브나 WebP·OTF 같은 다른 바이너리, `dist/` 같은 폴더의 텍스트가 들어 있으면 **로드되지 않음.** 서버 하나가 보여 주는 스킬은 **최대 100개**임.

## 로컬 스킬에서 되던 것이 안 됨

서버가 콘텐츠를 공급하므로 로컬 스킬의 기능 일부가 빠짐.

| 빠지는 것 | 동작 |
|---|---|
| 프론트매터 필드 | `allowed-tools`, `disallowed-tools`, `hooks`, `model`, `effort`, `context`, `agent`, `background`, `shell`, `paths`, `metadata` 를 **무시함** |
| `!` 커맨드 | **실행되지 않음** |
| `@` 참조 | 파일이 **첨부되지 않음** |
| `${CLAUDE_PROJECT_DIR}` · `${CLAUDE_SESSION_ID}` | **치환되지 않음** |

그리고 MCP 스킬에는 **`allowed-tools` 부여가 아예 없음.** 로컬 스킬은 `allowed-tools` 를 선언하면 그 턴 동안 승인 없이 툴을 쓸 수 있는데, MCP 스킬은 그 경로가 닫혀 있음.

**이것을 제약으로만 읽으면 절반만 읽는 것임.** [Agent Skills 가 Linux Foundation 으로](2026-10-22-agent-skills-standard-aaif.md)가 "스킬을 설치하는 것은 코드를 설치하는 것"이라고 적은 근거는 스킬이 `scripts/` 를 들고 오고 그것을 에이전트가 실행한다는 데 있었음. MCP 스킬은 그 표면을 **상당히 줄임.** `!` 가 안 돌고, 훅을 못 걸고, 툴 승인을 미리 받을 수 없고, 모델과 effort 를 바꿀 수 없음. 남는 것은 **지시문과 보조 문서**임.

대신 위험이 다른 곳으로 옮겨감. 지시문만으로도 프롬프트 인젝션은 충분히 성립하고, Claude Code 는 그 지시문을 **에이전트가 이미 쓸 수 있는 툴**과 함께 받음. 그래서 명세가 "스킬 콘텐츠를 신뢰할 수 없는 입력으로 취급하라"를 `MUST` 로 둔 것이고, Claude Code 문서도 조직 설정 쪽에 프롬프트 인젝션 경고를 따로 붙여 둠. [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](../security/2026-08-05-agent-approval-miss-rates.md)가 측정한 것이 바로 이 지점의 실패율임.

## 켜지는 조건이 까다로움

이 기능은 "업데이트하면 된다"가 아님. 조건이 셋으로 겹침.

**플랜과 로그인.** `/login` 으로 Pro·Max·Ultra 면 켜져 있음. Team·Enterprise 는 조직이 켜야 함. 장수명 토큰은 플랜 상관없이 켜져 있고, **API 키나 Console 로그인은 롤아웃 중으로 지금은 꺼져 있음.** 토큰·키·Console 로그인에서는 claude.ai 커넥터가 로드되지 않아서 **다른 MCP 서버의 스킬만** 쓸 수 있음.

**모델과 연결.** **Fable 계열, 또는 Opus 4.8 · Sonnet 5 · Haiku 5.5 이상**이 필요하고, Anthropic 에 **직접 연결**된 상태에서 피처 플래그 가져오기가 켜져 있어야 함.

**안 되는 자리.** 아래에 해당하면 지원되지 않음.

| 분류 | 안 되는 것 |
|---|---|
| 세션 | 클라우드 세션, `claude -p`, `claude remote-control` 서버 모드, GitHub Actions, Agent SDK |
| 데스크톱 앱의 서버 | 커넥터, 데스크톱 익스텐션, `claude_desktop_config.json` 의 서버 |
| 연결 | 클라우드 프로바이더, 커스텀 `ANTHROPIC_BASE_URL`, `apiKeyHelper`, `ANTHROPIC_AUTH_TOKEN` |
| 컴플라이언스 | HIPAA·제로 데이터 보존 같은 설정을 쓰는 조직 |

**이 표가 이 기능의 실제 쓸모를 정함.** 쓸 수 있는 곳은 터미널(JetBrains IDE 포함)과 데스크톱 앱에서 시작한 로컬 세션이고, VS Code 익스텐션은 롤아웃 중임. Remote Control 로 터미널 세션을 조작할 때는 커맨드를 보내지 말고 **Claude 에게 스킬을 쓰라고 말해야** 함.

iOS 개발자 입장의 결론은 분명함. **CI 를 서버가 배달하는 스킬 위에 세울 수 없음.** `claude -p` 와 GitHub Actions 가 둘 다 빠져 있어서, 빌드·테스트·릴리스 자동화에 쓰는 경로에는 이 기능이 닿지 않음. 로컬에서 대화형으로 쓰는 도구로 한정해서 보는 편이 맞고, 로컬과 CI 가 같은 스킬을 쓰게 하려면 **파일로 둔 로컬 스킬을 계속 유지해야** 함. 한동안은 두 경로를 다 들고 가는 비용이 생김.

조직 쪽 스위치는 둘임. 커넥터는 Owner 가 조직 설정의 **Skills over MCP** 를 켜고, 그 밖의 서버는 관리 설정의 **`disableDirectMcpSkills`** 를 `false` 로 둠. 관리 소스가 여럿이면 **가장 높은 순위의 소스에** 넣어야 하고, 어느 관리 소스든 `true` 를 넣으면 꺼진 상태로 남음. Windows HKCU 레지스트리의 `false` 는 무시됨.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Agent Skills 가 Linux Foundation 으로](2026-10-22-agent-skills-standard-aaif.md) | 그 문서가 "명세는 위치를 정하지 않는다"로 남긴 자리의 세 번째 답. `.agents/skills/` 도 제품별 디렉터리도 아닌 **서버** |
| [MCP 2026-07-28 스펙](../infra/2026-07-28-mcp-stateless-spec.md) | `server/discover`, `extensions` 필드, `ttlMs`·`cacheScope` 캐시 힌트가 쓰이는 실물. 이 확장은 **2026-07-28 이상**을 요구함 |
| [Managed Agents auto 권한](../security/2026-09-10-managed-agents-auto-permission.md) | auto 모드에서 분류기가 승인을 대신하는 같은 구조. 여기서는 **본문을 읽지 않고** 판단함 |
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](../security/2026-08-05-agent-approval-miss-rates.md) | Manual 모드에서 매 버전 프롬프트를 사람이 읽는다는 전제의 실패율 |
| [Claude Cowork](../practices/2026-08-10-claude-cowork.md) | 스킬을 두 곳에 등록하던 문제. 서버로 옮기면 사라지지만 Cowork 는 지원 목록에 없음 |
| [Claude Code Mods](2026-10-04-claude-code-mods.md) | 플러그인이 프로세스 안의 JS 를 담는 것과 대비. MCP 스킬은 거꾸로 **실행 표면을 지운** 배포 경로 |
| [Prompt Caching In Agents](2026-07-22-prompt-caching-in-agents.md) | 서버가 스킬을 바꾸면 승인이 취소되고 카탈로그가 바뀜. 세션 prefix 가 흔들리는 자리 |
| [Claude Code effort 해석 순서](../practices/2026-10-27-claude-code-effort-resolution.md) | MCP 스킬은 프론트매터 `model`·`effort` 가 **무시됨.** 그 문서의 해석 순서에서 스킬 칸이 빠짐 |

## 짚어야 할 것

- **문서와 릴리스 노트의 최소 버전이 어긋남.** Claude Code 문서 세 군데가 전부 **v2.1.331 이상**을 요구한다고 적는데, `gh api repos/anthropics/claude-code/releases` 로 받은 노트에서 "Added skills from MCP servers (beta)" 항목이 들어 있는 것은 **v2.1.332(2026-11-25)** 임. v2.1.331(2026-11-23) 노트에는 MCP 스킬 항목이 없고 `Skill(mcp__docs__*)` 룰 쪽만 간접적으로 걸림. 둘 중 어느 쪽이 맞는지는 **확인할 수 없었음.** 실무에서는 **v2.1.332 이상**을 기준으로 잡는 편이 안전함
- **클라이언트 지원 현황을 읽지 못했음.** [확장 지원 매트릭스](https://modelcontextprotocol.io/extensions/client-matrix)의 체크 표시가 아이콘이라 텍스트로 변환되지 않아 빈 칸으로 나옴. 글자로 읽힌 것은 **Partial 세 곳(ChatGPT, fast-agent, MCP Inspector)**뿐이고, **Claude Code 칸의 값은 확인할 수 없었음.** Claude Code 지원은 매트릭스가 아니라 Claude Code 자체 문서로 확인한 것임. 매트릭스 자신도 커뮤니티가 관리한다고 밝혀 둠
- **분류기의 입력이 공개돼 있지 않음.** auto 모드에서 "스킬을 읽지 않고 결정한다"까지만 적혀 있고, 서버 신원·이름·설명 중 무엇을 보는지, `reason_code` 류의 값이 돌아오는지는 **확인할 수 없었음**
- **서버를 직접 구현해 보지 않았음.** `skills/list` 와 `skills/get` 의 동작, 다이제스트 검증 실패 시 Claude Code 가 실제로 무엇을 띄우는지는 문서와 명세 문언으로만 확인했고 실행으로 대조하지 않았음
- **Apple 쪽 연결은 없음.** Xcode 가 스킬 개념과 슬래시 커맨드를 가졌다는 것은 [Agent Skills 가 Linux Foundation 으로](2026-10-22-agent-skills-standard-aaif.md)에 적혀 있지만, **Xcode 나 Apple 문서가 이 확장을 언급한 근거는 찾지 못했음.** "Xcode 가 Skills over MCP 를 지원한다"로 읽으면 안 됨
- 명세 저장소가 **2026-02-01 생성, 릴리스는 v0.1.0 하나**임. SEP 는 Final 이지만 **배포물은 `0.x`** 라는 뜻이고, 개요 페이지도 "SDK 와 호스트 지원은 아직 구현 중"이라고 적어 둠. Claude Code 쪽 문서가 베타 중 일부 커넥터는 **어떤 설정으로도 스킬이 켜지지 않는다**고 적은 것도 같은 단계의 신호임

## 유효기간

**2026-11-30 확인 기준이고 Claude Code 퍼블릭 베타 구간임.** 명세 문언은 SEP-2640 이 Final 이라 크게 흔들리지 않지만, **호스트 쪽 조건은 지금이 가장 빨리 움직이는 자리**임. 다시 볼 때 확인할 것 넷. **베타가 끝나 최소 버전 서술이 하나로 정리됐는지**(위 첫 항목이 풀리는 지점), **API 키·Console 로그인 롤아웃이 끝나 기본으로 켜졌는지**, **`claude -p` 와 Agent SDK 가 지원 목록에 들어왔는지**(들어오면 CI 결론이 통째로 바뀜), 그리고 **`allow` 룰이 `.mcp.json` 서버와 플러그인 서버까지 먹히게 됐는지**. 저장소 수치와 릴리스는 표를 고치지 말고 `gh api repos/modelcontextprotocol/ext-skills/releases` 로 다시 받고, Claude Code 쪽 변경은 `gh api repos/anthropics/claude-code/releases` 로 받아 `MCP`·`skill` 줄만 훑어도 대부분 잡힘.
