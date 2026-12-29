---
title: 커넥터 파일 전송, 로컬 파일이 밖으로 나가는 경로가 생겼는데 끄는 키가 없음
source: https://claude.com/changelog/files-now-work-with-connectors
author: Anthropic
published: 2026-12-18
collected: 2026-12-29
tags: [agent-security, claude-code, permissions, mcp, privacy, human-in-the-loop]
---

출처: [Transfer files with connectors](https://claude.com/changelog/files-now-work-with-connectors) (2026-12-18) · [Claude Code MCP 문서의 Send files to a connector 절](https://code.claude.com/docs/en/mcp#send-files-to-a-connector) · [Send files to connected apps and save files from them](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them) · [Support file uploads and downloads](https://claude.com/docs/connectors/building/files) (커넥터 개발자용) · [Claude Code v2.1.354 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.354) (2026-12-21) (문서 세 건은 **2026-12-29 확인**. 릴리스 날짜는 `gh api` 의 `published_at`(UTC) 기준임)

## 요약

**2026-12-18 에 커넥터 파일 전송이 정식 기능이 됐고, 2026-12-21 v2.1.354 에서 Claude Code 에 항목으로 올라왔음.** 방향이 둘임. 내 컴퓨터의 파일을 커넥터로 **올리는** 것과, 커넥터가 내주는 파일을 **내려받아 디스크에 쓰는** 것. Claude Code 쪽 한도는 **파일당 500MB, 한 번에 8개**고, 내려받은 파일은 `~/.claude/projects` 아래 **`connector-downloads`** 에 떨어졌다가 **기본 30일 뒤에 지워짐.**

권한 모양이 이 저장소가 추적해 온 것과 같은 꼴임. **커넥터마다 첫 전송 한 번만 프롬프트가 뜨고, 그 프롬프트는 auto 와 `bypassPermissions` 에서도 뜸.** 대신 **그 뒤로는 권한 설정을 따르고, 같은 컴퓨터의 이후 세션에도 적용됨.** 즉 승인 한 번이 그 커넥터에 대한 영구 통행증이 됨.

그리고 **개인 요금제에는 이 기능만 끄는 설정 키가 없음.** Team·Enterprise 는 소유자가 토글로 끄지만, Pro·Max·Ultra 에서 끄는 길은 피처 플래그 가져오기를 막는 환경변수를 세우거나 커넥터 자체를 차단하는 것뿐임. 둘 다 부작용이 이 기능보다 넓음.

## 어디서 되는가

| 표면 | 되는지 |
|---|---|
| 터미널 Claude Code, VS Code 확장 | 보내기·저장 모두 |
| Claude Desktop 의 Code 탭 | 보내기·저장 모두(유료 요금제) |
| 새 Claude 경험의 채팅(웹·Desktop·iOS·Android) | 보내기·저장 모두 |
| Claude Code on the web | 지원 문서는 **저장만, 베타**. 체인지로그는 **제외**로 적음 |
| `-p` 비대화형 실행, Remote Control 로 띄운 세션 | 안 됨 |
| 시크릿 대화, 새 프로젝트(베타), 대부분의 클라우드 예약 작업 | 안 됨 |

요금제 쪽은 **Pro·Max·Ultra 는 켜져 있고, Team·Enterprise 는 소유자가 켤 때까지 꺼져 있음.** Free 는 채팅에서만 되고 아직 전 계정은 아님.

## Claude Code 가 요구하는 것

MCP 문서의 File transfer requirements 절이 조건을 다섯으로 적음. 하나라도 어긋나면 그냥 안 됨.

- **세션**: 터미널이나 VS Code 에서 띄운 대화형 로컬 세션
- **버전**: v2.1.333 이상
- **설정**: 피처 플래그 가져오기가 켜져 있고, **Code Mode 는 꺼져 있고**, `ANTHROPIC_BASE_URL` 커스텀 값이 없을 것
- **커넥터**: claude.ai 의 디렉터리에서 추가한 것. **Google Drive·Gmail·Microsoft 365 는 자체 파일 툴을 씀**
- **파일 크기**: 최대 499 MiB

여기에 로그인 조건이 하나 더 붙음. 지원 문서가 **API 키나 클라우드 프로바이더 경유로는 파일 전송이 안 된다**고 적음. 즉 Bedrock·Vertex·Foundry 로 붙여 쓰는 세션에는 이 경로가 애초에 없음.

## 울타리 둘

Claude Code 가 보내기 전에 보는 것이 둘인데, 이 저장소가 [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md)에서 본 경로 울타리와 같은 모양임.

- **자격증명처럼 생긴 파일**: `.env`, `.pem` 같은 파일은 **대부분 거부함.** 단 **내가 직접 붙인 파일이면 통과함**
- **작업 폴더 밖 파일**: auto 모드에서도, 툴이 Always allow 로 돼 있어도 **묻고 나서 보냄.** 단 **권한을 bypass 하면 안 물음.** 홈이나 임시 폴더 밖에서 보내려면 `/add-dir` 로 폴더를 먼저 추가해야 함

두 울타리 모두 예외가 "사용자가 명시적으로 들였으면 통과"임. 그래서 **에이전트가 스스로 `/add-dir` 을 요청하게 만드는 흐름이 그대로 우회 경로가 됨.** 읽기 울타리 쪽에서 이미 같은 자리가 한 번 뚫렸던 것도 같이 봐야 함. [권한 우회 수정 13건](./2026-10-22-claude-code-permission-bypass-fixes.md) 다음 릴리스인 v2.1.316 이 고친 것이 **`--restricted` 세션에서 Read allow 룰이 덮은 작업 디렉터리 밖 파일이 업로드되던 것**이었음. 업로드 경로에서 울타리가 어긋난 전례가 이미 있다는 뜻임.

## 내려받기 쪽

올리기보다 내려받기 쪽이 덜 알려져 있는데, 디스크에 파일이 생기는 쪽은 이쪽임.

- 저장 위치는 `~/.claude/projects` 아래 **`connector-downloads`** 폴더고, Claude Code 가 경로를 보여 줌. 프로젝트에서 쓰려면 **거기로 복사해 달라고 따로 시켜야 함**
- **기본 30일 뒤 삭제됨.** 남겨야 할 것은 옮겨 둘 것. **플랜 모드에서는 아무것도 저장되지 않음**
- 한도는 **파일당 500MB, 한 번에 10개**. 대부분의 파일은 **다운로드에 5분**이 주어짐
- **`.html` 같은 일부 타입에는 `.bin` 이나 `.txt` 가 덧붙음.** 열려면 이름을 되돌려야 함
- 저장도 **커넥터마다 첫 파일에 프롬프트**가 뜨고(auto 모드와 Always allow 에서도), 그 뒤로는 그 툴의 권한을 따름. **예약 작업과 구버전 Claude Code 는 처음부터 그 권한을 따름**

마지막 줄이 중요함. 1회 프롬프트는 최신 대화형 세션에만 있는 보호막이고, **자동화 경로에는 처음부터 없음.**

## 커넥터 쪽 요건이 신뢰 모델의 실체

개발자용 문서를 같이 읽어야 이 기능의 신뢰 경계가 보임. 전송이 되는 커넥터의 조건이 꽤 빡빡함.

- **디렉터리 등재가 필수임.** 사용자가 접속하는 주소가 등재된 주소와 **정확히 일치**해야 하고, URL 로 직접 추가한 서버는 등재와 연결되지 않음. 직접 추가한 커스텀 커넥터나 MCP 서버는 파일 전송 대상이 아님
- 연결되지 않은 커넥터에 대해서는 **Claude 가 파일을 보내지 않고, 그 툴 결과에서 파일을 떼어 냄.** 그리고 **서버는 아무 에러도 받지 못함**
- **파일이 오가는 호스트를 Anthropic 이 승인함.** 리전 전체에서 최대 50개, IP 주소나 여러 고객이 공유하는 CDN 호스트는 거부. 서버 URL 을 바꾸면 호스트가 **Paused** 가 되고 전송이 멈춤
- 전송은 **MCP 개정판 2026-07-28 을 Streamable HTTP 로** 서빙해야 하고, 실험 확장 **`io.modelcontextprotocol/files`** 위에 서 있음. 문서가 **"Expect breaking changes to the extension"** 이라고 적어 둠

업로드 타깃의 `credentials` 를 `"include"` 로 두면 **툴 호출에 실린 `Authorization` 헤더가 저장소 URL 로 같이 감.** 문서가 같은 호스트의 다른 애플리케이션을 가리키지 말라고 경고하는 이유가 이것이고, **큰 업로드는 툴 호출 20분 뒤에 그 토큰을 들고 도착할 수 있다**고 적어 둠. 커넥터를 직접 만드는 쪽이면 여기가 제일 먼저 틀리는 자리임.

## 끄는 법

Team·Enterprise 는 **Organization settings > Connectors** 의 File transfers 아래에서 **File uploads to connectors** 와 **File downloads from connectors** 를 따로 끄고 켬. 조직 성격에 따라 아예 못 쓰는 경우도 있음(HIPAA 설정, 제로 데이터 보존, 고객 관리 암호화 키, IP 허용 목록, 기본 워크스페이스가 미국 밖인 경우).

개인 요금제에는 **이 기능만 끄는 설정 키가 없음.** 문서에서 확인되는 길은 셋뿐이고 셋 다 대가가 있음.

| 방법 | 같이 꺼지는 것 |
|---|---|
| `DISABLE_TELEMETRY`·`DO_NOT_TRACK`·`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 중 하나를 세움 | 피처 플래그 가져오기가 꺼지므로 Remote Control 을 비롯해 그 목록에 든 기능이 전부 꺼짐 |
| Code Mode 를 켠 채로 씀 | 파일 전송은 안 되지만 툴 호출 방식 자체가 바뀜 |
| `disableClaudeAiConnectors` 나 `deniedMcpServers` 로 커넥터를 막음 | 그 커넥터의 툴 전체가 사라짐 |

**프라이버시 변수를 기능 스위치로 쓰게 되는 구조임.** 파일이 나가는 것만 막고 싶은데 끌 수 있는 것은 텔레메트리라서, 전용 키가 생기기 전까지는 커넥터를 안 붙이는 쪽이 현실적인 선택임.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [작업 디렉터리 밖 쓰기 차단](./2026-10-30-working-directory-write-block.md) | 같은 경로 울타리가 이번엔 업로드 쪽에 섬. 그 문서의 결론대로 울타리는 모드 위에 얹히지만, 예외가 "사용자가 직접 들인 파일" 이라 `/add-dir` 요청이 우회로가 됨 |
| [권한 우회 수정 13건](./2026-10-22-claude-code-permission-bypass-fixes.md) | 그 묶음 직후 v2.1.316 이 고친 것이 바로 업로드에서 울타리가 어긋난 건이었음 |
| [MCP 2026-07-28 스테이트리스 개정](../infra/2026-07-28-mcp-stateless-spec.md) | 파일 전송이 그 개정판을 최소 요건으로 요구함. 개정판 채택이 기능 게이트로 쓰인 첫 사례 |
| [Claude 를 제품 전반에서 가두기](./2026-05-25-containing-claude-across-products.md) | 파일이 Anthropic 서버를 경유하고 안전 스캔용 임시 사본이 남는다는 서술이 그 문서의 격리 모델과 바로 걸림 |

## 짚어야 할 것

- **베타인지 정식인지가 문서마다 다름.** 체인지로그는 "Generally available" 로 적는데, Claude Code MCP 문서는 같은 날짜 기준으로 **"File transfers are in beta and have these requirements"** 라고 적음. Claude Code on the web 의 지원 여부도 체인지로그(제외)와 지원 문서(저장만, 베타)가 어긋남. 어느 쪽이 최신인지는 **확인할 수 없었음**
- **버전 서술도 어긋남.** 릴리스 노트는 **v2.1.354(2026-12-21)** 에 "Added" 로 적는데 MCP 문서의 최소 버전은 **v2.1.333(2026-11-30)** 임. v2.1.333 릴리스 노트에는 커넥터 파일 전송 항목이 없음(`gh api` 로 확인). 피처 플래그로 나중에 열린 것으로 보이지만 그렇게 적은 문서는 못 찾았음
- **지원 문서는 500MB, MCP 문서는 499 MiB 로 적음.** 같은 한도를 단위만 달리 적은 것인지 서로 다른 값인지는 확인할 수 없었음. 올리기 8개(Claude Code)와 확장 한도 10개도 같은 식으로 어긋나 있음
- **다운로드는 프롬프트 인젝션 경로임.** 지원 문서 자신이 **"A file from an app can contain text written to mislead Claude. Connect only apps you trust."** 라고 적어 둠. 내려받은 파일 안의 지시문은 데이터로만 취급해야 하고, 그 파일을 에이전트에게 바로 읽히는 흐름은 신뢰 경계를 건너는 것임
- **파일이 Anthropic 서버를 경유함.** 보낸 파일의 임시 암호화 사본이 남고, 일부 이미지·영상은 안전 스캔용 사본이 따로 남음. **대화나 세션을 지워도 스캔 사본은 안 지워지고, 보통 2주 안에 삭제**된다고 적혀 있음
- **Google Drive·Gmail·Microsoft 365 는 이 체계 밖임.** 업로드 토글로 막을 수 없고 첫 전송 프롬프트도 뜨지 않음. 세 서비스로 나가는 파일은 다른 경로로 센다는 뜻임
- 1회 프롬프트의 범위가 **커넥터 단위에 영구**라는 점. 문서가 **"That includes files sent in later sessions on the same computer"** 라고 명시함. 승인 이력을 되돌리는 방법은 문서에서 찾지 못했음

## 유효기간

**2026-12-29 확인 기준이고 Claude Code 최신 릴리스는 2.1.358(2026-12-24)** 임. 이 릴리스는 하루에 한두 개씩 나오므로 버전 번호는 읽는 시점에 이미 낡았다고 보는 게 맞음. 다시 볼 때 확인할 것 넷. **파일 전송만 끄는 설정 키가 생겼는지**(생기면 위 표의 세 우회 방법이 전부 필요 없어짐), **MCP 문서의 베타 문언이 떨어져 체인지로그와 맞춰졌는지**, **`io.modelcontextprotocol/files` 확장이 실험 딱지를 벗고 MCP 개정판에 들어갔는지**, 그리고 **`connector-downloads` 의 30일 보존이 설정 가능해졌는지**. 셋째가 가장 크게 움직일 자리고, 신호는 [확장 명세 저장소](https://github.com/modelcontextprotocol/experimental-ext-file-uploads)에 버전 태그가 붙는 것임.
