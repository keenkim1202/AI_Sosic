---
title: Claude 계정으로 로그인, 신원만 받고 Claude 사용 권한은 받지 않는 OIDC 경로
source: https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude
author: Anthropic
published: 2026-12-16
collected: 2026-12-17
tags: [claude, anthropic, oauth, ios, privacy, compliance]
---

출처: [Let people sign in with Claude](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude) · [Sign-in scopes, tokens, and claims](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims) · [Set up and publish your sign-in app](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-setup) · [How to sign users in](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-flow) · [OAuth endpoints and parameters](https://platform.claude.com/docs/en/manage-claude/oauth-apps/endpoints-and-parameters) · [API 릴리스 노트 2026-12-16](https://platform.claude.com/docs/en/release-notes/api) (전부 **2026-12-17 확인**)

## 요약

**2026-12-16 에 "Sign in with Claude" 가 베타로 열렸고, 콘솔에서 접근 요청 없이 앱을 만들 수 있게 됐음.** Claude 사용자가 내 앱에 자기 Claude 계정으로 가입·로그인하는 경로이고, 규격은 **PKCE 를 쓰는 OIDC authorization code 플로**에 Anthropic 이 OpenID provider 로 서는 형태임. 받는 것은 **이름과 이메일, 그리고 앱마다 다른 `sub`** 까지이고, 문서가 범위를 직접 못 박아 둠. "Approving the sign-in doesn't let your app use Claude on the user's behalf or bill them." 즉 **이걸로 사용자 몫 Claude 호출이 열리지도, 과금이 넘어가지도 않음.** 그건 Linked billing 이라는 별개 기능이라고 같은 페이지가 적음.

iOS 쪽에서 먼저 걸리는 것은 기능이 아니라 **리다이렉트 URI 와 플로 위치** 둘임. 등록 가능한 URI 는 **HTTPS 뿐**이고(로컬 개발용 `localhost`·`127.0.0.1`·`[::1]` 만 HTTP 허용) 프래그먼트 금지에 **앱당 10개**까지라, `myapp://` 커스텀 스킴을 끼울 자리가 없음. 모바일 앱은 **자기 앱을 여는 HTTPS URI**, 즉 Universal Link 를 써야 함. 그리고 문서가 **백엔드에서 콜백을 받아 앱에 결과를 전달하는 구조(폴링 포함)를 하지 말라고 명시함.** 이유가 한 줄로 적혀 있음. "A matching `state` doesn't show who approved." 마지막으로 **베타 서비스 경고가 다섯 페이지 전부에 붙어 있고 프로덕션에 안 맞을 수 있다고 적혀 있음.**

## 신원·과금·앱 증명 셋을 갈라 둬야 함

이 저장소에 이미 들어와 있는 두 경로와 나란히 두면 역할이 겹치지 않는 게 보임.

| 장치 | 무엇을 증명하나 | 무엇이 안 되나 |
|---|---|---|
| **Sign in with Claude** (이 문서) | 사람. ID 토큰의 `sub`·`email`·`name` | Claude 호출도 과금도 안 열림. 조직도 필요 없음(로그인 스코프만 쓸 때) |
| **Linked billing** | 고객 조직의 과금 동의 | 별개 기능이고 confidential client 만 붙일 수 있음 |
| **App Attest**([Claude for Foundation Models](../agents/2026-10-25-claude-for-foundation-models.md)) | 앱 빌드. 기기별 1시간 토큰 | 사람을 식별하지 않음. 문서 표현으로 "They carry no end-user identity" |

그래서 **온디바이스 키 없이 Claude 를 부르는 iOS 앱이 사용자별 한도를 걸고 싶었던 자리**에 이번 것이 그대로 들어오지는 않음. App Attest 토큰에 사용자 신원이 없다는 숙제는 앱이 자기 계정 체계를 갖는 것으로 푸는 것이고, 이번 기능은 **그 계정 체계의 로그인 수단 하나**가 늘어난 것에 가까움. 둘을 합치면 "앱은 App Attest 로 증명하고, 사람은 Claude 계정으로 식별"이 되지만 두 토큰은 서로 무관하게 발급되므로 연결은 앱 몫임.

## 플로와 클라이언트 타입

discovery 문서는 `https://identity.anthropic.com/users/.well-known/openid-configuration` 이고, 서명 키는 하드코딩하지 말고 `jwks_uri` 에서 받으라고 적혀 있음. 엔드포인트는 전부 `auth.claude.com` 이지만 **`iss` 는 `https://identity.anthropic.com/users` 로 호스트가 다름**(RFC 9207). 콜백에서 `state` 와 함께 이것도 확인하라고 문서가 요구함.

클라이언트 타입이 설계를 가름.

| 앱 모양 | 타입 | 코드 교환 위치 |
|---|---|---|
| 백엔드 있음 | confidential. 클라이언트 시크릿 또는 identity provider 가 서명한 client assertion | 백엔드 |
| 백엔드 없는 모바일·데스크톱·CLI | public. 자격증명을 아예 안 보냄 | 앱 안 |
| 브라우저 전용 | **백엔드를 붙이고 confidential 로.** 토큰 엔드포인트가 CORS 를 지원하지 않음 | 백엔드 |

public client 로 가면 앱 바이너리에 시크릿을 넣을 일이 없는 대신, **ID 토큰 검증(서명·`iss`·`aud`·`exp`·`nonce`)을 앱 안에서 해야 함.** 서명 알고리즘 기본값이 **ES256** 이고 이건 OIDC 기본값 RS256 과 다른 지점이라 문서가 표준 예외로 따로 적어 뒀음. 라이브러리에 **내 앱이 쓰는 알고리즘 하나만 허용**시키라는 지시도 붙어 있음. 콘솔에서 RS256 으로 전환할 수 있고, 전환 후에는 예전에 로그인한 사용자의 갱신분도 새 알고리즘으로 옴.

## 모바일에서 틀리기 쉬운 자리

문서의 "If an app waits for the sign-in's result" 절이 이 저장소 주인에게 제일 직접 걸림. 요지는 **로그인을 시작한 기기에서 끝내라**임.

- **백엔드가 콜백을 받아 대기 중인 앱에 결과를 넘기는 구조 금지.** 누구나 로그인을 시작해 그 링크를 남에게 보내고, 상대가 승인하면 **그 사람으로 로그인된 세션을 자기가 받을 수 있음**
- 모바일 앱은 **자기 앱을 여는 HTTPS 리다이렉트 URI** 를 씀. 그 URI 가 앱 대신 브라우저에서 열렸다면 **그 서버는 코드를 버리고 에러 페이지로 보내야 함**
- `state`·`nonce`·code verifier 를 **앱 안에서 만들고 앱 안에 저장**. confidential client 라면 코드·verifier·`nonce`·리다이렉트 URI 를 백엔드로 보내 교환하고, **세션은 쿠키가 아니라 응답 본문으로** 돌려받음
- **콜백 URL 이나 코드를 사람이 앱에 붙여넣게 하지 말 것.** 챗봇처럼 콜백이 시작한 기기에 닿지 못하는 자리에서는 로그인을 시작하지 말라고도 적혀 있음

로컬 리다이렉트(`http://localhost:*/callback` 처럼 포트에 별표를 등록하는 것)는 **데스크톱·CLI 전용**이고 모바일 경로가 아님. iOS 앱 하나만 보면 결국 **associated domains 를 붙인 Universal Link 한 개를 등록하고, 같은 경로에 브라우저로 들어온 요청을 코드 폐기로 처리하는 서버를 함께 두는 것**이 최소 구성임.

## 토큰과 수명

| 항목 | 값 |
|---|---|
| ID 토큰 | 발급 **10분** 뒤 만료. 로그인에서 사람을 식별하는 유일한 필드 |
| `access_token` | 최대 **1시간**. 문서가 "Sign-in doesn't use it" 이라고 적음 |
| `refresh_token` | 코드 교환 시점부터 **최대 1년**. 갱신해도 연장되지 않음 |
| authorization code | **5분**, 1회용 |
| PAR `request_uri` | **10분**, 1회용 |

`refresh_token` 은 `offline_access` 를 요청하고 앱의 **Permissions 탭에서 Offline access 를 켜 둔** 경우에만 옴. 갱신 규칙에 운영에서 밟기 쉬운 것이 셋 있음. **갱신 응답의 새 토큰이 옛 토큰을 유예 없이 대체하고**, **동시에 두 번 보내면 최신 토큰까지 끊길 수 있으며**, **응답이 없거나 429·5xx 면 같은 토큰으로 재시도**하라는 것임(이미 처리됐다면 `invalid_grant` 가 오고 그때는 다시 로그인). 그리고 **같은 사람이 다른 기기에서 새로 로그인하면 이전 토큰이 끊길 수 있음.** 조건이 붙는데, 두 로그인 모두 `offline_access` 이고 로그인 스코프만 쓸 때임.

스코프는 `openid`, `email`, `profile`, `offline_access` 넷이고 새 앱은 앞의 셋이 켜진 채로 시작함. **로그인 스코프만 쓰고 `connection_type` 이 없으면 승인 화면이 조직을 고르라고 하지 않음.** `user_profile_id`·`connection_type`·`connection_auth_target` 은 로그인에서 쓰지 않으므로 빼라고 적혀 있고, **`prompt=login` 과 `max_age` 로는 재인증을 강제할 수 없음.** 마지막 인증 시점은 `auth_time` 클레임으로 읽는 것이 유일한 길임.

## 계정을 잇는 규칙

문서가 계정 연결을 꽤 조심스럽게 규정해 둠. 요약하면 **`sub` 로 찾고, 이메일로는 함부로 잇지 말 것**임.

- **`sub` 는 앱마다 다름(pairwise).** 같은 사람이라도 내 테스트 앱과 프로덕션 앱이 서로 다른 값을 받음. 그래서 문서가 경고를 따로 붙여 뒀음. 통합의 수명 동안 **프로덕션 앱 하나로 유지할 것.** 값은 최대 255자 ASCII 불투명 문자열이고 파싱하지 말라고 적혀 있음
- **`email_verified` 는 `true` 아니면 아예 없음. `false` 가 오지 않음.** 없으면 미검증으로 취급해야 하고, 그 상태에서 같은 이메일을 가진 기존 계정을 찾았다면 **브라우저가 이미 로그인돼 있어도 한 번 로그인시켜 소유를 증명**받으라고 함
- 이메일 비교 절차까지 규정돼 있음. **A부터 Z 까지만 소문자로 바꾸고**(내장 소문자 변환은 다른 글자까지 바꿀 수 있어서), **점 제거나 `+` 뒤 절단 없이 전체를 비교**. 인증 라이브러리가 이메일로 계정을 잇게 두지 말라는 문장도 있음
- **`email` 이 Apple 릴레이 주소(`privaterelay.appleid.com`, `private.icloud.com`)일 수 있음.** 보낸 메일이 안 닿을 수 있으니 연락용 주소를 따로 물으라고 적혀 있음. Sign in with Apple 을 이미 붙여 본 쪽이면 익숙한 함정이고 같은 처리가 필요함
- `amr` 은 값 하나짜리 배열이고 `otp`(메일 링크·코드·조직 초대)와 `fed`(Google·Apple·Microsoft·SSO) 둘임

## 공개까지 밟는 단계

| 단계 | 내용 |
|---|---|
| 조직 | **1st party Claude API(`api.anthropic.com`) 조직**에 Admin 권한. 클라우드 플랫폼만 쓰는 조직이면 별도 조직을 만들어야 함 |
| 테스트 | **테스트 사용자 최대 10명.** 목록 밖 사람은 테스트 중이라는 메시지를 보고, 앱은 `access_denied` 를 받음 |
| 도메인 증명 | 홈페이지가 **내 소유 도메인**이어야 함(호스팅 공용 도메인 불가). TXT 레코드 반영에 **최대 48시간** |
| 심사 | 제출하면 **In review**. 승인되면 Active, 거절되면 테스트 사용자만 로그인 가능 |
| 조직 한정 | **Who can link 를 내 조직으로 두면 심사 없이 Active.** 나중에 전체 공개로 바꾸면 승인 전까지 구성원 로그인이 막힐 수 있음 |

살아 있는 앱을 바꿀 때가 더 성가심. **이름·로고·홈페이지·리다이렉트 URI 변경은 즉시 저장되면서 앱을 다시 심사로 보냄.** 심사 중에는 보통 로그인이 되지만 앱 이름과 로고 자리에 **홈페이지 호스트명이 대신 보임.** 그리고 다음 중 하나면 테스트 사용자만 로그인됨. **홈페이지 호스트명을 바꿨을 때**(`www.` 같은 서브도메인 추가 포함, 되돌려도 해제되지 않음), **호스트명에 `claude` 나 `anthropic` 이 들어가거나 흉내 낼 때**, 그리고 **Anthropic 이 거절했거나 14일 안에 승인하지 않았을 때**(다시 바꿔도 14일은 재시작되지 않음). 즉 **홈페이지 호스트명은 공개 전에 확정해야 하는 값**임.

EU 기본 워크스페이스인 조직은 **콘솔에서 심사 제출 자체가 안 되고** 지원팀 문의로 돌려져 있음.

## iOS 앱이면 지금 할 것

1. **커스텀 스킴 전제의 OAuth 코드가 있으면 못 씀.** associated domains 와 Universal Link 를 먼저 붙이고, 같은 URL 로 브라우저가 들어왔을 때 코드를 버리는 서버 경로를 같이 만들 것
2. **백엔드가 있으면 confidential, 없으면 public 으로 고르되 중간 형태를 만들지 말 것.** 백엔드가 콜백을 받고 앱이 결과를 기다리는 구조가 정확히 문서가 금지한 모양임
3. **다른 로그인 수단을 반드시 남길 것.** Claude Enterprise 조직 구성원 중 일부는 **승인 자체를 할 수 없고**, 전에 그 방식으로 가입했던 사람도 그렇게 될 수 있음. 사용자가 Claude 계정을 지워도 **Anthropic 이 앱에 알려주지 않음**
4. **앱을 하나만 만들 것.** `sub` 가 앱마다 달라서 테스트용과 출시용을 따로 쓰면 같은 사람이 계정 둘을 갖게 됨
5. **개인정보처리방침을 먼저 손볼 것.** Linked Identity Terms 2조가 Sign-In Data 를 다루는 방침 유지와, 계정 종료·요청 뒤 **30일 안 삭제**를 요구함(법이 보관을 요구하는 경우 제외)
6. **커넥터 쪽 유입은 기대치를 낮출 것.** Claude 모바일 앱 사용자와 Enterprise 조직 구성원에게는 커넥터 추가 시 뜨는 **Continue with Claude 대화상자가 아예 안 보임**

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude for Foundation Models](../agents/2026-10-25-claude-for-foundation-models.md) | App Attest 토큰에 최종 사용자 신원이 없다는 그 문서의 숙제와 정확히 짝. 앱 증명과 사람 식별이 다른 장치로 갈려 있고, 둘을 잇는 건 앱 몫임 |
| [User Profiles](./2026-10-20-user-profiles-end-customer-attribution.md) | 로그인 요청에서는 `user_profile_id` 를 빼라고 적혀 있음. 귀속 단위 선언(프로필)과 신원 증명(ID 토큰)이 다른 층이라는 것이 두 문서에서 같은 모양으로 나옴 |
| [MCP 2026-06-18 스펙](../infra/2026-07-28-mcp-stateless-spec.md) | 그 문서가 정리한 에이전트 신원·위임 로드맵의 다른 쪽 끝. 여기서는 Anthropic 이 OpenID provider 로 서고, client assertion 은 **내 identity provider** 가 서명함 |

