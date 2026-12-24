# Yona MCP 서버 사용하기

Yona v2는 **MCP(Model Context Protocol) 서버**를 내장하고 있습니다. Claude Code, Codex, Antigravity 같은 AI 에이전트가 Yona의 프로젝트, 이슈, 풀 리퀘스트, 위키를 읽고, 허용된 경우 쓸 수도 있습니다. 이 문서는 에이전트를 연결하는 **사용자**와 서버를 설정하는 **관리자** 두 입장에서 설명합니다.

- 주소: `https://<Yona 주소>/mcp` (Streamable HTTP, 세션 없이 JSON으로 응답)
- 인증: OAuth 2.1(PKCE) 액세스 토큰만 받습니다. **개인용 토큰(PAT)은 쓸 수 없습니다.**
- 권한: 도구는 기존 외부 REST API를 그대로 부르므로, 에이전트의 권한은 **승인한 사용자 본인의 권한**을 넘지 않습니다.

---

## 1. 사용자 편

### 1-1. 에이전트 연결하기

운영 주소가 `https://yona.example.com`이라고 합니다.

**Claude Code**

```bash
claude mcp add --transport http yona https://yona.example.com/mcp
```

Claude Code 안에서 `/mcp`를 입력해 `yona`의 인증을 시작하면 브라우저가 열려 Yona의 **승인 화면**이 나옵니다. 관리자가 자동 등록(CIMD)을 켜 둔 서버(기본값)에서는 앱을 따로 등록하지 않아도 됩니다.

**Codex**

`~/.codex/config.toml`에 다음을 적고 로그인합니다.

```toml
[mcp_servers.yona]
url = "https://yona.example.com/mcp"
```

```bash
codex mcp login yona
```

**Antigravity**

Antigravity는 자동 등록(DCR)을 쓰므로 Yona에서 앱을 직접 만들어야 합니다.

1. Yona에서 **설정 → OAuth 앱**(`/user/editform/oauth-apps`)을 열고 새 앱을 만듭니다.
2. 리디렉션 주소에 `https://antigravity.google/oauth-callback`을 넣고, 필요한 범위를 모두 허용합니다.
3. 안내되는 클라이언트 ID를 Antigravity의 MCP 서버 설정에 `https://yona.example.com/mcp`와 함께 입력합니다.

**그 밖의 MCP 클라이언트**

MCP 규격(2025-06-18)의 인증 흐름을 지원하면 됩니다. 인증 없이 `/mcp`를 부르면 서버가 `401`과 함께 `WWW-Authenticate: Bearer resource_metadata="…/.well-known/oauth-protected-resource/mcp"`를 돌려주고, 클라이언트는 이 주소에서 인가 서버를 찾아 승인과 토큰 교환(PKCE, `resource` 지정)을 진행합니다.

### 1-2. 승인 화면에서 고르는 범위

승인 화면에는 앱 이름, 앱을 만든 사용자(자동 등록 앱은 문서를 게시한 호스트), 돌아갈 도메인, 요청한 범위가 나옵니다. 범위는 줄일 수 없고 허용 또는 거부만 가능합니다.

| 범위 | 에이전트가 할 수 있는 일 |
|---|---|
| `read:repo` | 읽기만(프로젝트, 이슈, 풀 리퀘스트, 위키 조회와 검색) |
| `repo` | 읽기와 쓰기(이슈와 풀 리퀘스트 만들기, 댓글, 병합 등) |

`localhost`로 돌아오는 앱에는 경고가 표시됩니다. 내가 시작한 연결인지 확인하고 승인하십시오.

### 1-3. 쓸 수 있는 도구

에이전트가 쓰는 도구는 모두 25개입니다.

| 영역 | 읽기 | 쓰기 |
|---|---|---|
| 프로젝트 | `list_projects`, `get_project` | 없음 |
| 이슈 | `list_issues`, `get_issue`, `list_issue_comments` | `create_issue`, `comment_issue`, `close_issue`, `reopen_issue`, `delete_issue`, `delete_issue_comment` |
| 풀 리퀘스트 | `list_pull_requests`, `get_pull_request`, `get_pull_request_diff` | `create_pull_request`, `comment_pull_request`, `review_pull_request`, `close_pull_request`, `reopen_pull_request`, `merge_pull_request` |
| 위키 | `list_wiki_pages`, `get_wiki_page` | `create_wiki_page`, `update_wiki_page` |
| 검색 | `search_project` | 없음 |

