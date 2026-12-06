---
title: 컴퓨터 사용 승인에 시계가 붙었음, 그런데 기능 문서는 아직 세션 스코프로만 적혀 있음
source: https://github.com/anthropics/claude-code/releases/tag/v2.1.335
author: Anthropic
published: 2026-12-03
collected: 2026-12-06
tags: [agent-security, claude-code, permissions, human-in-the-loop, macos, coding-agent, guardrail]
---

출처: [Claude Code v2.1.335 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) (2026-12-03) · [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) (2026-12-03) · [v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) (2026-12-04) · [Let Claude use your computer from the CLI](https://code.claude.com/docs/en/computer-use) · [Claude Desktop 의 App permissions 절](https://code.claude.com/docs/en/desktop#app-permissions) (문서 두 건은 **2026-12-06 확인**. 릴리스 날짜는 `gh api repos/anthropics/claude-code/releases` 의 `published_at`(UTC) 기준이고, 문서 본문은 같은 경로의 `.md` 로 받아 전문을 대조했음)

## 요약

**2026-12-03 v2.1.335 에서 컴퓨터 사용 승인이 시간으로 끊기게 됐음.** 릴리스 노트 문언이 "Changed computer use approvals to end after 2 hours without computer use (30 minutes for the clipboard and system shortcuts), and always 24 hours after you approve" 임. 즉 시계가 둘 붙었음. **무사용 2시간**(클립보드·시스템 단축키는 **30분**)과 **승인 시점부터 24시간**의 절대 상한임.

문제는 **기능 문서가 이 사실을 아직 적지 않았다는 것**임. CLI 쪽 컴퓨터 사용 문서는 절 제목이 `Approve apps per session` 이고 본문이 "Choose **Allow for this session** or **Deny**." 까지임. **13,111자 전문에 시간·만료를 뜻하는 단어가 하나도 없음.** Desktop 쪽 `App permissions` 절도 "How long approvals last" 를 적지 않음. 그 페이지에 있는 시계는 **Dispatch 가 띄운 세션의 30분 만료**와 **사이트 승인의 24시간**이고, 둘 다 앱 승인과 다른 기능임. 문서만 읽고 설계하면 **승인이 세션 끝까지 간다고 읽게 됨.**

같은 주에 컴퓨터 사용이 **연속 세 릴리스에서 조여졌음.** 2.1.335 가 "more actions are refused and more apps have less access", 2.1.336 이 "more clicks are refused and some apps are view only" 임. 켜는 경로도 바뀌어서 `/mcp` 에서 켤 때 경고가 담긴 다이얼로그를 **먼저** 띄움. **이 저장소 기준으로 중요한 결론은 하나임. 컴퓨터 사용은 이제 문서상으로도 동작상으로도 "사람이 앉아 있는 동안만 도는 경로" 로 못이 박혔음.**

## 세 릴리스가 컴퓨터 사용에 한 것

릴리스 노트에서 `computer use` 가 들어간 줄만 뽑은 것임. 분류는 노트가 쓴 것임.

| 바뀐 것 | 분류 | 버전 · 날짜 |
|---|---|---|
| 승인이 무사용 2시간 / 클립보드·시스템 단축키 30분 / 승인 후 24시간으로 끊김 | Changed | v2.1.335 · 2026-12-03 |
| macOS 안전 규칙 갱신, **더 많은 동작이 거부되고 더 많은 앱의 접근이 줄어듦** | Changed | v2.1.335 · 2026-12-03 |
| `/mcp` 에서 켤 때 경고가 담긴 다이얼로그로 먼저 물음. 이미 켠 사람은 안 물음 | Changed | v2.1.335 · 2026-12-03 |
| macOS 안전 규칙 갱신, **더 많은 클릭이 거부되고 일부 앱이 view only** 가 됨 | Changed | v2.1.336 · 2026-12-03 |
| 줄바꿈으로 끝나는 여러 줄 텍스트 입력 실패 수정 | Fixed | v2.1.337 · 2026-12-04 |
| **한국어·러시아어 등의 키보드가 켜져 있으면** 붙여넣기·복사·저장 대신 전체 선택이 되던 것 수정 | Fixed | v2.1.337 · 2026-12-04 |

마지막 줄은 이 저장소 주인에게 직접 걸림. **2.1.337 이전에는 한글 입력 소스를 켜 둔 Mac 에서 컴퓨터 사용의 복사·붙여넣기·저장이 조용히 전체 선택으로 바뀌었음.** 에이전트가 "저장했습니다"로 보고하고 실제로는 안 된 종류의 실패이고, 릴리스 노트가 이것을 Fixed 로 적기 전까지는 원인을 알 방법이 없었음. 컴퓨터 사용을 쓸 거면 **2.1.337 이상이 사실상 하한**임.

## 시계가 세 개라는 것

승인 하나에 끊기는 조건이 셋 붙었고 성격이 다름.

| 조건 | 값 | 성격 |
|---|---|---|
| 무사용 | 2시간 | 유휴 타임아웃. 쓰면 다시 늘어나는 것으로 읽힘 |
| 클립보드·시스템 단축키 무사용 | 30분 | 같은 유휴 타임아웃인데 더 위험한 권한만 짧게 |
| 승인 이후 | 24시간 | 절대 상한. 계속 써도 끊김 |

그리고 **세션 락은 이 시계와 별개로 돎.** 문서가 "A session takes a lock at its first computer use action and releases it when the session exits, not when the task finishes" 로 적음. 즉 **승인은 만료되는데 락은 세션이 죽을 때까지 남음.** 둘을 같은 것으로 묶어 읽으면 "락이 살아 있으니 승인도 살아 있다"로 틀리게 됨.

## 앱 등급은 고정이고 터미널은 타이핑을 못 함

Desktop 문서의 `App permissions` 표가 등급을 셋으로 못 박음. 문서 문언이 "These tiers are fixed by app category and can't be changed" 임.

| 등급 | 할 수 있는 것 | 대상 |
|---|---|---|
| View only | 스크린샷에 보이는 것까지 | 브라우저, 트레이딩 플랫폼 |
| Click only | 클릭·스크롤. **타이핑과 키보드 단축키는 안 됨** | 터미널, IDE |
| Full access | 클릭·타이핑·드래그·키보드 단축키 | 그 밖의 대부분 |

CLI 문서는 같은 내용을 한 줄로 적고 Desktop 문서로 넘김. 여기에 더해 **승인 프롬프트에 경고가 붙는 앱**을 따로 표로 둠. 터미널·iTerm·VS Code·Warp 류는 "Can run commands on your computer", Finder 는 "Can open, change, or delete any file, and run apps and scripts", System Settings 는 "Can change system settings" 임.

실무 결론이 여기서 갈림. **에이전트가 화면으로 Xcode 를 몰게 하는 구성은 설계상 막혀 있음.** IDE 는 click only 라 타이핑이 안 되므로 코드를 화면으로 치는 경로는 애초에 없음. [Xcode 27의 에이전트 표면](../agents/2026-08-26-xcode-27-agent-surface.md)이 정리한 대로 Xcode 자신이 MCP 서버로 빌드·디버거·스킴을 툴로 노출하므로, 에이전트가 Xcode 를 쓰는 바른 경로는 그쪽임. 컴퓨터 사용은 **그 MCP 가 닿지 않는 자리**, 즉 시뮬레이터와 실행 중인 앱의 화면에만 쓰는 것이 맞음. 문서 자신도 "Screen control is reserved for things nothing else can reach: native apps, simulators such as the iOS Simulator, and tools without an API" 로 적음.

## iOS 앱 쪽에서 실제로 걸리는 자리

문서가 시뮬레이터 구동을 예시로 직접 들고 있음. 예시 프롬프트가 "Open the iOS Simulator, launch the app, tap through the onboarding screens, and tell me if any screen takes more than a second to load" 임. 그런데 **같은 요청을 Desktop 앱에서 하면 화면 제어가 아니라 전용 iOS Simulator 창이 열림**을 문서가 명시함. 즉 같은 말을 해도 CLI 와 Desktop 이 다른 경로로 감.

그 위에 이번 시계가 얹히면 이렇게 됨.

- **무인 루프가 안 됨.** 컴퓨터 사용은 `-p` 비대화형에서 아예 안 되고, 대화형에서도 24시간 상한이 있음. 밤새 돌려 두는 UI 회귀 루프는 지원되는 모양이 아님
- **긴 세션 중간에 재승인 프롬프트가 끼어듦.** 빌드가 오래 걸려 2시간 동안 화면을 안 건드리면 승인이 끊김. 끊긴 뒤 다음 동작에서 다시 물음
- **스크린샷은 자동으로 축소됨.** 16인치 MacBook Pro 네이티브 Retina 가 3456×2234 로 잡혀 약 1372×887 로 내려가고 **조절 설정이 없음.** 작은 글자를 읽혀야 하면 디스플레이 해상도가 아니라 앱 쪽 글자 크기를 올리라고 문서가 적음
- **터미널 창은 스크린샷에서 제외됨.** 세션 자신의 출력이 모델로 되돌아가지 않게 한 것이고, `Esc` 키 입력은 소비돼서 화면 쪽 프롬프트 인젝션이 그 키로 다이얼로그를 닫지 못하게 해 둠

## 승인을 더 자주 묻는 것이 보안인가

이 저장소에 반대 방향의 데이터가 이미 있음. [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](./2026-08-05-agent-approval-miss-rates.md)가 약 **40만 9천 건의 결정**에서 **전체 판정 정확도 66.3%** 를 보고하고, human-in-the-loop 승인은 보안 경계로는 결함이 있다고 결론지었음. 그 기준으로 보면 만료 시계는 **사람에게 물어보는 횟수를 늘리는 변경**이고, 정확도가 66%인 판정자를 더 자주 호출하는 것 자체가 안전을 올려 주지는 않음.

그래도 이 변경이 값어치가 있는 이유는 다른 데 있음. **끊기는 것은 승인이 아니라 권한의 수명임.** 한 번 승인한 앱이 세션 내내 살아 있으면, 그 세션이 하루 넘게 열려 있는 흔한 경우에 권한 창이 무한히 열린 상태가 됨. 24시간 상한은 그 창에 바닥을 깔아 주는 것이고, 이것은 판정 정확도와 독립적임. [Claude Code 2.1.309의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md)이 내린 결론, 즉 로컬 권한 규칙은 신뢰 경계가 아니라 완화 수단이라는 판단이 여기에도 그대로 적용됨. **시계는 완화 수단으로 괜찮고, 경계로 쓰면 안 됨.**

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](./2026-08-05-agent-approval-miss-rates.md) | 승인 횟수를 늘리는 변경이 정확도 66.3% 판정자에게 무엇을 하는지. 이번 시계의 값어치는 판정이 아니라 권한 수명 쪽에 있음 |
| [Claude Code 2.1.309의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md) | 로컬 권한 규칙은 완화 수단이라는 결론. 컴퓨터 사용은 문서가 스스로 샌드박스가 아니라고 적은 경로라 더 강하게 적용됨 |
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 문자열 검사 대신 울타리로 가는 흐름의 짝. 거기는 경로 울타리, 여기는 시간 울타리임 |
| [macOS Full Disk Access 제한 예고](./2026-10-02-macos-full-disk-access-controls.md) | Apple 이 에이전트를 근거로 OS 권한을 좁히는 중인데, 화면·입력 권한 쪽은 Accessibility 와 Screen Recording 두 개로 그대로임 |
| [Xcode 27의 에이전트 표면](../agents/2026-08-26-xcode-27-agent-surface.md) | IDE 가 click only 라서 Xcode 는 화면이 아니라 그쪽 MCP 로 몰아야 함 |
| [Xcode 27.2 RC, 에이전트가 커버리지를 읽게 됨](../agents/2026-10-19-xcode-27-2-rc-coverage-mcp.md) | 에이전트가 스크린샷으로 "됐습니다"만 보고하는 문제. 2.1.337 의 한글 키보드 버그가 바로 그 모양의 실패였음 |

