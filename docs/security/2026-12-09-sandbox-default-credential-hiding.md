---
title: 샌드박스가 자격증명을 기본으로 가림, 레드팀이 지목했던 경계가 기본값이 된 자리
source: https://github.com/anthropics/claude-code/releases/tag/v2.1.341
author: Anthropic
published: 2026-12-09
collected: 2026-12-11
tags: [agent-security, claude-code, sandboxing, permissions, privacy, guardrail]
---

출처: [Claude Code v2.1.341 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.341) (2026-12-09) · [Bash sandboxing](https://code.claude.com/docs/en/sandboxing) · [All settings 의 `sandbox.credentials.preset`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-preset) (문서 두 건은 **2026-12-11 확인**. 릴리스 날짜는 `gh api repos/anthropics/claude-code/releases` 의 `published_at`(UTC) 기준이고 그 시점 최신은 **v2.1.345**(2026-12-10)임)

## 요약

**2026-12-09 v2.1.341 부터 샌드박스된 셸 명령이 저장된 로그인을 기본으로 못 읽음.** `~/.ssh`, `~/.aws`, `~/.config/gcloud`, `~/.azure`, `~/.gnupg`, 그리고 **Claude Code 자신의 사인인 토큰 파일**까지 가려짐. 설정 키는 `sandbox.credentials.preset` 이고 **기본값이 `"standard"`**, 전부 되돌리는 값이 `"none"` 임.

이 저장소에는 이 경계를 **이미 이름으로 지목해 둔 문서**가 있음. [Claude를 제품마다 어떻게 격리하는가](./2026-05-25-containing-claude-across-products.md)에서 Anthropic 레드팀이 직원을 피싱해 Claude Code 에 악성 프롬프트를 붙여 넣게 했을 때 **25회 중 24회 자격증명 유출에 성공**했고, 그 글이 "그 상황에서 버틸 수 있는 방어"로 든 둘 중 하나가 **애초에 `~/.aws` 에 닿지 못하게 하는 파일시스템 경계**였음. 2026-05 에 처방으로 적힌 것이 **약 7개월 뒤 기본값으로 들어온 것**이 이번 변경임.

다만 조건이 셋 붙음. **샌드박스 자체가 기본 꺼짐**이라 이 기본값은 켠 사람에게만 생기고, **Read 툴은 이 목록을 그대로 읽으며**, npm·GitHub CLI·Git over HTTPS·Docker·Kubernetes 자격증명은 **의도적으로 열린 채 남음**. 즉 클라우드 키와 SSH 키는 가려지지만 **레포를 푸시할 수 있는 토큰은 안 가려짐.**

## 가려지는 것

문서의 표를 그대로 옮긴 것임. macOS·Linux·WSL2 에서 적용되고 self-hosted runner 의 샌드박스 명령에도 걸림. **v2.1.341 이상**이 필요함.

| 자격증명 | 가려지는 위치 |
|---|---|
| SSH | `~/.ssh`. 단 `known_hosts`, `allowed_signers`, `*.pub` 최대 100개는 예외 |
| AWS | `~/.aws` |
| Google Cloud | `~/.config/gcloud` |
| Azure | `~/.azure` |
| Okta | `~/.okta` |
| Vault | `~/.vault-token` |
| Terraform | `~/.terraform.d/credentials.tfrc.json`, `~/.terraformrc` |
| GnuPG | `~/.gnupg` |
| Claude Code | 자신의 사인인 토큰 파일 |

## 안 가려지는 것이 더 중요함

문서가 열어 둔 이유를 직접 적음.

> "Credentials for npm, the GitHub CLI, Git over HTTPS, Docker, and Kubernetes stay readable, because everyday commands use them. Environment variables, the macOS Keychain, API keys saved in `~/.claude.json`, and credentials stored in other locations aren't covered. On WSL2, credentials in your Windows profile also aren't covered."

읽을 때 둘로 갈라야 함.

- **일부러 열어 둔 것**: npm, `gh`, Git over HTTPS, Docker, Kubernetes. 매일 쓰는 명령이 필요로 하니 가리면 샌드박스가 못 쓰게 된다는 판단임
- **범위가 아예 아닌 것**: 환경변수, **macOS Keychain**, `~/.claude.json` 의 API 키, WSL2 의 Windows 프로필

두 번째 줄이 이 저장소 주인에게 직접 걸림. 코드 서명 자격증명을 Keychain 에 두고 쓰는 iOS 개발 환경이라면 **이 목록이 닿지 않는 자리가 바로 거기임.** 환경변수 쪽은 별도 수단이 있음. 항목별로 `sandbox.credentials.envVars` 에 `"mode": "deny"` 를 적거나, 샌드박스 여부와 무관하게 모든 자식 프로세스에서 털려면 `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` 를 씀. 다만 **Linux·WSL2 에서 그 환경변수를 설정하면 위의 기본 가림 목록이 꺼짐**이라고 문서가 적어 뒀으니 둘을 같이 켜는 조합은 성립하지 않음.

## 샌드박스 바깥은 그대로임

문서가 경고 블록으로 못 박아 둔 부분임.

> "The list applies only to sandboxed commands. Claude's Read tool, unsandboxed retries, and other things that run outside the sandbox can still read these locations. To block the Read tool, add a deny rule such as `Read(~/.aws/**)`."

샌드박스 밖에서 도는 것은 파일 툴, MCP 서버, 커맨드 훅, `!` 셸모드로 사람이 직접 친 명령, `excludedCommands` 에 걸린 명령, 그리고 거부된 명령의 unsandboxed 재시도임. 그래서 이 변경은 **자격증명 보호 기능이 아니라 샌드박스 레이어의 기본값 변경**으로 읽는 게 맞음. `~/.aws` 를 모델에게서 떼려면 `Read` deny 룰을 **따로** 써야 함.

게다가 샌드박스는 **기본 꺼짐**임. 세션에서 `/sandbox`, 또는 `sandbox.enabled` 를 `true` 로 두거나 조직 managed settings 가 강제해야 켜짐. 켜지 않은 사람에게 이번 릴리스는 아무 변화가 없음.

## 켠 다음에 깨지는 것들

이 기본값이 실제로 체감되는 경로는 보안이 아니라 **갑자기 로그인이 안 된 것처럼 보이는 실패**임. 문서의 트러블슈팅 절이 증상을 이름으로 적어 뒀고, 그게 이 변경의 진짜 비용임.

| 증상 | 원인 | 문서가 주는 길 |
|---|---|---|
| macOS 에서 `git fetch`·`pull`·`push` 가 `Permission denied (publickey)` | `~/.ssh` 가 가려짐. 샌드박스가 `ssh-agent` 소켓도 막을 수 있음 | 키 파일과 `~/.ssh/config` 를 `filesystem.allowRead` 에 넣기. 안 되면 리모트를 **HTTPS 로 바꾸기**. 그래도 안 되면 `excludedCommands` 에 `git fetch *`·`git pull *`·`git push *` |
| `aws`·`gcloud`·`az`·`vault` 가 로그인 안 됐다고 함. macOS 에서 `gcloud failed to load` | 저장된 자격증명이 가려짐. **다시 로그인해도 안 풀림** | 해당 위치를 `allowRead` 에. `gcloud`·`az` 는 필요한 명령을 `excludedCommands` 로 빼는 쪽 |
| SSH 키로 서명한 커밋이 `No private key found` | 같음 | 개인키 파일을 `allowRead` 에 |
| GPG 서명 커밋이 `gpg: signing failed: No secret key` | `~/.gnupg` 가 가려짐 | 샌드박스 밖에서 커밋. 즉 사람이 자기 터미널에서 `git commit` |
| 플레인 `ssh`·`scp`·`rsync` | 자격증명이 아니라 네트워크 층 문제. 프록시 환경변수를 안 보는 도구는 허용 호스트에도 못 나감 | `excludedCommands` |

**여기서 제일 위험한 줄은 증상이 아니라 조용함임.** Linux·WSL2 한정으로 문서가 이렇게 적어 뒀음.

> "On Linux and WSL2, a file that a sandboxed command writes into a hidden folder is discarded without an error. Run login commands outside the sandbox. If a Git repository tracks files in that folder, sandboxed `git` shows them as deleted, and `git commit -a` commits the deletion."

가려진 폴더에 쓴 파일이 **에러 없이 버려짐**. 그리고 그 폴더를 git 이 추적하고 있으면 샌드박스 안의 `git` 눈에는 **삭제로 보이고**, `git commit -a` 가 그 삭제를 커밋함. dotfiles 레포를 홈에 두고 `~/.ssh/config` 나 `~/.gnupg` 를 추적하는 설정이 흔하니, 이 조합은 **에이전트가 자기 샌드박스 때문에 사용자 설정을 지우는 커밋을 만드는 경로**임. 이 저장소가 [권한 우회 수정 13건](./2026-10-22-claude-code-permission-bypass-fixes.md)에서 본 것과 방향이 같음. 통제를 하나 더 얹으면 그 통제가 만드는 새 실패 모양이 따라옴.

## 되돌리는 수단의 대가

항목별로 여는 것(`filesystem.allowRead`)과 전부 끄는 것(`credentials.preset: "none"`) 둘임. 둘 다 **user settings·managed settings·`--settings` 에서만** 인정됨. 프로젝트 설정이나 `.claude/settings.local.json` 으로는 못 엶. 조직이 `sandbox.filesystem.allowManagedReadPathsOnly` 를 켜 두면 사용자도 못 엶.

대가가 문서에 반복해서 적혀 있음. **`allowRead` 는 명령 단위가 아님.**

> "Any sandboxed command can then read that key."

즉 `git push` 를 살리려고 개인키를 열면 그 세션의 **모든** 샌드박스 명령이 그 키를 읽음. `aws` 의 SSO·role assume 를 살리려고 `~/.aws/cli/cache` 를 쓰기 허용하면 샌드박스 명령이 캐시된 자격증명을 **교체**하거나 거기에 심링크를 남겨 나중에 `aws` 가 샌드박스 밖에 파일을 쓰게 만들 수 있다고 문서가 직접 적음. 그래서 문서 권고는 "열기"보다 **"그 명령만 샌드박스 밖으로 빼기"** 쪽으로 기울어 있음. 다만 밖으로 빼면 그 명령은 **허용 호스트 목록과 무관하게 아무 데나 닿음**.

## Claude Desktop 은 지금 예외임

릴리스 노트가 Desktop 관리자용으로 줄을 둘 따로 뒀음. 요지는 **Desktop 에서는 이 가림이 일시 중지(paused)** 라는 것임. 예외의 예외로 텔레메트리가 꺼져 있거나, 서드파티 프로바이더에서 Claude Code 자신의 설정이 샌드박스를 켠 경우에는 걸림. 문서 쪽은 같은 사실을 반대로 적어 뒀음. Desktop **Code** 탭의 일부 세션에서는 `preset` 을 `"standard"` 로 둬도 가려지지 않음.

Desktop 에서 실제로 가리려면 `preset` 이 아니라 `sandbox.credentials.files` 에 경로별 `deny` 항목을 쓰라고 함. 그리고 managed settings 를 쓸 때 밟기 쉬운 자리가 하나 더 있음. **`parentSettingsBehavior: "merge"` 없이 `desktop` 쪽 설정에 뭐라도 적으면 샌드박스가 꺼짐.** 가리려고 쓴 설정이 샌드박스를 끄는 결과가 되는 모양이라, 바꾸기 전에 `/status` 로 어느 설정 소스가 물렸는지 보는 편이 맞음.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude를 제품마다 어떻게 격리하는가](./2026-05-25-containing-claude-across-products.md) | 레드팀이 25회 중 24회 자격증명을 유출했을 때 글이 든 방어가 `~/.aws` 를 막는 파일시스템 경계였음. 이번 기본값이 그 처방임. 나머지 하나였던 **POST 차단 egress 제어**는 여기 안 들어옴 |
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 같은 형태의 통제. 명령 문자열을 해석하지 않고 **경로만** 봄. 다만 그쪽은 파일 툴에, 이쪽은 샌드박스된 셸에 섬. 둘이 서로의 사각을 메우는 짝임 |
| [Claude Code 2.1.309의 권한 우회 수정 묶음](./2026-10-22-claude-code-permission-bypass-fixes.md) | 샌드박스된 Bash 가 매 명령 전에 셸 startup 파일을 **샌드박스 밖에서** 실행하던 수정이 거기 있었음. 자격증명 가림도 같은 레이어에 얹힌 코드임 |
| [사람이 에이전트 명령 승인에서 위협 3건 중 1건을 놓친다](./2026-08-05-agent-approval-miss-rates.md) | 승인 정확도를 올리는 것보다 **위험한 접근을 승인 대상에서 빼는 게 싸다**는 결론. 기본값으로 가리는 쪽이 그 선택임 |
| [Managed Agents 의 웹 egress 통제](./2026-10-07-managed-agents-web-egress.md) | 그쪽 문서가 인용한 "with any credential the command supplies" 와 짝임. 호스트 단위로 네트워크를 열어 두면 자격증명을 가려도 **샌드박스에 들어간 자격증명**은 그 호스트로 나감 |

