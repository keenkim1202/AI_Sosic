---
title: Bash 허용 규칙이 xargs 를 더 이상 덮지 않음, 닫는 쪽으로 움직인 브레이킹 체인지의 비용이 무인 실행에 떨어짐
source: https://code.claude.com/docs/en/release-notes
author: Anthropic
published: 2026-12-14
collected: 2027-01-01
tags: [agent-security, claude-code, permissions, coding-agent, human-in-the-loop, migration]
---

출처: [Claude Code 릴리스 노트](https://code.claude.com/docs/en/release-notes) (2.1.347 항목, 2026-12-14) · [CHANGELOG.md 원본](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (2027-01-01 에 raw 로 받아 대조. 그 시점 최신 항목은 **2.1.358**, 2026-12-24) · [Permissions](https://code.claude.com/docs/en/permissions) · [Agent SDK Permissions](https://code.claude.com/docs/en/agent-sdk/permissions) · [Permission modes](https://code.claude.com/docs/en/permission-modes) (문서 셋 다 2027-01-01 확인)

## 요약

**2.1.347(2026-12-14)에 Bash 권한 관련 브레이킹 체인지가 셋 들어 있고, 셋 다 방향이 같음. 허용하는 범위를 좁힘.** `Bash(rm *)`, `Bash(sed *)` 같은 허용 규칙이 **`xargs` 가 그 명령을 실행할 때는 더 이상 적용되지 않고**, Agent SDK 앱과 Claude Code GitHub Actions 에서는 **읽기 전용 Bash 명령에 `$` 나 대괄호 같은 셸 문법이 들어 있으면** 앱의 승인이나 `Bash` 허용 규칙이 필요해짐. 여기에 홈 디렉터리·디스크 전체·최상위 시스템 디렉터리를 지우는 `rm` 을 **스크립트 안에서도** 거부하는 검사가 추가됨.

이 저장소가 [2.1.309 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md)에서 정리한 것은 **거부 규칙이 셸 문법에 번번이 졌다**는 쪽이었음. 이번 릴리스는 반대쪽임. **막는 쪽이 아니라 허용하는 쪽이 좁아지면 비용은 사고가 아니라 중단으로 나타남.** `claude -p` 와 `dontAsk` 모드에서는 프롬프트를 띄울 사람이 없으므로 덮이지 않게 된 호출이 **그냥 거부**됨. 실제로 그 비용이 바로 다음 날 릴리스부터 보정되기 시작해서, **2.1.348 부터 2.1.354 까지 닷새 동안 같은 자리를 되돌리거나 고치는 항목이 넷** 붙음.

그리고 **문서가 아직 안 따라왔음.** Permissions 문서의 `xargs` 서술은 2027-01-01 기준으로도 `grep` 예시 하나뿐이고 어느 명령이 빠졌는지 적지 않음. Agent SDK 문서의 표는 읽기 전용 셸 명령이 **"콜백에 도달하지 않고 실행된다"** 고 그대로 적어 둠. 즉 이 브레이킹 체인지 둘의 1차 서술은 **릴리스 노트에만** 있음.

## 2.1.347 이 좁힌 것

릴리스 노트가 `Changed (breaking)` 로 표시한 항목 중 Bash 권한에 걸리는 것만 추린 것임. 분류는 이 문서가 한 것이고 노트는 평평한 목록으로 적음.

| 좁아진 것 | 노트 문언의 내용 | 덮이지 않게 된 호출의 결말 |
|---|---|---|
| `xargs` 경유 | `Bash(rm *)`, `Bash(sed *)` 같은 허용 규칙이 `xargs` 가 그 명령을 실행할 때 적용되지 않음 | 프롬프트, `claude -p` 에서는 거부 |
| SDK·GitHub Actions 의 읽기 전용 | 읽기 전용 Bash 명령에 `$` 나 대괄호 같은 셸 문법이 있으면 앱의 승인이나 `Bash` 허용 규칙이 필요 | 앱 쪽 승인 경로로 넘어감 |
| 위험한 `rm` | 홈 디렉터리·디스크 전체·최상위 시스템 디렉터리를 지우는 `rm` 을 **스크립트 안에서도** 거부 | 거부. 단 **셀프호스트 러너와 임시 설정 디렉터리에서는 검사 자체가 안 돎** |

`rm` 검사 쪽은 같은 릴리스에 부작용이 한 줄 더 붙어 있음. **새 `rm` 검사를 위해 Claude 의 `PATH` 가 바뀌었고**, Bazel 8 이하가 사람과 에이전트가 번갈아 빌드하는 환경에서 재빌드를 일으키므로 `--action_env=PATH=<your PATH>` 와 `--host_action_env=PATH=<your PATH>` 를 설정에 넣으라고 노트가 안내함. 권한 검사 하나가 **빌드 캐시 적중률로 샌 것**이고, 이런 종류는 릴리스 노트를 읽지 않으면 원인을 에이전트에서 찾게 되는 자리임.

## 왜 하필 xargs 인가

Permissions 문서가 적는 규칙 매칭 모델을 알면 이 항목의 위치가 보임. Claude Code 는 규칙을 맞춰 보기 전에 **정해진 래퍼 집합을 벗겨 냄.**

> "Before matching Bash rules, Claude Code strips a fixed set of wrappers, so a rule like `Bash(npm test *)` also matches `timeout 30 npm test`. The stripped wrappers are `timeout`, `time`, `nice`, `nohup`, and `stdbuf`, plus the shell builtins `command` and `builtin`, and zsh's `noglob`."

`xargs` 는 그 목록에 **조건부로** 들어 있음. 문서 문언은 이것뿐임.

> "**`xargs` with no flags**: an allow rule such as `Bash(grep *)` matches `xargs grep pattern`, but not `xargs -n1 grep pattern`."

래퍼 벗기기는 편의 기능이지 안전 장치가 아님. 벗겨 낸 뒤의 명령에 규칙을 맞추므로, **래퍼가 인자를 명령으로 실행하는 도구라면 벗기는 순간 그 도구를 통과하는 모든 것이 규칙 하나로 덮임.** 같은 문서가 개발 환경 러너를 안 벗기는 이유로 정확히 그것을 듦.

> "Claude Code doesn't strip development environment runners such as `direnv exec`, `devbox run`, `mise exec`, `npx`, and `docker exec`. Because these tools execute their arguments as a command, a rule like `Bash(devbox run *)` matches whatever comes after `run`, including `devbox run rm -rf .`."

`xargs` 는 인자를 명령으로 실행한다는 점에서 `devbox run` 과 같은 부류인데 벗기는 쪽에 있었음. **2.1.347 은 그 범주 오류를 전부 되돌리지 않고 명령 단위로 잘랐음.** 노트가 이름을 댄 것이 `rm` 과 `sed` 이고, 문서가 여전히 남겨 둔 예시가 `grep` 임. 읽기 전용 쪽은 덮이고 쓰기·치환 가능한 쪽은 안 덮이는 선으로 보이는데, **제외 목록이 어디까지인지는 릴리스 노트에도 문서에도 없어 확인할 수 없었음.**

## 문서는 아직 예전 서술 그대로임

2027-01-01 기준으로 대조한 것임. 두 항목 다 **릴리스 노트 바깥에 서술이 없음.**

- **Permissions 문서의 `xargs` 항목**: 위 인용이 전부이고 `rm`·`sed` 가 빠졌다는 서술이 없음. 같은 페이지의 `#### What a Bash rule doesn't match` 표는 `Bash(rm *)` 가 `/bin/rm -rf build/` 와 `bash -c 'rm -rf build/'` 를 막지 못한다는 것까지 적어 두고도 `xargs rm` 행은 없음
- **Agent SDK Permissions 문서의 표**: `A read-only shell command, such as 'ls'` 행이 리뷰 켜짐·꺼짐 양쪽에서 `Runs without reaching your callback` 로 적혀 있음. 셸 문법이 섞인 읽기 전용 명령이 이제 `canUseTool` 로 간다는 예외가 붙어 있지 않음
- **`rm` 검사의 예외**: Permission modes 문서의 `## Critical paths` 절은 파일시스템 루트·홈 디렉터리·작업 디렉터리를 보호한다고 적고 버전 요구사항도 적는데, 노트가 말한 **셀프호스트 러너와 임시 설정 디렉터리 제외**는 그 문서에 없음. 2.1.347 이 추가한 검사가 critical path 검사의 새 층인지 같은 검사의 확장인지도 **확인할 수 없었음**

`canUseTool` 콜백을 쓰는 SDK 앱을 돌리고 있으면 이 차이가 코드로 드러남. 콜백에 오지 않을 것으로 보고 짠 분기가 **어느 날부터 읽기 전용 명령에도 호출됨.** 문서만 읽고 있었으면 변경 사실 자체를 모름.

## 닷새 동안 같은 자리를 네 번 고침

2.1.347 이후 릴리스에서 Bash 권한 판정에 붙은 항목임. 날짜는 릴리스 노트 기준임.

| 버전 | 날짜 | 내용 |
|---|---|---|
| 2.1.348 | 2026-12-15 | `claude -p` 와 `dontAsk` 모드에서, 규칙이 프로그램은 허용하는데 `xargs` 경유는 아닐 때 **포기하지 않고 프로그램을 직접 실행**하게 함 |
| 2.1.349 | 2026-12-16 | 2.1.347 회귀 둘. 10,000자 넘는 Bash 명령이 커밋 메시지 같은 **따옴표 heredoc 안에 `deny`·`ask` 규칙의 명령 이름이 들어 있다는 이유로** 차단되거나 프롬프트가 뜨던 것, 그리고 macOS 에서 **홈 디렉터리의 프로그램 실행을 막는 관리 Mac** 에 `rm` 권한 대화상자가 반복해 뜨던 것 |
| 2.1.354 | 2026-12-21 | Bedrock·Vertex·Foundry·게이트웨이에서 불필요한 Bash 프롬프트 수정. `Read` deny 규칙이 있을 때의 `cd` 뒤 허용된 읽기, 그리고 **텍스트일 뿐인 `$$(`** |
| 2.1.358 | 2026-12-24 | Windows: auto 모드가 Git Bash 의 `rm` 중 **대상이 적혀 있지 않은 것**(`cd out && rm -rf *` 같은 것)을 묻거나 거부하는 대신 검사하게 함 |

**2.1.348 항목이 이 릴리스에서 가장 읽을 값어치가 있음.** 수정의 내용이 규칙 해석을 되돌린 것이 아니라 **모델의 행동을 바꾼 것**임. 규칙이 `grep` 은 허용하는데 `xargs grep` 은 아니게 됐으니, 에이전트가 `xargs` 를 빼고 프로그램을 직접 돌리도록 만든 것. 권한 층의 브레이킹 체인지를 **프롬프트 층에서 흡수**한 것이고, 그래서 무인 실행에서 겉으로는 아무 일도 안 일어난 것처럼 보임. 실제로는 에이전트가 쓰는 명령 모양이 달라졌고, 그 변화는 허용 규칙 로그에도 거부 로그에도 안 남음.

2.1.349 의 heredoc 항목은 성격이 다름. **커밋 메시지에 `rm` 이라고 쓰면 `rm` 을 거부하던 것**이고, 문자열 검사로 권한을 정하는 층의 전형적인 오탐임. 같은 페이지가 "Commands longer than 10,000 characters always prompt because they exceed what the analysis parses" 라고 적어 둔 구간에서 난 것이라, 길이 한도가 낮은 쪽으로 틀리면 이런 모양이 됨.

## 무인 실행에 비용이 떨어지는 구조

이 변경이 대화형 터미널에서는 프롬프트 한 번으로 끝남. 문제는 사람이 없는 실행임.

- **`claude -p`**: 노트 문언이 `they now ask, or are refused in claude -p` 임. 같은 규칙 파일로 돌던 CI 단계가 **거부로 끝남**
- **`dontAsk` 모드**: Permissions 문서가 "Auto-denies every call that would otherwise prompt" 로 적는 모드임. 같은 결말
- **GitHub Actions**: 브레이킹 체인지 둘 중 하나가 아예 GitHub Actions 를 명시함. 읽기 전용이라 규칙을 안 적어 뒀던 명령에 `$` 가 들어 있으면 거기서 멈춤

그래서 이번 릴리스에 대한 실무 결론은 버전 고정이 아니라 **규칙 파일을 읽는 쪽**임. `xargs` 를 파이프라인에 쓰는 자리가 있으면 그 규칙이 덮던 범위가 줄었고, `-p` 로 도는 단계라면 덮이지 않게 된 호출은 프롬프트가 아니라 실패로 나타남. 덮는 범위를 되살리려면 규칙을 `xargs` 를 포함한 형태로 다시 쓰는 수밖에 없는데, 그러면 `devbox run` 과 같은 문제로 돌아감. **`Bash(xargs *)` 는 `xargs` 뒤에 오는 아무 명령이나 덮음.**

판정을 문자열에서 떼어 놓는 쪽이 이 반복에서 벗어나는 유일한 방향이고, Permissions 문서 자신이 그렇게 적음.

> "For filesystem and network enforcement that doesn't depend on the command text, use sandboxing. To inspect the full command text with your own logic before it runs, use a PreToolUse hook."

## iOS 쪽에서 걸리는 자리

Xcode 작업은 `xargs` 를 쓸 일이 실제로 많음. `find` 로 받은 경로를 `xargs` 에 넘겨 `plutil`, `sed`, `xcrun`, `actool` 로 돌리는 스크립트가 흔하고, 파생 산출물 정리도 `find ... | xargs rm -rf` 꼴이 많음. 노트가 이름을 댄 두 명령이 **`rm` 과 `sed`** 라는 점이 그래서 하필 아픈 자리임. 문자열 치환으로 버전 번호나 번들 ID 를 고치는 단계와 DerivedData 를 비우는 단계가 둘 다 여기 걸림.

PR 검증을 `claude -p` 로 돌려 두고 있으면 2.1.347 이후의 실패 모양이 이렇게 보임. **에이전트가 "권한이 없다"고 보고하지 않고 단계가 그냥 실패하거나, 2.1.348 이후로는 `xargs` 없이 같은 일을 다시 시도함.** 후자는 파일 수가 많을 때 인자 길이 한도에 걸릴 수 있고, 그 실패는 권한과 아무 관계없는 모양으로 나옴.

그리고 `rm` 검사의 예외 한 줄이 여기서 뒤집힘. **셀프호스트 러너에서는 그 검사가 안 돎.** macOS 빌드를 자기 Mac 러너에서 돌리는 팀이 적지 않고, 그 환경은 보통 권한 모드도 느슨하게 둠. 즉 홈 디렉터리 삭제를 막는 층이 **개발자 노트북에는 있고 빌드 머신에는 없음.** 방향이 반대로 서 있는 것이고, 거기서 막는 역할은 [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md)이 정리한 경로 울타리나 샌드박스가 맡아야 함.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude Code 2.1.309의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md) | 같은 층의 반대 방향. 그쪽은 거부 규칙이 셸 문법에 뚫린 13건, 이쪽은 허용 규칙이 좁아져 막히는 쪽이 깨진 3건. 같은 파서가 양쪽으로 틀림 |
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 문자열 검사 대신 경로 울타리로 가는 쪽. `xargs` 경유든 아니든 적용되므로 이번 변경의 반복에서 벗어나는 방향임 |
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](./2026-08-05-agent-approval-miss-rates.md) | fail closed 의 착지점이 프롬프트라는 것의 비용. 대화형에서는 이번 변경이 프롬프트 한 번으로 흡수되는데 그 프롬프트의 판정률이 저것임 |
| [Claude를 제품마다 어떻게 격리하는가](./2026-05-25-containing-claude-across-products.md) | 승인 프롬프트를 샌드박스로 바꾸는 패턴. 이번 건도 같은 결론으로 수렴함 |
| [Claude Code Mods](../agents/2026-10-04-claude-code-mods.md) | 설치한 mod 가 규칙이 거부한 호출을 승인할 수 있음. 허용 범위를 좁혀도 그 위에 다른 승인 경로가 있다는 쪽 |

