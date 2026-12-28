---
title: 샌드박스 파일 접근에 ask 가 붙음, 막는 것과 묻는 것 사이의 세 번째 등급
source: https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-ask
author: Anthropic
published: 2026-12-21
collected: 2026-12-28
tags: [agent-security, claude-code, permissions, sandboxing, guardrail, human-in-the-loop]
---

출처: [All settings · `sandbox.filesystem.ask`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-ask) · [`sandbox.filesystem`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem) · [Bash sandboxing overview](https://code.claude.com/docs/en/sandboxing) · [Bash sandboxing reference](https://code.claude.com/docs/en/sandbox-reference) · [Set up Bash sandboxing](https://code.claude.com/docs/en/sandbox-setup) · [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (문서 전부 **2026-12-28 확인**. 릴리스 날짜는 GitHub API 의 `published_at`(UTC) 기준이고 npm 발행 시각도 같은 날임)

## 요약

**2026-12-21 v2.1.354 에 `sandbox.filesystem.ask` 가 붙었음.** 샌드박스 파일시스템 리스트가 넷(`allowWrite`·`denyWrite`·`denyRead`·`allowRead`)에서 다섯이 됐고, 다섯째만 성격이 다름. 나머지 넷은 세션 시작 시점에 OS 경계로 굳어 버리는 정적 리스트인데 `ask` 는 **일단 막아 두고 사람에게 묻는 자리**임.

묻는 시점이 중요함. 문서 문언이 **"If a blocked command's error names the path, you see a permission prompt after Claude finishes responding"** 임. 즉 **명령은 먼저 실패하고, 프롬프트는 턴이 끝난 뒤에 뜸.** 접근을 붙잡아 두고 물어보는 구조가 아니라, 실패를 보고 나서 다음 시도를 열어 줄지 묻는 구조임. 그리고 **에러가 경로를 이름으로 적지 않으면 프롬프트 자체가 안 뜸.**

승인이 무엇을 여는지는 **그 항목이 어느 설정 파일에 있느냐**로 갈림. 사용자·관리·`--settings` 쪽 항목이면 승인 한 번이 읽기에 더해 **`allowWrite` 와 같은 쓰기까지** 염. 프로젝트·로컬 설정 쪽 항목이면 **그 항목이 없었을 때의 접근**까지만 돌아옴. 저장소가 들고 오는 설정으로는 기본보다 넓힐 수 없다는 뜻이고, 프롬프트에 띄울 문구인 `reason` 도 **프로젝트·로컬 설정에서는 무시됨.**

비대화형에서는 프롬프트가 설 자리가 없으므로 **`claude -p` 실행은 그냥 막힌 채로 끝남.** 자동화에 이 설정을 넣을 때 먼저 알아야 할 줄임.

## 리스트 넷에 다섯째가 붙은 것

`sandbox.filesystem` 은 기본값이 unset 이고, 그 상태에서 샌드박스 명령은 **읽기는 대부분 되고 쓰기는 작업 디렉터리·사용자 임시 디렉터리·`--add-dir` 로 추가한 디렉터리·`/tmp/claude`·`~/.npm/_logs`** 로 제한됨. 이 기본선을 좁히거나 넓히는 배열이 이제 다섯임.

| 키 | 하는 일 | 사람에게 묻는가 |
|---|---|---|
| `allowWrite` | 샌드박스 명령이 쓸 수 있는 경로를 추가 | 안 물음 |
| `denyWrite` | 특정 경로 쓰기를 막음 | 안 물음 |
| `denyRead` | 특정 경로 읽기를 막음 | 안 물음 |
| `allowRead` | `denyRead` 나 기본 숨김이 막은 구간을 다시 염 | 안 물음 |
| `ask` | 승인 전까지 막고, 막힌 뒤에 프롬프트를 띄움 | **물음** (v2.1.354+) |

넷과 다섯째의 차이가 설계상 한 군데 더 있음. 문서가 **권한 룰을 같은 리스트에 접어 넣는다**고 적어 둠. `Edit` allow·deny 룰은 `allowWrite`·`denyWrite` 로, `Read` deny 룰은 `denyRead` 로, `WebFetch(domain:...)` 는 네트워크 도메인 리스트로 감. 즉 기존 넷은 전부 **권한 룰에 대응짝이 있는 리스트**임. `ask` 에는 대응하는 권한 룰이 없음. 프롬프트로만 존재하는 유일한 샌드박스 파일시스템 항목임.

## 쓰는 모양

문서가 드는 사용자 설정 예시가 이럼.

```json
{
  "sandbox": {
    "filesystem": {
      "ask": [
        "~/Notes",
        { "path": "~/Reports", "access": "write", "yesLasts": "session" }
      ]
    }
  }
}
```

항목은 경로 문자열이거나 객체임. 객체에 붙는 필드 셋이 각각 다른 일을 함.

- `access: "write"`: **쓰기만** 막음. 읽기는 기본대로 돎
- `reason`: 프롬프트에 띄울 문구. **프로젝트·로컬 설정에서는 무시됨**
- `yesLasts: "session"`: 다음 세션까지 승인을 저장하는 선택지를 **없앰**

기본 동작은 승인이 **현재 세션 동안** 유효한 것임. 프롬프트가 **always** 를 제시하면 그걸 고를 때 allow 룰로 저장되고, 나중에 `/permissions` 에서 지울 수 있음. `yesLasts: "session"` 은 그 저장 선택지를 빼는 스위치임.

경로 해석은 다른 `sandbox.filesystem` 리스트와 같은 규칙을 씀. `~/` 는 홈, `/` 는 절대경로, 접두사가 없거나 `./` 면 **프로젝트 설정에서는 프로젝트 루트, 사용자 설정에서는 `~/.claude`** 로 풀림. 마지막 규칙은 사용자 설정에 `output` 같은 상대경로를 적었을 때 예상과 다른 자리를 가리키게 되는 지점이라 한 번 보고 넘어갈 값어치가 있음.

## 승인해도 안 열리는 것, 승인 없이도 열리는 것

문서가 네 묶음으로 갈라 둠. 이 넷이 사실상 이 기능의 경계선임.

| 구분 | 내용 |
|---|---|
| 애초에 안 막힘 | Claude 의 **파일 툴**(Read·Edit 등), **샌드박스 밖에서 도는 명령**, 그 경로 안팎에 적용된 `allowRead` 가 허용하는 읽기 |
| Linux·WSL2 에서 계속 읽힘 | 세션 시작 폴더나 추가한 작업 디렉터리가 그 경로 안에 있으면 읽기는 유지됨 |
| 승인해도 계속 막힘 | `denyRead`·`denyWrite` 항목과 `Read`·`Edit` deny 룰이 막는 접근 |
| 막히되 프롬프트도 안 뜸 | **`claude -p` 실행**, Enterprise Admin Console 이나 상위 설정에서 내려온 항목 |

첫 줄이 이 기능의 범위를 정확히 말해 줌. **`ask` 는 샌드박스 계층의 설정이므로 셸 명령만 상대함.** `~/Notes` 를 `ask` 에 넣어도 Claude 가 Read 툴로 같은 파일을 읽는 것은 막지 않음. 그쪽을 막는 것은 여전히 권한 룰과 [작업 디렉터리 울타리](./2026-10-30-working-directory-write-block.md) 쪽 일임. 한 경로를 정말 가리려면 두 계층에 각각 적어야 함.

그리고 파일시스템 격리를 끄면(`sandbox.filesystem.disabled`) `denyRead`·`denyWrite` 와 함께 **`ask` 항목도 집행되지 않음.**

## 사용자 설정의 ask 는 넓히는 쪽으로도 씀

승인 결과의 비대칭이 눈에 띄는 지점임.

- 사용자·관리 설정, `--settings`: 승인하면 읽기 **더하기 `allowWrite` 와 같은 쓰기**
- 프로젝트·로컬 설정: 승인해도 **그 항목이 없었을 때의 접근**까지만

그러니까 사용자 설정에 `~/Documents` 를 `ask` 로 적어 두면, 그건 "평소엔 막고 물어봐" 이면서 동시에 **"Yes 한 번이면 샌드박스 명령이 거기에 쓸 수 있게 된다"**는 뜻이기도 함. 읽기만 통제할 생각이었으면 `access: "write"` 가 아니라 반대 방향이 필요한데 그런 필드는 없음. 읽기만 막고 싶으면 `denyRead` 가 맞는 도구임.

저장소 쪽에서 들고 온 설정이 접근을 넓히지 못하게 막아 둔 것, 그리고 저장소가 프롬프트 문구(`reason`)를 정하지 못하게 한 것은 같은 방향의 설계임. **프롬프트 문구를 공격자가 쓸 수 있으면 프롬프트가 설득 수단이 됨.** 이 저장소가 [권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md)에서 본 것과 같은 계열의 조심성임.

한 가지 더. 사용자 설정의 `ask` 항목이 읽기를 막으면, Claude Code 는 **그 경로 안팎의 `allowRead` 항목 일부를 제외**함. 두 리스트를 같이 쓰면 `allowRead` 가 조용히 안 먹는 경우가 생긴다는 뜻임.

## Linux·WSL2 에서 와일드카드가 거의 안 먹음

`ask` 는 와일드카드 지원 면에서 기존 리스트와 같은 제약을 받음. 문서 표를 읽기·쓰기로 갈라 보면 이럼.

| 적용 대상 | Linux·WSL2 에서 되는 것 |
|---|---|
| `denyRead`·`allowRead`·`ask` 의 **읽기** | 끝에 붙는 `/**` 는 됨. 그 밖의 와일드카드는 **항목 전체 경로의 첫 디렉터리 이름 뒤**에서만 됨 |
| `allowWrite`·`denyWrite`·`ask` 의 **쓰기** | 끝에 붙는 `/**` 만 됨 |

문서가 드는 실패 예시가 `denyRead` 의 `/**/*.pem` 임. **아무것도 못 막음.** 대신 `/srv/**/*.pem` 처럼 최상위 디렉터리마다 항목을 하나씩 적으라고 함. macOS 에서는 `*`·`?`·`**` 가 다 먹으므로, **맥에서 확인한 설정을 리눅스 CI 로 그대로 옮기면 울타리가 조용히 사라짐.**

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 이어지는 지점 |
|---|---|
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 같은 계보의 다음 칸임. 그쪽은 **파일 툴**에 경로 울타리를 세웠고, `ask` 는 **셸 쪽**에 프롬프트를 세움. 둘이 다른 계층이라 한쪽만 적으면 다른 쪽이 열림 |
| [Claude를 제품마다 어떻게 격리하는가](./2026-05-25-containing-claude-across-products.md) | 그 글이 **프롬프트의 약 93% 가 승인된다**는 자기 텔레메트리를 근거로 프롬프트를 샌드박스로 바꿨다고 적음. `ask` 는 그 샌드박스 안에 프롬프트를 되돌려 놓는 것이라 방향이 반대임 |
| [권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md) | `ask` 는 셸 문자열이 아니라 **OS 경계에서 경로로** 판정하므로 그 문서가 짚은 파싱 패배와 성격이 다름. 다만 심링크·와일드카드 해석은 여전히 플랫폼마다 갈림 |
| [macOS Full Disk Access 제한 예고](./2026-10-02-macos-full-disk-access-controls.md) | OS 쪽에서 권한을 좁히는 흐름과 도구 쪽에서 경로를 좁히는 흐름이 같은 해에 붙어 있음 |

## 짚어야 할 것

- **문서가 설정 레퍼런스 한 항목에만 있음.** 2026-12-28 기준으로 Bash sandboxing overview·reference·setup 세 페이지 어디에도 `ask` 가 안 나옴. 프롬프트가 실제로 어떻게 생겼는지, 선택지가 몇 개인지는 **확인할 수 없었음**
- **"턴이 끝난 뒤"가 언제인지 더 적혀 있지 않음.** 한 턴에 여러 명령이 같은 경로에서 막히면 프롬프트가 묶여 나오는지, 막힌 명령이 그사이 Claude 를 다른 경로로 보내 버리는지는 문서에 없음. 실패가 먼저이고 승인이 나중이라는 순서만 확인됨
- **에러가 경로를 적지 않으면 프롬프트가 없음.** 어떤 명령이 그런 에러를 내는지 목록이 없으므로, 조용히 막히는 경우를 설정만 보고 예측할 수 없음
- **샌드박스는 보안 경계가 아니라고 문서 스스로 적어 둠.** 샌드박스 밖에서 다시 돌리는 경로가 있고, 그 재시도는 auto 모드나 allow 룰이면 프롬프트 없이 승인될 수 있음. `ask` 에 적은 경로가 그 경로로 열리는지는 **확인할 수 없었음**
- **릴리스 노트 한 줄과 설정 항목 하나가 전부임.** 이 문서의 서술은 전부 그 둘에서 나온 것이고, 실제로 설치해 돌려 본 것이 아님

## 유효기간

**2026-12-28 확인 기준이고 도입 릴리스는 2.1.354(2026-12-21), 확인 시점 최신은 2.1.358(2026-12-24), stable 채널은 2.1.352** 임. 버전 번호는 하루에 한두 개씩 올라가니 읽는 시점에 이미 낡았다고 보는 게 맞음. 다시 볼 때 확인할 것 셋. **Bash sandboxing overview 나 reference 에 `ask` 절이 생겼는지**(생기면 위 미확인 넷 중 둘이 풀림), **`access` 에 `"read"` 가 추가됐는지**(지금은 쓰기만 따로 막을 수 있고 읽기만 따로는 못 막음), 그리고 **`claude -p` 에서 막힘이 로그로 드러나는 방법이 생겼는지**. 설정 항목의 문언 변화는 [All settings](https://code.claude.com/docs/en/settings-reference) 의 해당 앵커만 다시 읽으면 되고, 버전별 변경은 `gh api repos/anthropics/claude-code/releases` 로 받아 `sandbox` 줄만 훑어도 대부분 잡힘.