## 짚어야 할 것

- **기본값 변경이지 보호 기능이 아님.** 샌드박스가 꺼져 있으면 아무것도 바뀌지 않고, 켜져 있어도 Read 툴·훅·MCP·`!` 셸모드·`excludedCommands`·unsandboxed 재시도는 전부 바깥임
- **열린 채 남은 목록이 설계상 의도임.** `gh` 토큰과 Git over HTTPS 자격증명이 읽히는 상태이므로, 코드와 토큰을 외부 레포로 밀어내는 경로는 이 변경으로 닫히지 않음
- **macOS Keychain 이 범위 밖**이라는 것은 문서가 직접 적은 사실임. 서명·배포 자격증명을 Keychain 에 두는 환경에서 무엇이 남는지는 이 저장소의 판단이고 원문의 주장이 아님
- 문서가 샌드박스 제약 일반에 대해 적은 경고가 하나 있음. **`allowNestedUserNamespaces` 를 `true` 로 켜는 경우**에 한정된 문맥에서, protected paths 와 `credentials.files` 항목을 포함해 "샌드박스의 어떤 제약도 악성 명령을 막는 데 의존하지 말라"고 함. 조건이 붙은 문장이므로 일반 보증으로 확대해 읽으면 안 됨
- `sandbox.credentials.awsPairs` 라는 키가 managed settings 병합 표에만 나오고 본문 설명을 찾지 못해 **무엇인지 확인할 수 없었음**
- `preset` 의 기본값이 `"standard"` 라는 것은 설정 레퍼런스에 적힌 값이고, 샌드박스 페이지 본문에는 기본값이 숫자로 박혀 있지 않음. 두 페이지 중 레퍼런스를 1차로 봄

## 유효기간

**2026-12-11 확인 기준이고 변경 자체는 2026-12-09 v2.1.341 항목, 그 시점 최신 릴리스는 v2.1.345**(2026-12-10)임. 이 릴리스는 하루에 한두 개씩 나오므로 버전 번호는 읽는 시점에 이미 낡았다고 보는 게 맞음. 가려지는 위치 표는 늘어나는 종류이니 고치려 들지 말고 [샌드박스 문서의 해당 절](https://code.claude.com/docs/en/sandboxing#credentials-hidden-by-default)에서 새로 받을 것. 다시 볼 때 확인할 것 셋. **Claude Desktop 의 일시 중지가 풀렸는지**(풀리면 위 절 전체가 필요 없어짐), **환경변수나 macOS Keychain 이 기본 목록에 들어왔는지**, 그리고 **npm·`gh`·Git over HTTPS 가 계속 열린 채인지**. 마지막 것이 바뀌면 샌드박스를 켠 모든 레포 작업이 한 번에 깨지므로 릴리스 노트에서 먼저 봐야 함. 버전별 변경은 `gh api repos/anthropics/claude-code/releases` 로 받아 `sandbox.credentials`·`allowRead` 줄만 훑어도 대부분 잡힘.
