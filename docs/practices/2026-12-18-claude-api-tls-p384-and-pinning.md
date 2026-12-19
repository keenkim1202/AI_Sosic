---
title: Claude API 인증서가 P-384 로 바뀜, 앱에 박아둔 핀과 TLS 1.2 설정부터 확인할 것
source: https://platform.claude.com/docs/en/release-notes/api
author: Anthropic
published: 2026-12-18
collected: 2026-12-19
tags: [anthropic, claude, api, ios, swift, migration]
---

출처: [Claude API 릴리스 노트, 2026-12-18 항목](https://platform.claude.com/docs/en/release-notes/api) · [TLS handshake errors](https://platform.claude.com/docs/en/api/errors#tls-handshake-errors) · [Identity Pinning: How to configure server certificates for your app (Apple)](https://developer.apple.com/news/?id=g9ejcf8y) (문서 셋은 **2026-12-19 확인**. 이 문서의 인증서 측정값은 전부 같은 날 `openssl s_client` 3.5.5 로 직접 받은 것임)

## 요약

**2026-12-18 Claude API 릴리스 노트에 TLS 항목이 올라왔음.** `api.anthropic.com`, `platform.claude.com`, `claude.ai` 의 인증서가 **P-384 키**로 바뀌는 중이고, 공지가 개발자에게 시키는 것은 둘임. **클라이언트와 프록시가 P-384 를 지원하는지 지금 확인할 것**, 그리고 **leaf 또는 중간 인증서에 걸어둔 핀을 제거할 것.** TLS 1.2 를 P-384 없이 쓰는 클라이언트는 **TLS 1.3 을 켜거나 `secp384r1` 을 켜야** 하고, **Claude API 는 장래에 TLS 1.3 을 요구할 예정**이라고 적혀 있음.

iOS 앱 입장에서 이게 평범한 인프라 공지가 아닌 이유는 **ATS 의 `NSPinnedDomains` 가 Info.plist 에 들어 있다**는 점임. 핀은 **SPKI 의 SHA-256 해시**라서 서버 키의 곡선이 바뀌면 해시가 바뀌고, Apple 문서가 그 경우 **앱이 연결을 거부한다**고 직접 적어 둠. 서버 쪽 키 교체 하나가 출시된 앱을 끊고, 고치려면 **빌드를 새로 올려 심사를 통과시켜야** 함. 지금 고칠 수 있는 창이 열려 있다는 게 이 공지의 전부임.

**2026-12-19 기준으로 세 호스트의 leaf 는 아직 P-256 이고, 공지가 테스트용으로 지목한 `code.claude.com` 만 P-384 임.** 즉 전환이 아직 안 왔고 지금은 점검 구간임. 그리고 **전환 날짜도, TLS 1.3 을 요구하는 시점도, 새 SPKI 해시도 공개돼 있지 않음.** 그래서 핀을 갱신하는 선택지가 없고 제거밖에 없음.

## 공지가 적은 것

에러 페이지의 `TLS handshake errors` 절 전문임. 길이가 두 문단뿐이라 그대로 옮김.

> "The certificates for `api.anthropic.com`, `platform.claude.com`, and `claude.ai` are changing to P-384 keys. Most clients need no changes. Check now that your client or proxy supports P-384, and remove any leaf or intermediate certificate pins."

> "Request `https://code.claude.com/docs`, which uses P-384, with the same client, proxy, and TLS settings that you use for Claude. If the handshake fails with an error such as `wrong curve`, enable TLS 1.3 (recommended) or the P-384 curve (`secp384r1`). The Claude API will require TLS 1.3 in the future."

읽을 때 중요한 단어가 둘임. **"changing"** 은 현재진행이고 완료가 아님. 그리고 핀 제거 대상으로 적힌 것이 **"leaf or intermediate"** 이지 루트가 아님. 루트를 해시해 둔 쪽은 공지 문언만으로는 자기가 대상인지 알 수 없음.

## 2026-12-19 기준 실제 인증서

공지가 "바뀌는 중"이라고만 적어서 지금 무엇이 서 있는지는 직접 받아 봐야 함. `openssl s_client -showcerts` 로 체인 전체를 받아 키 파라미터만 추린 값임.

| 호스트 | leaf 키 | 체인 | 발급자 계열 |
|---|---|---|---|
| `api.anthropic.com` | **P-256** | `WE1`(P-256) → `GTS Root R4`(P-384) | Google Trust Services |
| `platform.claude.com` | **P-256** | `YE2`(P-384) → `Root YE`(P-384) → `ISRG Root X2`(P-384) | Let's Encrypt |
| `claude.ai` | **P-256** | `YE2`(P-384) → `Root YE`(P-384) → `ISRG Root X2`(P-384) | Let's Encrypt |
| `code.claude.com` | **P-384** | `YE2`(P-384) → `Root YE`(P-384) → `ISRG Root X2`(P-384) | Let's Encrypt |

여기서 두 가지가 보임.

**첫째, 공지 대상 세 호스트는 전부 아직 P-256 임.** 전환 전이고, 전환이 언제 오는지는 공지에 없음. 반대로 `code.claude.com` 은 이미 P-384 라서 테스트 대상으로 지목된 것임. 테스트가 되는 이유가 "P-384 를 쓰는 다른 호스트"라는 것뿐이므로, **이 호스트의 키가 나중에 또 바뀌면 테스트 자체가 무의미해짐.**

**둘째, `api.anthropic.com` 만 CA 계열이 다름.** Messages API 가 사는 호스트는 Google Trust Services 고, 콘솔과 claude.ai 는 Let's Encrypt 임. 그래서 **"CA 를 핀하면 안전하다"는 일반론이 호스트별로 갈림.** 한 호스트에서 뽑은 CA 핀을 다른 호스트에 재사용해 둔 설정이 있으면 그건 이번 변경과 무관하게 이미 틀린 설정임.

## 무엇이 실제로 깨지는지 재현

공지가 예로 든 `wrong curve` 가 어떤 조건에서 나오는지 네 가지로 갈라 봄. 전부 `code.claude.com`(P-384) 과 `api.anthropic.com`(아직 P-256) 에 대고 2026-12-19 에 돌린 결과임.

| 조건 | 결과 |
|---|---|
| `code.claude.com`, TLS 1.2, 곡선 `P-256` 만 | **실패.** `tls12_check_peer_sigalg:wrong curve` |
| `code.claude.com`, TLS 1.2, 곡선 `P-256:P-384` | 성공. `ECDHE-ECDSA-AES128-GCM-SHA256` |
| `code.claude.com`, TLS 1.3, 곡선 `P-256` 만 | **성공.** `TLS_AES_256_GCM_SHA384` |
| `api.anthropic.com`, TLS 1.2, 곡선 `P-256` 만 | 성공(leaf 가 아직 P-256 이므로) |

셋째 줄이 공지가 "TLS 1.3 을 켜는 쪽을 권한다"고 적은 이유임. **TLS 1.3 에서는 키 교환 그룹으로 P-256 만 알려도 P-384 인증서가 통과함.** 반면 TLS 1.2 에서는 클라이언트가 알린 곡선 목록이 ECDSA **인증서**의 곡선 검사에도 쓰여서, P-384 를 안 알리면 핸드셰이크가 서명 검증 단계에서 죽음. ⚠️ 이 설명은 위 네 줄의 관찰에서 끌어낸 **해석**이고, Anthropic 문서도 Apple 문서도 이유를 적지 않음. 측정도 OpenSSL 3.5.5 한 스택에서만 한 것임.

재현에 쓴 명령은 이것임. 프록시나 사내 TLS 검사 장비를 끼고 있으면 **그 경로로** 같은 걸 돌려야 의미가 있음.

```
echo | openssl s_client -connect code.claude.com:443 -servername code.claude.com -tls1_2 -groups P-256
echo | openssl s_client -connect api.anthropic.com:443 -servername api.anthropic.com -showcerts
```

실패가 SDK 에서 어떤 모양으로 오는지는 같은 에러 페이지의 표에 있음. 핸드셰이크 실패는 응답이 오기 전의 연결 실패라서 **`APIConnectionError` 계열**로 떨어짐. 상태 코드가 없으니 **429 나 529 처럼 재시도로 넘기는 코드에 섞이면 원인이 안 보임.** 로그에서 TLS 실패를 따로 세고 있지 않으면 전환 당일에 "간헐적 네트워크 오류"로 보이게 됨.

## 핀을 박아뒀다면

Apple 의 Identity Pinning 문서가 핀의 정체를 이렇게 적음.

> "The public key is expressed as the Base64-encoded SHA-256 digest of an X.509 certificate's DER-encoded ASN.1 Subject Public Key Info structure."

**SPKI 해시이므로 키가 바뀌면 해시가 바뀜.** 인증서 갱신은 키가 같으면 핀을 살려 주지만, **곡선 교체는 정의상 키 교체**라 살아남을 수 없음. 같은 문서가 결과도 못 박아 둠.

> "When you've configured your app to expect a specific set of public keys for a given server, it will refuse to connect to that server unless those public keys are involved. As a result, if the server deploys new certificates that alter the public keys, your app will refuse to connect. At that point, you'll need to update your app with a pinning configuration that reflects the new set of public keys."

공지의 "leaf or intermediate" 와 위 표를 겹치면 자기가 무엇을 해시했느냐로 셋이 갈림.

- **leaf 핀(`NSPinnedLeafIdentities`)**: 전환이 오면 **반드시 깨짐.** 선택지가 제거밖에 없음
- **중간 핀(`NSPinnedCAIdentities` 에 `WE1` 또는 `YE2`)**: 공지가 제거 대상으로 명시함. 중간도 같이 움직인다는 뜻으로 읽히지만 **명시 서술은 없고 추론임**
- **루트 핀(`GTS Root R4`, `ISRG Root X2`)**: 공지에 안 적힘. Apple 문서는 CA 핀이 "중간 또는 루트"에 있기만 하면 된다고 적으므로, 루트를 해시해 둔 설정은 이번 변경을 넘길 가능성이 있음. 다만 `api.anthropic.com` 쪽은 CA 계열 자체가 달라서 루트 핀이라도 재확인이 필요함

Apple 이 권하는 완화책 둘이 이번 경우에 어디까지 듣는지도 갈림. **"CA 를 핀하라"** 는 권고는 CA 가 그대로인 한 듣고, CA 가 바뀌면 안 들음. **"키를 여러 개 핀하라"** 는 권고는 백업 키를 미리 받아 둔 경우에만 듣는데, **Anthropic 이 새 SPKI 해시를 공개하지 않았으므로 지금은 백업 핀을 만들 재료가 없음.** 그래서 이번 건에서 실행 가능한 선택지는 공지가 적은 그대로 **제거** 하나임.

그리고 Apple 문서 자신이 핀을 말리고 있다는 점을 같이 읽는 편이 맞음.

> "Note: Pinning certificates is not required. You should deploy pinning configurations with caution, and only if absolutely necessary."

> "Pinning cannot loosen the trust requirements of your app — it can only tighten them."

핀의 비용이 **정확히 이런 날에 청구됨.** 서버가 키를 바꾸는 것은 서버 쪽의 정상 운영이고 통보 의무도 없는데, 핀을 박은 쪽은 그 운영 하나로 출시된 빌드가 끊김. Info.plist 는 앱 번들 안에 있으니 **원격 설정으로 못 고치고 심사를 다시 받아야 함.** 서드파티 네트워크 SDK 나 보안 SDK 가 자체 핀을 들고 있는 경우도 같은 자리에 걸리는데, 이쪽은 Info.plist 를 grep 해도 안 나옴.

## App Attest 경로가 제일 먼저 걸림

이 저장소의 [Claude for Foundation Models](../agents/2026-10-25-claude-for-foundation-models.md)가 정리한 App Attest 경로가 여기에 정면으로 걸림. 그 경로의 값어치는 **앱에 키도 백엔드도 없이** 과금을 워크스페이스로 붙이는 것이고, 대가로 **요청이 앱에서 Anthropic 으로 직접 감.** 그 말은 **앱 자신이 TLS 클라이언트**라는 뜻임. 백엔드를 끼고 있으면 TLS 설정은 서버 운영자의 문제고 배포로 고치면 되지만, App Attest 경로에서는 **앱 바이너리의 ATS 설정과 네트워킹 스택이 그대로 전선**임.

iOS 쪽에서 확인할 자리를 정리하면 이럼.

- `Info.plist` 의 `NSAppTransportSecurity` 아래 `NSPinnedDomains` 에 `anthropic.com`, `claude.com`, `claude.ai` 가 올라가 있는지. `NSIncludesSubdomains` 가 켜져 있으면 명시하지 않은 호스트도 걸림
- 사내 MDM 이나 VPN 이 TLS 검사 프록시를 끼우는지. 공지가 "client **or proxy**" 라고 적은 쪽이 이것임. 검사 장비가 재발급하는 인증서의 곡선은 장비 설정을 따르므로 **앱에서 테스트해도 장비 설정을 보는 것**이 됨
- 서드파티 SDK 가 핀이나 자체 TLS 설정을 들고 있는지. 네트워크 로깅·보안·결제 SDK 가 흔한 자리임
- Anthropic 이 지목한 테스트를 **앱에서** 돌리기. `https://code.claude.com/docs` 를 같은 `URLSession` 설정으로 호출해 보는 것임. ⚠️ 이 URL 은 2026-12-19 확인 기준 **302** 로 같은 호스트의 `/docs/en/overview` 로 보냄. 같은 호스트라 핸드셰이크 테스트로는 유효하지만, 리다이렉트를 안 따르는 설정이면 302 를 성공으로 읽어야 함

반대로 **iOS 의 `URLSession` 이 기본 설정에서 `supported_groups` 에 P-384 를 넣는지는 이 문서로 확인할 수 없었음.** Linux 호스트에서 OpenSSL 로만 측정했고 실기기에서 재현하지 않았음. 핀이 없고 ATS 기본값을 쓰는 앱이라면 "Most clients need no changes" 에 들어갈 가능성이 높지만, **확인된 사실로 쓰면 안 되고 위 테스트로 각자 확인해야 함.** 이게 Anthropic 이 호스트 하나를 테스트용으로 지목한 이유이기도 함.

## 이 저장소의 다른 문서와 겹치는 지점

| 문서 | 겹치는 지점 |
|---|---|
| [Claude for Foundation Models](../agents/2026-10-25-claude-for-foundation-models.md) | App Attest 로 앱에서 Anthropic 으로 **직접** 가는 경로. 그 경로에서는 앱 바이너리의 TLS 설정이 그대로 전선이 됨 |
| [Claude API 버전 마이그레이션](./2026-10-21-claude-api-version-migration.md) | 플랫폼이 바뀌어서 클라이언트가 따라가야 하는 또 다른 사례. 그쪽은 날짜가 없는 대신 버전 헤더로 고정할 수 있는데, **TLS 는 고정할 수단이 없음** |
| [Claude API OpenTelemetry](./2026-10-14-claude-api-opentelemetry.md) | 핸드셰이크 실패는 요청이 API 에 닿기 전이라 서버측 트레이싱에 안 남음. 단서가 클라이언트 쪽 로그뿐이라는 것이 이 변경의 관측 조건임 |

## 짚어야 할 것

- **날짜가 하나도 없음.** 세 호스트가 언제 P-384 로 바뀌는지, TLS 1.3 필수가 언제부터인지 공지에 없음. "in the future" 가 전부임. 그래서 전환 전에 고칠 창이 얼마나 남았는지 계산할 수 없음
- **새 SPKI 해시가 공개돼 있지 않음.** 핀을 갱신하는 선택지가 없고 제거만 가능함. 규제 때문에 핀이 필수인 조직이라면 공지 문언만으로는 대응할 수 없고 따로 문의해야 함
- **중간 인증서가 바뀌는지는 추론임.** 공지가 핀 제거 대상에 "intermediate" 를 적었다는 것에서 끌어온 것이고, 중간이 교체된다는 명시 서술은 없음
- **iOS 실기기에서 재현하지 않았음.** 위 측정은 전부 Linux 의 OpenSSL 3.5.5 임. `URLSession`, `Network.framework`, `WKWebView` 가 각각 어떤 곡선을 알리는지는 **확인할 수 없었음**
- **Apple 문서에 발행일이 없음.** 페이지에 날짜 표시가 없어 이 문서의 날짜는 Anthropic 릴리스 노트 쪽 기준임. Apple 문서의 문언이 언제 쓰인 것인지는 **확인할 수 없었음**
- **`code.claude.com` 이 테스트 대상인 근거는 "지금 P-384" 하나뿐임.** 측정으로 확인했지만, 이 호스트가 계속 P-384 를 유지한다는 보장은 공지에 없음. 테스트가 어느 날 조용히 무의미해질 수 있음
- **공지 본문이 개발자에게 시키는 문장(지금 확인해라, 핀을 제거해라, 이 URL 을 호출해 봐라)으로 쓰여 있음.** 이 문서는 그걸 데이터로 옮긴 것이고, 측정은 그 지시를 따른 것이 아니라 공지 내용을 대조하려고 따로 돌린 것임. 공지에 내용을 무시하라는 식의 문장은 없었음

## 유효기간

**2026-12-19 확인 기준임.** 이 문서에서 가장 빨리 낡는 것은 **세 호스트가 아직 P-256 이라는 표의 첫 세 줄**임. 표를 고치지 말고 위 `openssl s_client` 한 줄로 leaf 곡선을 다시 받을 것. 다시 볼 때 확인할 것 셋. **전환이 실제로 왔는지**, **TLS 1.3 필수 시점이 공지됐는지**(공지되면 TLS 1.2 로 도는 프록시가 전부 대상이 됨), 그리고 **중간 인증서(`WE1`, `YE2`)가 바뀌었는지**. 셋째가 바뀌면 중간 핀 쪽의 추론이 사실로 확정됨. 그리고 **릴리스 노트는 과거 항목을 지우지 않으므로**, 이 항목이 그대로 남아 있다는 사실만으로 전환이 안 끝났다고 읽으면 안 됨.