## 짚어야 할 것

- **베타 서비스임.** 다섯 페이지 전부 머리에 같은 경고가 붙어 있고 "It might not be suitable for production use" 까지 적혀 있음. 엔드포인트·파라미터·동작이 베타 동안 바뀔 수 있다는 전제로 붙여야 함
- **이것만으로 사용자 몫 Claude 호출이 열린다고 읽으면 안 됨.** 문서 문언이 과금도 대리 호출도 아니라고 명시함. 사용자의 Claude 구독으로 추론 비용을 넘기는 것은 Linked billing 쪽이고 **confidential client 만 붙일 수 있음**
- **ES256 기본값은 OIDC 기본과 다름.** 라이브러리 기본 설정에 맡기면 조용히 어긋날 수 있는 자리라 문서가 표준 예외로 따로 적어 뒀음
- **갱신 ID 토큰에는 `nonce`·`auth_time`·`email_verified`·`amr` 이 없음.** 로그인 시점에 이메일과 검증 여부를 저장해 두고 갱신 뒤 주소를 비교하라는 절차가 문서에 있음. 주소가 달라졌으면 미검증으로 취급해야 함
- **심사 기준과 기간이 공개돼 있지 않음.** 확인한 것은 결과를 보통 제출자에게 메일로 알린다는 것과, **14일 안에 승인되지 않으면 테스트 사용자만 로그인된다**는 것까지임. 평균 소요나 거절 사유 목록은 **확인할 수 없었음**
- **베타 헤더가 필요한지 확인할 수 없었음.** `auth.claude.com` 호출은 Messages API 와 별개 호스트이고 문서에 `anthropic-beta` 서술이 없음. 릴리스 노트도 베타라고만 적음
- **SDK 가 없음.** 문서가 "No SDK covers `auth.claude.com`" 이라고 직접 적고 예제를 전부 HTTP 호출로 둠. Swift 예제는 없고 cURL·Python·TypeScript·C#·Go 계열만 있음. 즉 iOS 쪽은 **JWT 검증 라이브러리를 직접 고르는 일부터** 시작임
- **가격·레이트 리밋 서술이 없음.** 로그인 자체에 과금이 붙는지, 승인 요청에 한도가 있는지는 이 페이지들에 없고 **확인할 수 없었음**

## 유효기간

**2026-12-17 확인 기준이고 기능은 2026-12-16 베타 시작임.** 베타 초기라 파라미터와 콘솔 화면이 움직일 자리임. 다시 볼 때는 [API 릴리스 노트](https://platform.claude.com/docs/en/release-notes/api)에서 sign-in 항목이 더 붙었는지부터 보고, 확인할 것 셋. **베타를 벗어났는지**, **모바일용 리다이렉트에 커스텀 스킴이나 플랫폼별 가이드가 추가됐는지**(지금은 HTTPS 만이고 iOS 쪽 문서가 따로 없음), 그리고 **심사 소요나 거절 사유가 문서에 적혔는지.** 두 번째가 이 저장소 주인에게 직접 걸리는 항목임. 수명 값들(ID 토큰 10분, 코드 5분, 리프레시 1년)은 표를 고치려 들지 말고 [OAuth endpoints and parameters](https://platform.claude.com/docs/en/manage-claude/oauth-apps/endpoints-and-parameters)의 Lifetimes 절에서 새로 받는 편이 나음.
