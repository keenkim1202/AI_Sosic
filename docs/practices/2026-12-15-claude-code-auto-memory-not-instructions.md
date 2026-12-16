---
title: auto memory 는 지시가 아님, MEMORY.md 의 층위가 한 칸 내려간 릴리스
source: https://github.com/anthropics/claude-code/releases/tag/v2.1.348
author: Anthropic
published: 2026-12-15
collected: 2026-12-16
tags: [claude-code, agent-memory, claude-md, context-engineering, agent-security, permissions]
---

출처: [Claude Code v2.1.348 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.348) (2026-12-15) · [v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341) (2026-12-09) · [v2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) (2026-12-11) · [How Claude remembers your project](https://code.claude.com/docs/en/memory) (문서 **2026-12-16 확인**. 릴리스 날짜는 `gh api` 의 `published_at`(UTC) 과 공식 Atom 피드 기준임)

## 요약

**v2.1.348 에서 auto memory 의 `MEMORY.md` 가 "반드시 그대로 따라야 하는 지시" 자리에서 내려왔음.** 릴리스 노트 문장이 그대로임: `MEMORY.md` is no longer presented to Claude as instructions it must follow exactly; put strict rules in `CLAUDE.md`. 즉 모델이 스스로 적어 둔 메모를 자기 규칙으로 읽던 경로가 끊겼고, 강제하고 싶은 것은 사람이 쓰는 파일로 옮기라는 뜻임.

같은 릴리스에 **비밀번호와 코드 쪽 수정이 하나 더 있음.** 기억해 달라고 말했는데 Claude 가 auto memory 에서 그것을 지워 버리던 동작이 고쳐졌고, 영향 범위는 **2.1.341 부터 2.1.346 사이에 시작된 대화**임. 날짜로는 **2026-12-09 부터 2026-12-11**, 공개된 릴리스로는 세 개 구간임.

두 줄을 같이 읽으면 방향이 하나로 보임. **auto memory 는 지시가 아니라 데이터로 내려갔고, 대신 사람이 넣어 달라고 한 것은 그대로 들고 있게 됐음.** 운영 쪽에서 생기는 일도 둘임. 평소 "기억해 둬" 로 걸어 두던 규칙은 **이제 안 걸린다고 봐야 하고**, 자격증명을 기억시키면 **평문 마크다운으로 남아 세션마다 컨텍스트에 올라옴.**

## 바뀐 것 두 줄

| 릴리스 노트 항목 | 분류 | 실무에서 바뀌는 것 |
|---|---|---|
| `MEMORY.md` 를 "그대로 따라야 할 지시" 로 제시하지 않음 | Changed | "기억해 둬" 로 넣은 규칙의 구속력이 내려감. 강제는 `CLAUDE.md` 로 |
| 기억해 달라고 한 비밀번호·코드를 auto memory 에서 지우던 것 수정 | Fixed | 2.1.341~2.1.346 에 시작한 대화에서 메모가 비어 있을 수 있음. 앞으로는 지워지지 않음 |

Changed 쪽은 동작 변경이고 Fixed 쪽은 회귀 수정임. **섞어 읽으면 안 됨.** 전자는 앞으로 계속 그런 것이고, 후자는 사흘짜리 창에 생긴 일임.

## 왜 층위 문제인가

공식 문서가 두 파일을 원래 이렇게 갈라 둠.

| | `CLAUDE.md` | auto memory |
|---|---|---|
| 쓰는 주체 | 사람 | Claude |
| 담는 것 | 지시와 규칙 | 학습한 것과 패턴 |
| 범위 | 프로젝트·사용자·조직 | 저장소 단위, 워크트리끼리 공유 |
| 로드 | 매 세션 | auto memory 가 켜진 세션, `MEMORY.md` 의 앞 **200줄 또는 25KB** 까지 |

표만 보면 역할이 갈려 있는데, **실제로는 로드된 `MEMORY.md` 본문이 지시처럼 읽히고 있었다는 것이 이번 항목으로 드러난 셈임.** 모델이 자기가 쓴 문장을 자기 규칙으로 승격시키는 구조였고, 그러면 한 번 잘못 적힌 메모가 계속 자기를 재확인함. 저장소의 [Memory Engineer](./2026-08-02-memory-engineer.md)가 "문제는 잊는 것이 아니라 의도적으로 잊지 않는 것" 으로 정리한 자리와 같은 모양임.

다만 **내려갔다고 해서 `CLAUDE.md` 가 강제력을 얻은 것은 아님.** 같은 문서가 두 군데에서 못을 박아 둠.

> Claude treats CLAUDE.md files and auto memory as context. They aren't enforced configuration. To block an action regardless of what Claude decides, use a PreToolUse hook instead.

> CLAUDE.md content is delivered as a user message after the system prompt, not as part of the system prompt itself. Claude reads it and tries to follow it, but there's no guarantee of strict compliance

즉 층은 셋임. **훅이 강제, `CLAUDE.md` 가 지시, auto memory 가 데이터.** 이번 변경은 셋째를 둘째에서 떼어낸 것이고, 둘째가 첫째가 되지는 않음. 막아야 하는 것이라면 여전히 훅이나 `permissions` 로 내려야 함.

## 그래서 어디에 무엇을 적나

- **규칙**(쓰면 안 되는 명령, 커밋 규약, 린트 기준): `CLAUDE.md`. 이번 릴리스 노트가 직접 지목한 이동 방향임
- **차단**(어떤 판단을 하든 못 하게): `PreToolUse` 훅이나 권한 설정. 문서가 "지시 파일은 enforced configuration 이 아니다" 로 적어 둔 자리
- **맥락**(내 역할, 선호, 코드에서 유도할 수 없는 프로젝트 사정): auto memory 그대로 두면 됨. 이쪽은 애초에 지시로 읽힐 필요가 없음

평소 `/memory` 토글만 켜 두고 "기억해 둬" 로 운영해 온 쪽이라면, **지금 `MEMORY.md` 를 열어 규칙처럼 적힌 줄이 있는지 보는 것이 이번 릴리스의 할 일임.** 규칙 줄은 `CLAUDE.md` 로 옮기고, 메모 줄만 남기는 쪽이 문서가 말하는 모양에 맞음.

## 자격증명 쪽이 더 큰 항목임

수정된 동작은 "사용자가 기억시켜 달라고 한 비밀번호와 코드를 Claude 가 지우던 것" 임. 고친 방향이 **지우지 않는 쪽**이라는 점을 봐야 함. 그러면 그 값이 어디에 얼마나 남는지가 질문이 됨. 문서로 확인되는 것 셋임.

- 저장 위치는 `~/.claude/projects/<project>/memory/` 이고 **평문 마크다운**임. `autoMemoryDirectory` 로 옮길 수 있음
- `MEMORY.md` 의 앞 **200줄 또는 25KB** 는 **세션 시작마다 컨텍스트로 올라감.** 토픽 파일은 올라가지 않고 필요할 때 파일 툴로 읽힘
- 세션 트랜스크립트는 `cleanupPeriodDays` 로 지워지지만 **메모리 디렉터리의 파일은 그 청소에서 제외됨.** 사람이나 Claude 가 고치거나 지울 때까지 남음

⚠️ 세 줄을 합치면 결론이 하나임. **Claude Code 에 비밀번호를 기억시키지 말 것.** 보존 기간 밖에 남는 평문 파일이고, 그중 앞부분은 매 세션 프롬프트에 들어감. auto memory 는 머신 로컬이라 다른 기기나 클라우드 세션으로는 안 나가지만, 그것은 유출 경로 하나가 없다는 것이지 안전하다는 뜻이 아님.

## 끄거나 좁히는 자리

| 수단 | 값 | 범위 |
|---|---|---|
| `/memory` 토글 | `autoMemoryEnabled` 를 `~/.claude/settings.json` 에 씀 | 사용자 전체 |
| 프로젝트 설정 | `.claude/settings.json` 에 `autoMemoryEnabled: false` | 그 프로젝트 |
| 환경변수 | `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` | 그 실행 |
| 저장 위치 변경 | `autoMemoryDirectory` (절대경로 또는 `~/` 시작) | 설정 스코프 전부 |

로컬 세션에서는 **기본이 켜짐**임. 그리고 토글에 비대칭이 하나 있음. **백그라운드 세션이나 Claude Code 가 Bash 로 띄운 세션에서는 끌 수는 있어도 다시 켤 수 없음.** 그 상태에서는 토글이 `off · can't be turned on here; use a session started outside Claude Code` 로 표시되고, 터미널에서 직접 띄운 세션으로 돌아가야 함.

저장소 쪽에서 메모리 디렉터리를 고르는 경우에는 울타리가 하나 더 걸림. `.claude/settings.json` 의 `autoMemoryDirectory` 는 훅과 같은 **워크스페이스 신뢰 규칙**을 타고, `permissions.blockReadsOutsideWorkingDirectories` 가 켜져 있으면 **저장소가 지정한 디렉터리에서는 auto memory 를 읽지도 쓰지도 않음.** 위치와 무관하게 그럼.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [`/doctor prompt-audit`](../prompting/2026-09-25-claude-md-prompt-audit.md) | 같은 공식 문서(`docs/en/memory`)가 출처임. 그 문서가 다룬 것은 `CLAUDE.md` 쪽 감사이고, 이번 변경은 그 옆 칸인 auto memory 의 층위임. 규칙을 `CLAUDE.md` 로 옮기고 나면 감사 대상이 늘어남 |
| [Memory Engineer](./2026-08-02-memory-engineer.md) | "무엇을 버릴까" 가 논지였던 글. 모델이 쓴 메모가 자기 지시로 읽히면 버리는 판단 자체가 안 돎 |
| [작업 디렉터리 밖 쓰기 차단](../security/2026-10-30-working-directory-write-block.md) | `permissions.blockReadsOutsideWorkingDirectories` 가 여기서도 울타리로 쓰임. 경로만 보고 막는 같은 층의 통제임 |
| [Claude Code Mods](../agents/2026-10-04-claude-code-mods.md) | 지시 파일은 강제가 아니고 강제는 프로세스 안의 훅 층이라는 구도. 그 층이 무엇까지 할 수 있는지는 그쪽 문서임 |

## 짚어야 할 것

- **공식 문서에는 이번 변경이 아직 반영돼 있지 않음.** `docs/en/memory` 는 `MEMORY.md` 를 "index" 로만 설명하고, 지시로 제시하지 않게 됐다는 문장은 없음(**2026-12-16 확인**). 그래서 이 문서의 층위 서술은 릴리스 노트 한 줄에 기대고 있음
- **언제부터 지시로 제시되고 있었는지 확인할 수 없었음.** 릴리스 노트가 "no longer" 로만 적고 이전 상태가 언제 들어왔는지는 적지 않음. 과거 릴리스를 거슬러 찾지 못했음
- **실제 프롬프트에 무엇이 어떻게 들어가는지 직접 확인하지 않았음.** 릴리스 노트와 공식 문서만 읽은 것이고, `MEMORY.md` 가 지금 어떤 문구로 감싸여 들어가는지는 **확인할 수 없었음**
- **2.1.347 이 이 범위에 없는 이유를 확인할 수 없었음.** 비밀번호 항목의 영향 범위가 `2.1.341 through 2.1.346` 인데 수정은 2.1.348 에 적혀 있음. 2.1.347(2026-12-14) 에서 무엇이 달랐는지는 노트에 없음
- **지워졌던 메모가 복구되는지는 적혀 있지 않음.** 창에 걸린 대화에서 빠진 값이 있으면 사람이 다시 넣어야 하는 것으로 봐야 함
- 버전 번호는 **하루에 한두 개씩** 올라감. 아래 유효기간을 보고 그때그때 다시 받는 편이 맞음

## 유효기간

**2026-12-16 확인 기준이고 최신 릴리스가 v2.1.348 시점임.** 날짜가 박힌 사실(변경이 2.1.348 에 들어갔다는 것, 영향 범위가 2.1.341~2.1.346 이라는 것)은 낡지 않음. 낡는 것은 "공식 문서에 아직 없다" 는 이 문서의 상태임. 다시 볼 때 확인할 것 셋. **[How Claude remembers your project](https://code.claude.com/docs/en/memory) 에 `MEMORY.md` 의 층위를 적은 문장이 생겼는지**, **auto memory 에 자격증명을 넣지 말라는 안내가 문서에 붙었는지**, 그리고 **서브에이전트 auto memory 에도 같은 층위 변경이 적용되는지**. 셋째는 문서가 서브에이전트도 자기 auto memory 를 가진다고만 적고 더 말하지 않는 자리임. 릴리스 쪽은 `gh api repos/anthropics/claude-code/releases` 로 다시 받을 것.
