---
title: Claude Code 2.1.340의 권한 변경 둘, 허용 규칙이 승인의 끝이 아님
source: https://github.com/anthropics/claude-code/releases/tag/v2.1.340
author: Anthropic
published: 2026-12-08
collected: 2026-12-09
tags: [agent-security, claude-code, permissions, mcp, human-in-the-loop, guardrail]
---

출처: [Claude Code v2.1.340 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) (2026-12-08) · [v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339) (2026-12-07) · [Choose a permission mode](https://code.claude.com/docs/en/permission-modes) · [npm 레지스트리 dist-tags](https://registry.npmjs.org/@anthropic-ai/claude-code) (문서와 dist-tag 는 **2026-12-09 14:42 UTC 확인**. 릴리스 날짜는 `gh api` 의 `published_at`(UTC) 기준임)

## 요약

**2.1.340 에 권한 모델을 건드리는 변경이 둘 들어왔음.** accept edits 모드가 **`mv` 를 매번 확인**하게 됐고, 확인할 사람이 없는 실행(headless·background·scheduled)은 `Bash(mv *)` 같은 허용 규칙이 없으면 그 자리에서 막힘. 그리고 auto 모드가 **규칙이 이미 허용한 브라우저·시뮬레이터 MCP 동작**도 안전 검사가 걸면 막게 됨.

둘을 묶으면 방향이 하나임. **허용 규칙은 상한이 아니라 후보임.** 규칙에 적어 뒀다는 사실이 그 동작이 실행된다는 보장을 더는 주지 않음.

다만 적용 시점을 조심해야 함. **2026-12-09 14:42 UTC 기준 npm dist-tag 가 stable `2.1.332`, latest `2.1.337`, next `2.1.340`** 이라 이 변경은 아직 기본 설치 채널에 없음. 그리고 같은 시점의 공식 권한 모드 문서는 accept edits 가 `mv` 를 자동 승인한다고 **그대로 적고 있어서**, 문서와 릴리스 노트가 갈려 있음.

## 2.1.340 이 바꾼 것

릴리스 노트는 평평한 목록이고 아래 분류는 이 문서가 한 것임.

| 변경 | 걸리는 자리 |
|---|---|
| accept edits 모드가 `mv` 를 확인함 | 무인 실행이 멈춤. `Bash(mv *)` 같은 허용 규칙이 필요해짐 |
| auto 모드가 브라우저·시뮬레이터 MCP 동작을 막음 | 규칙으로 깔아 둔 UI 자동화가 판정에 따라 간헐적으로 멈춤 |
| computer use 가 macOS 15 이상에서 백그라운드로 돎 | Mac 을 계속 쓸 수 있게 됨. 되돌리는 스위치가 `/config` 에 있음 |
| hook 이 고친 입력을 auto 모드가 거부하던 회귀 수정 | tool input 을 hook 으로 고치는 구성이 정상화됨 |

## `mv` 가 확인 대상이 된 것

릴리스 노트 문구임.

> "Changed accept edits mode to ask before every `mv`; headless, background and scheduled runs in that mode now need an allow rule such as `Bash(mv *)`"

accept edits 는 원래 파일시스템 명령 몇 개를 자동 승인하는 모드임. 권한 모드 문서가 적는 목록은 `mkdir`, `touch`, `rm`, `rmdir`, `mv`, `cp`, `sed` 이고, 자동 승인은 작업 디렉터리나 `additionalDirectories` 안 경로에만 적용됨. 이번에 그 목록에서 **`mv` 하나만 빠진 것**임.

왜 `mv` 인지는 짐작이 되지만 릴리스 노트가 이유를 적지 않음. accept edits 의 전제는 "편집은 diff 로 보이고 되돌릴 수 있다" 인데, `mv` 는 목적지에 파일이 있으면 그것을 **덮어써서 없앰.** 되돌릴 수 있는 변경만 자동 승인한다는 전제를 `mv` 가 지키지 않음. 다만 이것은 이 문서의 해석이고, 공식 설명은 **확인할 수 없었음.**

실무에서 터지는 자리는 무인 실행임. 확인할 사람이 없으니 질문이 거부로 떨어지고, accept edits 로 도는 CI 잡이나 예약 실행은 `mv` 에서 멈춤. 고치는 방법은 노트가 알려주는 대로 허용 규칙을 넣는 것인데, **`Bash(mv *)` 를 넣는 것은 방금 생긴 확인을 통째로 끄는 선택임.** 규칙이 명령 문자열 접두 매칭이라 목적지를 규칙으로 좁힐 수단이 마땅치 않고, 결국 [2.1.309 의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md)이 "셸 문자열을 읽어 판정하는 층은 번번이 진다" 로 정리한 그 층에 기대게 됨.

그래서 선택지는 둘 중 하나로 좁음.

1. 무인 잡에서 `mv` 를 쓰지 않음. 복사 후 삭제로 쪼개면 각각이 다른 규칙 아래로 감
2. `Bash(mv *)` 를 넣되, 그 잡의 작업 디렉터리를 [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md)의 울타리로 먼저 좁힘. 규칙 층이 져도 경로 층이 남음

## 허용 규칙이 통과시켜도 막히는 것

> "Changed auto mode to block browser and simulator actions from MCP servers, such as Playwright clicks, when its safety check flags them, even if a rule allows them"

auto 모드가 허용 규칙을 깎는 동작 자체는 새것이 아님. 권한 모드 문서가 auto 모드에서 **임의 코드 실행을 주는 넓은 규칙**(`Bash(*)`, `PowerShell(*)`, `Agent` 규칙)이 떨어져 나간다고 이미 적어 뒀고, 좁은 규칙(`Bash(npm test)`)은 유지된다고 적음. 그건 **규칙의 범위를 보고 미리 걸러내는 것**임.

이번 변경은 층이 다름. 좁은 규칙이 정확히 매칭돼도 **동작 하나하나를 분류기가 다시 보고** 걸면 막음. 즉 규칙 평가가 끝난 뒤에 거부가 한 번 더 붙는 구조임.

iOS·앱 개발자에게 이게 걸리는 자리는 분명함. **시뮬레이터 조작을 MCP 로 붙여 에이전트에게 UI 를 눌러 보게 하는 구성.** 탭과 스와이프를 허용 규칙으로 깔아 뒀더라도 이제는 판정에 따라 막힘. 그리고 분류기가 무엇을 보는지 문서가 이렇게 적음.

> "It looks for actions that go beyond your request, target unrecognized infrastructure, or follow hostile content Claude read."

세 번째가 UI 자동화와 정면으로 만남. **시뮬레이터 화면에서 읽은 텍스트가 다음 동작을 결정하는 구조가 바로 "읽은 내용을 따라가는" 모양임.** 화면에 뜬 문자열이 앱이 만든 것인지 서버가 내려준 것인지 분류기가 구분할 근거가 없으니, 테스트 픽스처에 든 문장 하나가 판정을 바꿀 수 있음. 막히는 쪽이 안전하지만, 겉으로는 **같은 스크립트가 어제는 돌고 오늘은 멈추는 것**으로 보임.

판단은 이렇게 갈림. 에이전트가 화면을 보고 다음 동작을 정해야 하는 탐색적 작업은 auto 모드에 맡길 만하고, **결과가 결정론적이어야 하는 회귀 자동화는 auto 모드 전제로 짜면 안 됨.** 후자는 애초에 분류기의 판단이 필요한 작업이 아님.

⚠️ 노트가 범위를 **auto 모드로만** 적었음. 다른 권한 모드에서 같은 MCP 동작이 어떻게 처리되는지는 이 노트로 **확인할 수 없었음.**

## 문서와 릴리스 노트가 갈려 있음

2026-12-09 확인 기준으로 권한 모드 문서는 accept edits 의 자동 승인 목록에 `mv` 를 그대로 두고 있음.

> "In addition to file edits, `acceptEdits` mode auto-approves common filesystem Bash commands: `mkdir`, `touch`, `rm`, `rmdir`, `mv`, `cp`, and `sed`."

설명은 채널로 됨. 2.1.340 은 `next` 에만 올라가 있고 `latest` 는 `2.1.337`, `stable` 은 `2.1.332` 임. 문서가 기본 채널을 서술한다면 두 문장은 각각 맞는 말임.

문제는 **문서가 그 범위를 밝히지 않는다는 것**임. 같은 페이지가 다른 항목에서는 `claude -p` 의 시작 모드를 "In Claude Code v2.1.302 or later" 로 버전을 달아 적음. 즉 버전을 달 수 있는 페이지인데 이 항목에는 달려 있지 않음. 그러므로 권한 동작을 문서로 확인할 때는 **`claude --version` 과 설치 채널을 먼저 확인하고**, 문서 문언과 릴리스 노트가 갈리면 **자기가 깔아 둔 버전의 릴리스 노트가 이김.**

## 같이 들어온 computer use 변경

> "Changed computer use on macOS 15 or later to work in the background, so you can keep using your Mac; to go back, change "How Claude uses the apps you allow" in `/config`"

Mac 을 에이전트에게 내주지 않고도 computer use 를 쓸 수 있게 된 것임. 같은 주의 2.1.339 가 computer use 요건을 **macOS 14 이상**으로 올리고 데스크톱 앱의 거부 앱 목록을 따르게 했음. 배경 실행과 거부 목록이 같이 들어온 셈이고, 순서가 맞음. 사람이 화면을 보고 있지 않은 동안 도는 기능이면 **무엇을 못 만지는지가 먼저 정의돼야 함.**

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 그쪽은 모드 **위에** 얹히는 경로 울타리고, 이번 둘은 모드 **안에서** 허용을 깎음. 규칙 층이 져도 남는 것이 경로 층이라는 결론은 그대로 쓰임 |
| [Claude Code 2.1.309의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md) | `Bash(mv *)` 가 기대는 것이 바로 그 문서가 "번번이 진다" 고 적은 셸 문자열 검사 층임 |
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](./2026-08-05-agent-approval-miss-rates.md) | 확인을 늘리는 쪽과 위험한 경로를 승인 대상에서 빼는 쪽의 비용 비교. `mv` 확인 추가는 전자고, 무인 실행에서는 전자가 작동하지 않음 |
| [Anthropic 의도하지 않은 모델 행동 보고서](./2026-10-09-unintended-model-actions.md) | 툴 하나에 건 제한을 집합으로 봐야 한다는 결론. 분류기가 규칙 뒤에 한 번 더 붙는 구조가 그 처방의 제품판으로 읽힘 |