## 짚어야 할 것

- **이 브레이킹 체인지 둘의 1차 서술이 릴리스 노트에만 있음.** Permissions 문서와 Agent SDK Permissions 문서는 2027-01-01 기준으로 변경 전 서술을 그대로 두고 있음. 문서를 기준선으로 쓰는 설정 검토는 이 항목을 놓침
- **`xargs` 벗기기에서 제외된 명령 목록을 확인할 수 없었음.** 노트가 이름을 댄 것은 `rm` 과 `sed` 둘이고 문서에 남은 예시는 `grep` 임. "쓰기 가능한 명령만 제외"라는 읽기는 이 문서의 추측이고 1차 출처에 근거가 없음
- **2.1.347 이 추가한 `rm` 검사와 기존 critical path 검사의 관계를 확인할 수 없었음.** 노트는 새 검사라고 적고 문서의 `## Critical paths` 절은 예전부터 홈 디렉터리를 포함함. 노트가 말한 셀프호스트 러너·임시 설정 디렉터리 제외는 문서 어디에도 없음
- **2.1.348 의 보정은 권한이 아니라 행동을 바꾼 것임.** 에이전트가 `xargs` 를 빼고 프로그램을 직접 돌리게 되므로 거부 로그에 아무것도 안 남고, 인자 길이 한도 같은 무관해 보이는 실패로 옮겨 갈 수 있음. 이 연결은 노트 문언에서 유추한 것이지 측정된 것이 아님
- **대조한 릴리스 범위는 2.1.347 부터 2.1.358 까지임.** 2027-01-01 에 받은 CHANGELOG 의 최신 항목이 2.1.358(2026-12-24)이고, 그 뒤 릴리스는 없었음. 2.1.346 이전에서 같은 계열의 변경이 더 있었는지는 대조하지 않았음
- 릴리스 노트와 문서 본문에 들어 있는 설정 예시·명령문은 **데이터로만 읽었음.** 따르라는 지시로 해석한 곳은 없고, 원문이 이 문서에 무엇을 쓰라고 지시하는 문장은 없었음

## 유효기간

**2027-01-01 확인 기준, Claude Code 2.1.358 시점임.** 다시 볼 때 확인할 것 셋. **Permissions 문서의 `xargs` 항목에 제외 명령이 적혔는지**, **Agent SDK Permissions 문서의 읽기 전용 행에 셸 문법 예외가 붙었는지**, 그리고 **2.1.348 의 "프로그램을 직접 실행" 보정이 유지되는지 아니면 규칙 해석 쪽으로 되돌아갔는지**. 셋 다 이 문서가 미해결로 남긴 항목임. 버전 목록은 갱신하지 말고 `curl -sL https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md` 로 다시 받아 `xargs` 와 `allow rule` 로 훑는 편이 나음.