사용 중에 알아 두면 좋은 점입니다.

- **목록**은 한 번에 기본 30건, 최대 100건입니다. 결과가 20만 자를 넘으면 앞부분만 보내고 `truncated: true`로 알립니다.
- **삭제**는 이슈와 이슈 댓글만 됩니다. 웹 화면과 같은 규칙이 적용됩니다(작성자나 프로젝트 관리자만 지울 수 있고, 다른 사람의 댓글이 있는 이슈는 지울 수 없습니다). 위키 삭제와 브랜치 삭제는 없습니다.
- **병합**(`merge_pull_request`)은 웹과 같은 권한과 브랜치 보호 규칙을 거치며, 조건을 채우지 못하면 `409`로 이유를 알립니다.
- **풀 리퀘스트 만들기**는 같은 프로젝트의 브랜치 사이만 지원합니다.
- 위키 페이지 이름에는 `/`를 쓸 수 없습니다.
- 오류는 도구 오류(`isError`)로 상태와 이유가 문장으로 전달됩니다(예: "찾을 수 없습니다 (404)").

에이전트에게 이렇게 시킬 수 있습니다.

```text
yona의 acme/widgets 프로젝트에서 열려 있는 이슈를 보고 가장 오래된 것부터 요약해 줘.
방금 연 풀 리퀘스트 #12의 변경 내용을 읽고 리뷰 의견을 댓글로 남겨 줘.
위키의 Home 페이지에 이번 릴리스 노트를 추가해 줘.
```

### 1-4. 승인한 앱 확인하고 취소하기

**설정 → OAuth 앱**(`/user/editform/oauth-apps`)의 "승인한 앱"에서 승인한 에이전트, 범위, 승인한 날을 보고 **취소**할 수 있습니다. 취소하면 그 앱에 발급된 토큰이 쓸 수 없게 됩니다. 에이전트를 더 쓰지 않거나 노트북을 분실했다면 바로 취소하십시오.

### 1-5. 문제가 생겼을 때

| 증상 | 확인할 것 |
|---|---|
| `401` | 토큰이 없거나 만료되었거나 취소되었습니다. 에이전트에서 다시 인증합니다 |
| `401`, `invalid_token` | 토큰이 `/mcp`를 가리켜 발급되지 않았습니다. 클라이언트가 `resource`를 보내는지 확인합니다 |
| `403`, `insufficient_scope` | 승인한 범위에 `read:repo`나 `repo`가 없습니다. 다시 승인합니다 |
| `404` | 관리자가 MCP를 껐습니다 |
| 쓰기 도구만 거부됨 | 관리자가 "MCP 쓰기 도구 허용"을 껐습니다. 읽기 범위만 승인했는지도 확인합니다 |
| 승인 직후 `invalid_scope` | 수동 등록한 앱이 요청한 범위를 허용하지 않았습니다. 앱을 고쳐 필요한 범위를 모두 허용합니다 |
| `429` | 같은 주소에서 토큰 인증이 연달아 실패했습니다. 잠시 뒤 다시 시도합니다 |
| 개인용 토큰으로 안 됨 | 정상입니다. `/mcp`는 OAuth 토큰만 받습니다. 브라우저 승인이 불가능한 환경(`claude -p` 같은 비대화형 실행)은 지원하지 않습니다 |

`/mcp`에 `GET`을 보내면 `405`입니다. 서버가 먼저 말을 거는 스트림(SSE)은 제공하지 않기 때문이며 오류가 아닙니다.

---

## 2. 관리자 편

### 2-1. 설정 화면

**사이트 관리 → 보안**(`/sites/security`)에 MCP와 OAuth 설정이 있습니다. 바꾸려면 사이트 관리자 권한이 필요합니다.

| 설정 | 기본 | 설명 |
|---|---|---|
| MCP 서버 사용 | 켬 | 끄면 `/mcp`가 `404`입니다 |
| MCP 쓰기 도구 허용 | 켬 | 끄면 쓰기 도구는 호출할 때 거부됩니다. 읽기 도구는 그대로 쓸 수 있습니다 |
| CIMD 허용 | 켬 | 켜 두면 Claude Code, Codex가 앱을 따로 등록하지 않고 자동으로 연결됩니다. 공개 앱만 받습니다 |
| 사용자와 조직의 앱 만들기 허용 | 켬 | 끄면 사용자가 OAuth 앱을 직접 만들 수 없습니다 |

