---
title: Claude Code 바이너리가 AOT 컴파일로 바뀜, 시작 조건이 생기고 mod 코드에서 JIT 가 빠졌음
source: https://code.claude.com/docs/en/release-notes
author: Anthropic
published: 2026-12-07
collected: 2026-12-08
tags: [claude-code, plugins, tooling, harness, macos, ci, migration]
---

출처: [Claude Code release notes](https://code.claude.com/docs/en/release-notes) (v2.1.339, **2026-12-07**) · 같은 본문을 `gh api repos/anthropics/claude-code/releases/tags/v2.1.339` 로 받아 대조 · [Mods reference 의 Limits 표](https://code.claude.com/docs/en/plugins/mods/reference#limits) · [Advanced setup 의 System requirements](https://code.claude.com/docs/en/setup#system-requirements) · [Troubleshoot installation and login](https://code.claude.com/docs/en/troubleshoot-install) (전부 **2026-12-08 확인**)

## 요약

v2.1.339 가 **모든 플랫폼의 바이너리를 ahead-of-time 컴파일로 바꿨음.** 기능 변경이 아니라 배포물 자체가 바뀐 것이고, 그래서 눈에 보이는 결과가 두 갈래로 나옴. 첫째, **시작 자체가 실패할 수 있는 조건이 새로 생겼음.** Linux·macOS 에서 **스택 한도가 최소 540 KB** 필요하고, Linux 는 **`vm.overcommit_memory=2`** 이거나 **`ulimit -d` 가 7 GB 미만인 일부 값**이거나 **x64 를 Rosetta 로 캐시를 켠 채 돌릴 때** 못 뜰 수 있음. 둘째, **mod 의 자기 코드가 JIT 없이 돌게 됐고 릴리스 노트가 "heavy computation takes longer" 라고 직접 적었음.** mod 훅의 시간 한도는 그대로라서, 느려진 쪽은 코드이고 한도는 안 움직였음. 덤으로 **`BUN_INSPECT` 와 대부분의 `BUN_OPTIONS` 플래그를 이제 무시함.**

이 세 줄 중 **공식 문서에 반영된 것은 2026-12-08 확인 기준 하나도 없음.** 시스템 요구사항 페이지도, 설치 트러블슈팅 페이지도 스택 한도·overcommit·Rosetta 를 언급하지 않음. 즉 지금 이 사실들의 1차 출처는 릴리스 노트 한 줄씩뿐임.

## 바뀐 것

| 항목 | 릴리스 노트가 적은 것 |
|---|---|
| 빌드 방식 | 모든 플랫폼 바이너리를 **ahead-of-time 컴파일**로 변경 |
| 무시되는 환경변수 | **`BUN_INSPECT`** 와 **대부분의 `BUN_OPTIONS`** 플래그 |
| 스택 한도 | **Linux·macOS 에서 최소 540 KB** 필요 |
| Linux 시작 조건 | **`vm.overcommit_memory=2`**, **`ulimit -d` 가 7 GB 미만인 일부 값**, **x64 를 Rosetta 로 캐시를 켠 채 실행** 중 하나면 못 뜰 수 있음 |
| mod 실행 | mod 의 **자기 코드가 JIT 없이** 돌아서 무거운 계산이 더 오래 걸림 |
| 메모리 | 파일이 아주 많은 폴더(홈 폴더 등)에서 **메모리 사용 개선** |

표의 값은 전부 v2.1.339 릴리스 노트 문언이고, 이 문서가 재측정한 수치는 없음.

## 시작이 실패할 수 있는 자리

세 조건이 다 **개인 데스크톱 셸보다 컨테이너·CI 쪽에 걸리는 종류**임. 한도를 직접 적어 넣는 쪽이 거기이기 때문임.

- **스택 한도 540 KB.** 기본값을 건드리지 않은 셸은 이 밑으로 내려가지 않음. 걸릴 자리는 `ulimit -s` 를 명시적으로 낮춰 둔 래퍼 스크립트와 베이스 이미지임. 에이전트를 CI 컨테이너 안에서 돌리고 있으면 여기부터 봐야 함
- **`vm.overcommit_memory=2`.** 호스트 커널 설정이라 세션 쪽에서 고칠 수 없음. 메모리 오버커밋을 끄는 운영 관례가 있는 서버에서 Claude Code 를 돌리는 구성이면 이번 업데이트가 조용히 기동 실패로 바뀜
- **x64 + Rosetta + 캐시.** Apple Silicon 맥에서 x64 Linux 이미지를 Rosetta 번역으로 돌리는 구성이 정확히 이 자리임. 릴리스 노트는 **조건만 적고 해결책은 적지 않았음.** 방향은 arm64 이미지로 옮기는 것이지만 그건 이 문서의 판단이고 문서에 적힌 권고가 아님

기억해 둘 실패 모양이 하나 더 있음. 같은 릴리스가 **암호화된 Linux 홈 폴더에서 프로젝트 경로가 길 때 대화가 저장되지 않던 문제**를 고쳤음. 즉 이 릴리스는 "환경이 평범하지 않으면 조용히 깨지던 자리" 를 양쪽에서 건드린 릴리스임.

## mod 를 쓰고 있으면

[Claude Code Mods](./2026-10-04-claude-code-mods.md)에 정리해 둔 대로 mod 는 Claude Code 프로세스 안에서 도는 함수임. 그 함수에서 JIT 가 빠졌고, 반대쪽의 시간 한도는 Mods reference 가 숫자로 박아 둔 그대로임.

| 한도 | 값 |
|---|---|
| 훅 하나의 자기 실행 시간(한 이벤트) | **10초**, 단 `prompt.edit` 훅은 **50밀리초** |
| 한 키 입력에 대한 모든 `ui.key` 훅 합계 | **50밀리초** (mods API 호출 포함) |
| `.catch` 핸들러 | **1초** |
| `ui.render` 가 mods API 호출을 기다리는 시간 | **30초** (`plugin.register` 는 10초) |
| `session.end` 훅 전체 | **1.5초** (SessionEnd 훅 예산을 안 바꿨을 때) |

여기서 중요한 것은 초과했을 때의 동작임. Mods reference 는 **시간 한도를 넘긴 훅을 Claude Code 가 건너뛴다**고 적어 둠. 에러가 아니고 건너뜀임. 그래서 **JIT 제거가 가장 먼저 드러날 자리는 50밀리초 칸 둘**, 즉 `prompt.edit` 훅과 `ui.key` 훅이고, 증상은 "mod 가 아무것도 안 하는 것처럼 보임" 으로 나옴.

단 분명히 해 둘 것. **이 인과는 릴리스 노트와 레퍼런스 두 문서를 겹쳐 읽은 추론이고 측정값이 아님.** 릴리스 노트는 느려진다고만 적었고 몇 배인지 적지 않았음. 어느 훅이 실제로 한도를 넘는지는 각자 `claude plugin test` 로 재는 수밖에 없음.

같은 릴리스가 mod 쪽에 더해 준 것도 있음. **`$.model.complete` 와 `$.model.stream` 에 `messages`, `tools`, 그리고 `from` 옵션이 붙었고 `from` 은 캐시된 프리픽스에서 대화를 이어감.** mod 안에서 모델을 부르는 비용 설계가 달라지는 항목이라, 캐시가 토큰 prefix 단위라는 것부터 짚은 [Prompt Caching In Agents](./2026-07-22-prompt-caching-in-agents.md)와 같이 읽을 자리임.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude Code Mods](./2026-10-04-claude-code-mods.md) | mod 가 프로세스 안에서 도는 함수라는 것. 그 함수의 실행 환경이 이번에 바뀜 |
| [Prompt Caching In Agents](./2026-07-22-prompt-caching-in-agents.md) | 캐시가 토큰 prefix 단위라는 것. `$.model.*` 의 `from` 이 그 프리픽스를 이어 씀 |
| [Claude Code 의 effort 결정 순서](../practices/2026-10-27-claude-code-effort-resolution.md) | 버전 번호가 하루에 한두 개씩 올라가는 제품이라 표를 고치지 말고 다시 받으라는 태도. 이 문서도 같음 |
| [작업 디렉터리 밖 쓰기 차단](../security/2026-10-30-working-directory-write-block.md) | 설정 키가 릴리스 노트에만 있고 설정 레퍼런스에는 아직 없던 사례. 이번 셋도 같은 상태임 |

