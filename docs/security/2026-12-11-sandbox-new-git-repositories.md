---
title: 샌드박스 안에서 새 git 저장소 만들기, 2.1.346 이 연 구멍과 막아 두던 이유
source: https://github.com/anthropics/claude-code/releases/tag/v2.1.346
author: Anthropic
published: 2026-12-11
collected: 2026-12-14
tags: [agent-security, claude-code, permissions, sandboxing, macos, source-control]
---

출처: [Claude Code v2.1.346 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) (릴리스 날짜는 `gh api repos/anthropics/claude-code/releases` 의 `published_at` 기준 **2026-12-11T19:54:56Z**) · [All settings](https://code.claude.com/docs/en/settings-reference) 의 `sandbox.allowNewRepositories`·`sandbox.bwrapPath`·`sandbox.socatPath` 절 · [Bash sandboxing reference](https://code.claude.com/docs/en/sandbox-reference) · [Troubleshoot Bash sandboxing](https://code.claude.com/docs/en/sandbox-troubleshooting) · [Bash sandboxing overview](https://code.claude.com/docs/en/sandboxing) (문서 넷은 **2026-12-14 확인**)

## 요약

**2026-12-11 v2.1.346 에 `sandbox.allowNewRepositories` 가 붙었음.** 켜면 macOS 에서 샌드박스된 명령이 작업 디렉터리 **안쪽 두 단계까지**의 새 폴더에 git 저장소를 클론하거나 만들 수 있음. 기본값은 `false` 이고, 끈 상태에서 샌드박스된 `git clone` 이 새 폴더로 들어가면 **`Operation not permitted`** 로 실패함. 설정 문서가 이 키에 대해 **"Turning this key on weakens the sandbox"** 라고 직접 적어 뒀음.

**왜 막혀 있었는지가 이 변경의 본체임.** 샌드박스는 새로 생긴 `HEAD`·`objects`·`refs` 와 새 `.git` 을 **명령이 끝난 뒤 이름을 바꾸거나 지움.** 내용이 있는 폴더는 `<name>.claude-sandbox-quarantine-<hex>` 로 격리됨. 즉 "저장소를 못 만든다"는 샌드박스의 부작용이 아니라 **git 메타데이터를 쓰기 금지 대상으로 본 설계**의 결과임. 레퍼런스가 그 이유를 따로 적어 둠. 샌드박스된 명령이 `.git` 에 악성 파일을 심으면 **다음에 사람이나 CI 가 git 을 돌릴 때 샌드박스 밖에서** 파일이 써지거나 프로그램이 실행됨.

같은 릴리스에 **샌드박스가 자기 도구를 신뢰 경계 안으로 끌어들인 변경 둘**이 더 있음. Linux 에서 샌드박스가 `PATH` 앞에 다른 것이 있어도 **시스템의 `bwrap` 과 `socat` 을 쓰게 바뀌었고**(breaking), macOS·Linux 에서 **Claude Code 자신의 프로그램을 읽기 전용으로** 묶음. 셋을 같이 놓으면 방향이 하나임. **샌드박스가 막아야 할 대상에 "나중에 샌드박스 밖에서 실행될 것"을 포함시키는 중임.**

## 막아 두던 쪽의 실제 동작

트러블슈팅 문서가 적은 것임. 이 동작은 설정 하나가 아니라 **명령이 끝난 뒤 Claude Code 가 치우는 절차**로 구현돼 있음.

| 샌드박스 안에서 생긴 것 | 명령이 끝난 뒤 | 되살리는 법 |
|---|---|---|
| 새 `HEAD`, 새 `.git` 파일, 빈 `.git` 폴더 | 지워질 수 있음 | 그 폴더의 세션을 닫고 직접 다시 만듦 |
| 내용이 있는 새 `objects`·`refs` 폴더 | `<name>.claude-sandbox-quarantine-<hex>` 로 **이름만 바뀜**(내용은 그대로) | 상위 폴더의 세션을 닫고, `HEAD` 파일이나 심링크를 상위 폴더 밖으로 옮긴 뒤 이름을 되돌림 |
| Linux·WSL2 에서 거부된 경로 | **0바이트 읽기 전용 플레이스홀더**가 남을 수 있음 | `claude doctor` 뒤 마스크 파일 제거 절차 |

문서가 "이 세 이름이 있으면 폴더가 **bare 저장소처럼 보인다**"고 적어 둠. 즉 판정 기준이 git 의 실제 상태가 아니라 **이름 패턴**임. 그래서 git 과 무관하게 `objects` 나 `refs` 라는 폴더를 쓰는 코드도 같이 걸림. 남은 플레이스홀더는 **다음 세션에서 같은 이름의 파일·폴더 생성까지 실패시킴.** 샌드박스가 세션 경계를 넘어 흔적을 남기는 자리라 알아둘 값어치가 있음.

## 2.1.346 이 연 구멍의 모양

설정 문서가 적은 범위임. 조건이 셋 다 좁음.

| 항목 | 값 |
|---|---|
| 플랫폼 | **macOS 만.** Linux·WSL2 는 이 키의 서술에 없음 |
| 깊이 | 작업 디렉터리 안쪽 **두 단계까지**의 새 폴더. 예로 `lib`, `vendor/lib` |
| 제외 | **점으로 시작하는 경로는 계속 차단.** 예로 `.build/lib` |
| 스코프 | 사용자 설정 또는 managed |
| 기본값 | `false`. 끈 상태의 증상은 `Operation not permitted` |
| 최소 버전 | **v2.1.346** |

`vendor/lib` 가 예로 들어간 것을 보면 노린 자리는 분명함. **의존성을 서브디렉터리로 클론해 쓰는 프로젝트**임. iOS 쪽으로 옮기면 SPM 은 `.build` 아래로 받으므로 점 경로 제외에 걸려 이 키로는 안 풀리고, 작업 디렉터리 안에 직접 클론하는 스크립트나 `vendor/` 관례를 쓰는 레포가 대상임.

## 같은 릴리스의 나머지 샌드박스 변경

| 변경 | 성격 | 읽을 점 |
|---|---|---|
| Linux: 샌드박스가 `PATH` 앞의 다른 것 대신 **시스템의 `bwrap`·`socat`** 을 띄움 | **breaking** | 다른 바이너리를 가리키려면 `sandbox.bwrapPath`·`sandbox.socatPath` 인데 **둘 다 managed 스코프 전용**임. 즉 샌드박스가 쓰는 도구를 **사용자 설정으로는 못 바꾸게** 바뀐 것임 |
| macOS·Linux: **Claude Code 자신의 프로그램을 읽기 전용**으로 유지 | 변경 | 프로젝트가 Claude Code 나 Agent SDK 를 의존성으로 설치하면 `npm ci` 나 그 패키지 갱신을 **샌드박스 밖에서** 돌려야 함 |
| Linux: 숨긴 `~/.ssh`·`~/.aws`·`~/.okta` 로의 쓰기가 **조용히 사라지던 것**이 대부분 에러로 바뀜 | 수정 | 읽기 차단이 들어간 뒤 남아 있던 쓰기 쪽 구멍임. 조용한 유실이 에러로 바뀐 쪽이 당연히 나음 |
| 샌드박스에서 키에 `allowRead` 를 줬는데도 **Git over SSH 가 실패**하던 것 | 수정 | `~/.ssh` 나 그 안의 파일이 심링크일 때, 또는 `allowRead` 에 `~` 도 같이 적혀 있을 때 걸렸음 |
| macOS: 내장 `rg` 가 `~/Library/Containers` 와 `~/Library/Group Containers` 를 건너뜀 | 개선 | 홈 폴더 검색이 **"access data from other apps" 프롬프트**를 덜 띄우게 하려는 것임 |
| auto 모드가 **`PreToolUse`·`PermissionRequest` 훅이 실행하는 스크립트에 대한 Claude 의 편집**을 검사 대상에 넣음 | 변경 | 훅은 샌드박스 밖에서 도는 경로라, 훅이 실행하는 스크립트를 고치는 것이 곧 샌드박스 우회였음 |

마지막 줄이 첫 줄과 같은 모양임. **지금 당장 실행되는 것이 아니라 나중에 다른 맥락에서 실행될 파일**을 샌드박스가 쓰기 금지 대상으로 끌어오고 있음. `.git` 도, 훅이 돌리는 스크립트도, Claude Code 자신의 바이너리도 전부 그 범주임.

## 켤지 말지

**끄고 두는 쪽이 기본값대로임.** 문서 자신이 "약해진다"고 적은 키이고, 구멍의 크기가 "새 폴더에 `.git` 을 만들 수 있다"로 끝나지 않음. 저장소가 생기면 그 안의 `.git/hooks` 와 `.git/config` 가 생기고, 그 둘은 **샌드박스 밖에서 git 이 읽는 파일**임. 다만 새로 만든 저장소의 `.git` 하위가 보호 경로 취급을 그대로 받는지는 문서에 없고 **확인할 수 없었음**. 즉 키를 켠 뒤의 `.git/hooks` 쓰기 가능 여부를 추정해서 쓰면 안 됨.

켜야 한다면 조건이 둘임. 하나, `git clone` 이 **사람이 고른 URL 로만** 들어가는 구조일 것. 클론 대상 선택을 모델에게 맡기면 이 키는 "모델이 고른 저장소의 git 설정을 내 작업 디렉터리에 심을 수 있다"가 됨. 둘, [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md)의 두 설정과 같이 쓸 것. 울타리가 파일 툴 쪽에 따로 서 있어야 이 구멍이 셸 쪽으로 한정됨.

반대로 **이 키를 켜는 대신 할 수 있는 것**이 먼저임. 클론을 `sandbox.excludedCommands` 로 빼서 샌드박스 밖에서 돌리거나, 사람이 미리 클론해 두고 에이전트에게는 빌드만 시키는 쪽임. 둘 다 "샌드박스 전체를 약하게 만드는 대신 한 명령만 예외로 둔다"는 모양이라 범위가 좁음.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 같은 "경로 울타리" 계열. 그쪽은 파일 툴, 이쪽은 셸 명령. `.git/config` 가 울타리 안쪽에 있으면서도 보호 경로로 또 걸리는 이유가 이 문서 쪽에 있음 |
| [Claude Code 2.1.309의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md) | 그 문서가 센 13건에 **샌드박스된 Bash 가 매 명령 전에 셸 startup 파일을 샌드박스 밖에서 실행**하던 건이 있었음. 이번 릴리스의 훅 스크립트 검사와 바이너리 읽기 전용화가 같은 계열의 후속임 |
| [macOS Full Disk Access 통제 예고](./2026-10-02-macos-full-disk-access-controls.md) | `rg` 가 `~/Library/Containers` 를 건너뛰는 변경이 macOS 의 "다른 앱 데이터 접근" 프롬프트를 덜 띄우려는 것임. OS 권한 쪽 조임과 에이전트 쪽 회피가 만나는 자리 |
| [Claude Code mods](../agents/2026-10-04-claude-code-mods.md) | mod, 훅, 로컬 MCP 서버가 **전부 샌드박스 밖**이라는 레퍼런스의 목록이 그 문서의 권한 표와 같은 사실을 가리킴 |
| [에이전트 스케일의 소스 컨트롤](../infra/2026-10-13-scion-agent-scale-source-control.md) | 에이전트가 git 을 대량으로 돌리는 쪽의 그림. 이 문서는 그 반대편, 즉 **에이전트가 git 메타데이터를 건드리는 것 자체를 위험으로 보는** 쪽임 |

## 짚어야 할 것

- **샌드박스는 보안 경계가 아니라고 개요 문서가 못 박아 둠.** 원문 문장이 "Bash sandboxing isn't a security boundary" 이고, 우회 방법으로 **샌드박스 밖 재시도**를 직접 예로 듦. 이 문서의 모든 판단은 "실수를 잡는 층"이라는 전제 위에 있음
- **새 저장소를 왜 막았는지에 대한 설명은 설정 문서에 없음.** 위의 이유 서술은 레퍼런스의 `.git` 관련 절과 트러블슈팅의 격리 동작에서 **엮은 것**이고, 설정 문서는 "약해진다"까지만 적음. **두 단계 제한과 점 경로 제외의 근거도 적혀 있지 않고 확인할 수 없었음**
- **Linux·WSL2 에서 새 저장소가 어떻게 되는지 확인할 수 없었음.** 키 서술이 macOS 만 적고, Linux 쪽은 플레이스홀더와 격리 동작만 문서화돼 있음. Linux 에서는 원래 되는 것인지 다른 방식으로 막히는 것인지 문서로는 안 갈림
- **Claude Code 바이너리 읽기 전용화는 아직 릴리스 노트에만 있음.** 2026-12-14 기준 샌드박스 문서 넷 어디에도 이 동작이 없음. 설정 키도 없어 끌 수 있는지 알 수 없음
- **레퍼런스 페이지의 앵커 둘이 깨져 있음.** 설정 문서와 트러블슈팅이 `sandbox-reference#protected-paths` 와 `sandbox-reference#filesystem-isolation` 으로 링크하는데, 2026-12-14 기준 그 페이지의 제목 목록에 두 절이 없음. **"보호 경로"의 정의를 문서에서 찾지 못했음.** 그래서 이 문서도 보호 경로를 목록(`.git/config`, `.git/hooks`, `.claude`, `.mcp.json`, `.zshrc`, `.vscode`, `.idea`)으로만 적음
- 릴리스 노트 본문에 `npm ci` 를 샌드박스 밖에서 돌리라는 식의 지시문이 들어 있으나, 제품이 사용자에게 주는 안내이고 이 문서는 그것을 **사실로만** 옮겼음

## 유효기간

**2026-12-14 확인 기준이고 최신 릴리스가 v2.1.346** 임. 이 릴리스는 하루에 한두 개씩 나오므로 버전 번호는 읽는 시점에 이미 낡았다고 보는 게 맞음. 다시 볼 때 확인할 것 셋. **`allowNewRepositories` 가 Linux·WSL2 로 확대됐는지**, **레퍼런스에 보호 경로 절이 (앵커와 함께) 돌아왔는지**, 그리고 **Claude Code 바이너리 읽기 전용화가 문서에 적혔는지**. 셋 다 이 문서가 미해결로 남긴 항목임. 키의 현재 문언은 `gh api` 말고 [설정 레퍼런스](https://code.claude.com/docs/en/settings-reference)의 `sandbox.allowNewRepositories` 절을 직접 열어 대조할 것.