AI 에이전트의 쓰기를 막고 싶으면 "MCP 쓰기 도구 허용"만 끄십시오. 에이전트는 읽기만 하게 됩니다. 도구 목록에서 쓰기 도구가 사라지지는 않고, 호출하면 거부됩니다.

### 2-2. 외부 공개와 프록시

- MCP 클라이언트는 `https://<공개 주소>/mcp`와 `/.well-known/…`, `/oauth2/…`가 모두 외부에서 닿아야 인증을 마칠 수 있습니다. 리버스 프록시가 `/mcp`를 막지 않는지 확인하십시오.
- 보호 자원 메타데이터와 토큰의 대상(`resource`)은 **요청의 출처**로 만들어집니다. 프록시를 쓰면 `Host`, `X-Forwarded-*` 헤더가 공개 주소를 가리키도록 전달해야 합니다.
- `Origin` 머리글이 있으면 서버의 출처와 같아야 합니다(DNS 재바인딩 방지). 다른 출처의 브라우저 페이지가 `/mcp`를 부르면 `403`입니다.

### 2-3. 감사와 지표

- **감사 기록**: 쓰기 도구를 부를 때마다 `mcp.tool_called`(성공과 실패 모두, 도구 이름과 `소유자/프로젝트`)가 남습니다. 실제 변경은 REST와 같은 감사 기록도 남으므로, 누가 에이전트를 통해 무엇을 바꿨는지 추적할 수 있습니다. OAuth 쪽에서는 갱신 토큰 재사용 탐지(`oauth.refresh_reuse_detected`)도 기록됩니다.
- **지표**: `yona.mcp.tool_calls{tool, result}`가 도구별 호출 수(성공 `ok`, 실패 `error`)를 셉니다. 읽기 도구는 감사 기록 대신 이 지표로만 셉니다. 켜는 방법은 [[Yona 관측성 사용하기|Yona 관측성 사용하기]]를 보십시오.
- **OAuth 앱 관리**: **사이트 관리 → OAuth 앱**(`/sites/oauth-apps`)에서 사이트 전체의 앱 목록, 소유자, 등록 방식, 승인한 사용자 수를 보고, 문제가 있는 앱을 **삭제**할 수 있습니다. 앱을 지우면 그 앱의 승인과 토큰이 모두 무효가 됩니다.

### 2-4. 보안 모델 요약

- 토큰은 승인 요청의 `resource`에 묶입니다(RFC 8707). `/mcp`용 토큰은 외부 API(`/-_-api/v1`)에서 `401`이고, 외부 API용 토큰은 `/mcp`에서 거부됩니다. `resource` 없이 발급된 토큰도 `/mcp`에서는 거부됩니다.
- 도구는 REST와 같은 인터셉터를 거치므로 권한 판정, 범위 검사, 프로젝트 접근 규칙이 웹과 API와 같습니다. 에이전트가 사용자보다 많은 권한을 가질 수 없습니다.
- 실패한 토큰 인증은 같은 주소에서 연달아 일어나면 `429`로 제한합니다. 도구 호출 자체의 속도 제한은 없습니다.
- 로그인 ID가 `mcp`인 사용자는 프로필 주소(`/mcp`)가 MCP 주소와 겹쳐 가려집니다(v1.6 주소 규칙을 그대로 유지한 한계입니다).

---

## 3. 이 문서에서 확인한 것

Yona 2.0.0-rc2 jar를 직접 띄워 다음을 실행해 확인했습니다.

- 인증 없이 `/mcp`를 부르면 `401`과 `WWW-Authenticate: Bearer resource_metadata=…`가 돌아오고, `/.well-known/oauth-protected-resource/mcp`가 `resource`와 지원 범위를 알려 줍니다.
- 수동 등록한 공개 앱으로 승인(PKCE, `resource` 지정)과 토큰 교환을 마치고, `initialize`, `tools/list`(25개), `tools/call list_projects`가 성공합니다.
- 인증된 `GET /mcp`는 `405`이고, MCP 토큰으로 외부 API를 부르면 `401`입니다.

Claude Code, Codex, Antigravity 실제 클라이언트로의 연결은 이 환경에서 직접 실행하지 못했으므로 위 절차는 각 도구의 문서화된 방식에 따른 것입니다.