## 짚어야 할 것

- **공식 문서 미반영.** Advanced setup 의 System requirements 는 2026-12-08 확인 기준 `macOS 13.0+` 과 `4 GB+ RAM` 까지만 적고 스택 한도·overcommit·Rosetta 를 언급하지 않음. Troubleshoot installation 쪽도 같음. 그 페이지에 있는 기동 실패 항목은 네트워크 스토리지에서 실행 파일을 읽지 못해 나는 `Bus error` 한 건뿐임
- **"일부 값" 이 뭔지 안 적혀 있음.** `ulimit -d` 는 7 GB 미만의 **어떤** 값에서 실패하는지가 범위로만 적혀 있고 경계가 없음. 즉 이 조건은 사전 점검용 체크리스트로 쓸 수 없고, 업데이트 후 안 뜨면 의심할 목록으로만 쓰는 게 맞음
- **`BUN_OPTIONS` 중 "대부분" 이 어느 것인지도 안 적혀 있음.** 이 변수로 런타임 동작을 조정해 두고 있었으면 조용히 무시되는 쪽으로 바뀜. 무시된다는 로그가 나오는지는 확인할 수 없었음
- **AOT 전환의 이유는 릴리스 노트에 없음.** 기동 시간이나 메모리에 대한 수치도 없음. 같은 줄에 붙은 메모리 개선 항목과 같은 원인인지도 문서에서 확인되지 않음
- 이 문서는 **릴리스 노트 문언과 Mods reference 의 공개 한도표만으로 쓴 것임.** 실제로 어느 환경에서 못 뜨는지, mod 코드가 몇 배 느려지는지는 재지 않았음

## 유효기간

**2026-12-08 확인 기준이고 v2.1.339 시점임.** 이 릴리스는 하루에 한두 개씩 나오므로 버전 번호는 읽는 시점에 이미 낡았다고 보는 게 맞음. 다시 볼 때 확인할 것 셋. **System requirements 에 스택 한도와 Linux 조건이 올라갔는지**(올라가면 위 "일부 값" 유보가 풀릴 자리임), **무시되는 `BUN_OPTIONS` 목록이 환경변수 문서에 적혔는지**, 그리고 **Mods reference 의 Limits 표가 JIT 제거를 반영해 완화됐는지**. 셋째가 가장 값어치 있는 신호인데, 한도를 그대로 두는 쪽이면 50밀리초 칸 둘은 mod 작성자가 알아서 피해야 하는 자리로 남음. 버전별 변경은 `gh api repos/anthropics/claude-code/releases` 로 받아 `compiled ahead of time`·`JIT`·`ulimit` 줄만 훑어도 대부분 잡힘.