## 짚어야 할 것

- **시간 제한의 1차 출처가 릴리스 노트 한 줄뿐임.** CLI 컴퓨터 사용 문서(`computer-use.md`, 13,111자)와 Desktop 문서의 `App permissions` 절을 둘 다 받아 봤고 **시간·만료 관련 문언이 없음.** 그래서 이 문서의 수치는 전부 릴리스 노트 문언을 그대로 옮긴 것이고, 기능 문서로 교차 확인한 값이 아님
- **2시간 시계가 세션 단위인지 앱 단위인지 갈리지 않음.** 노트가 "computer use approvals" 로 복수형만 쓰고 단위를 적지 않았음. 앱 A 를 쓰는 중에 앱 B 의 승인이 유휴로 끊기는지는 **확인할 수 없었음**
- **만료 후 동작도 적혀 있지 않음.** 다시 프롬프트가 뜨는지, 호출이 에러로 떨어지는지 노트에 없음. Desktop 의 Dispatch 절은 같은 상황을 "expire after 30 minutes and re-prompt" 로 적지만 그것은 다른 기능의 문언임
- **"newer safety rules" 의 내용이 공개되지 않음.** 어떤 동작이 거부되게 됐는지, 어느 앱 범주가 view only 로 내려갔는지 목록이 없음. 2.1.335 와 2.1.336 이 같은 문장을 이틀 사이에 두 번 적었다는 것까지만 확인됨
- **iOS Simulator 의 등급이 문서에 명시돼 있지 않음.** 표의 대상 열에 시뮬레이터가 없고 "most other apps" 에 들어간다고 읽는 것이 자연스럽지만, 그렇게 적힌 문언은 없음. 타이핑이 되는지는 **확인할 수 없었음**
- **직접 돌려보지 않았음.** 이 문서는 릴리스 노트와 공식 문서만 읽은 것임. 이 환경에 macOS 가 없어 시계를 실측할 수 없었음
- 컴퓨터 사용 자체가 CLI 에서는 **macOS 전용이고 Pro·Max·Ultra 플랜**, Team·Enterprise 는 공개 베타로 **v2.1.336 이상 + Owner 가 조직에 켜 줘야 함.** Amazon Bedrock·Google Cloud·Microsoft Foundry 경유로는 쓸 수 없고 `-p` 에서도 안 됨

## 유효기간

**2026-12-06 확인 기준이고 Claude Code 최신 릴리스가 v2.1.337 시점임.** 시간 수치(2시간 / 30분 / 24시간)는 **릴리스 노트에만 있는 값이라 가장 먼저 움직일 자리**임. 다시 볼 때 확인할 것 셋. **기능 문서의 `Approve apps per session` 절에 시간 문언이 들어왔는지**(들어오면 이 문서의 핵심 유보가 풀림), **등급 표의 대상 열에 시뮬레이터가 명시됐는지**, 그리고 **"newer safety rules" 의 내용이 문서나 [컴퓨터 사용 안전 가이드](https://support.claude.com/en/articles/14128542)로 공개됐는지**. 버전별 변경은 `gh api repos/anthropics/claude-code/releases` 로 받아 `computer use` 줄만 훑어도 대부분 잡히고, 이 기능은 2026-12-03 ~ 12-04 사흘 동안 세 릴리스에서 건드려졌으므로 **다시 볼 때 이미 또 바뀌어 있다고 보는 편이 맞음.**