## 짚어야 할 것

- **릴리스 노트가 `mv` 를 자동 승인에서 뺀 이유를 적지 않음.** 덮어쓰기 때문이라는 위 서술은 이 문서의 해석이고 공식 설명은 확인할 수 없었음
- **분류기의 판정 기준과 임계값은 공개돼 있지 않음.** 어떤 클릭이 걸리는지 미리 알 방법이 없고, 그래서 "간헐적으로 멈춘다" 는 서술이 운영상 가장 정확한 기대치임
- **MCP 동작 차단의 범위가 auto 모드로만 적혀 있음.** 다른 모드에 같은 차단이 걸리는지는 확인할 수 없었음
- **dist-tag 는 시점 값임.** `next` 에 있는 것이 며칠 뒤 `latest` 로 올라오면 "기본 채널에 없음" 이라는 위 서술은 사라짐. 판단의 근거로 쓸 때 날짜를 같이 봐야 함
- **릴리스 노트와 문서만 읽었고 각 변경을 실제로 돌려 재현하지는 않았음.** 특히 무인 실행이 거부로 떨어지는 모양(종료 코드, 메시지)은 확인하지 않음
- **CHANGELOG 에는 날짜가 없음.** 2.1.339 와 2.1.340 의 날짜는 `gh api` 의 `published_at` 과 npm 레지스트리의 publish 시각에서 받은 것임

## 유효기간

**2026-12-09 14:42 UTC 확인 기준이고 2.1.340 은 `next` 채널임.** 다시 볼 때 확인할 것 셋. **2.1.340 이 `latest` 와 `stable` 로 올라왔는지**, **권한 모드 문서의 accept edits 자동 승인 목록에서 `mv` 가 빠졌는지**, 그리고 **auto 모드 안전 검사의 서버 측 교체가 끝났는지**. 셋째는 2.1.339 가 종료 예고 경고를 추가한 항목이고, 교체가 끝나면 규칙 뒤에 붙는 거부가 어디서 판정되는지가 달라짐. dist-tag 는 표를 고치지 말고 `npm view @anthropic-ai/claude-code dist-tags` 로 다시 받을 것.
