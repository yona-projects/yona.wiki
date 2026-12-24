# Yona 관측성 사용하기

Yona v2는 서버의 **지표(metrics), 추적(traces), 로그(logs)**를 OpenTelemetry 표준(OTLP)으로 내보냅니다. 수집기(Grafana Alloy 또는 OpenTelemetry Collector)에 연결하면 Grafana 같은 도구로 서버의 상태와 느린 요청, git 푸시가 막히는 지점을 볼 수 있습니다. 이 문서는 켜고 연결하는 **운영자**와 대시보드를 보고 문제를 찾는 **사용자**(운영 담당자, 개발자) 두 입장으로 나눠 설명합니다.

- **기본은 꺼짐**입니다. 수집기 주소를 주지 않으면 아무것도 내보내지 않습니다.
- v1.6에는 없던 기능이며 화면과 API 응답은 바뀌지 않습니다.

---

## 1. 운영자 편

### 1-1. 켜는 방법

수집기 주소 하나만 설정하면 세 신호가 모두 켜집니다.

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy:4318 java -jar yona-2.0.0-rc2.jar
```

주소에서 `/v1/metrics`, `/v1/traces`, `/v1/logs`가 만들어집니다. 주소를 주지 않으면 세 신호를 모두 끕니다(Spring Boot 기본값처럼 `localhost:4318`로 보내려 하지 않습니다).

| 설정 | 설명 |
|---|---|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | 수집기 주소. 있으면 지표, 추적, 로그가 켜집니다 |
| `OTEL_EXPORTER_OTLP_HEADERS` | `이름=값,이름=값` 형식의 헤더. 인증이 필요한 수집기(Grafana Cloud 등)에 씁니다 |
| `OTEL_RESOURCE_ATTRIBUTES` | 모든 신호에 붙는 속성. 예: `deployment.environment=prod` |
| `management.tracing.sampling.probability` | 추적 표본 비율. 기본 `0.1`(10%) |
| `management.otlp.metrics.export.enabled`, `management.tracing.export.otlp.enabled`, `management.logging.export.otlp.enabled` | 신호를 개별로 끄려면 `false`. 명시한 값이 우선합니다 |
| `yona.observability-identity-in-logs` | `false`이면 로그에 사용자 번호를 넣지 않습니다. 기본은 넣습니다 |
| `yona.observability-min-free-percent` | 데이터 디렉터리의 최소 여유 용량 비율(%). 기본 `5`, `0`이면 보지 않습니다 |
| `SPRING_PROFILES_ACTIVE=json-log` | 콘솔 로그를 JSON 한 줄(ECS 형식)로 바꿉니다 |

실제 서버에서 확인한 동작은 다음과 같습니다. 가짜 수집기를 띄우고 `OTEL_EXPORTER_OTLP_ENDPOINT`를 주었더니, 서버가 시작한 뒤 1분 안에 `/v1/metrics`, `/v1/traces`, `/v1/logs`로 요청이 도착했습니다.

### 1-2. 상태 확인(health) 엔드포인트

로드 밸런서, 쿠버네티스, Docker의 상태 검사에 씁니다. 인증 없이 열려 있고 `UP`과 `DOWN`만 알려 줍니다.

| 주소 | 용도 |
|---|---|
| `/-_-actuator/health` | 전체 상태 |
| `/-_-actuator/health/liveness` | 프로세스가 살아 있는지. 실패하면 재시작 |
| `/-_-actuator/health/readiness` | 트래픽을 받아도 되는지. 실패하면 로드 밸런서에서 제외 |

- readiness는 DB 연결, 데이터 디렉터리가 있고 쓸 수 있으며 여유 용량이 기준 이상인지만 봅니다. 메일이나 LDAP이 죽었다고 서버를 트래픽에서 빼지 않습니다.
- `health` 밖의 엔드포인트(`env`, `metrics`, `beans`, `prometheus` 등)는 **노출하지 않으며** 호출하면 `403`입니다. 기본 경로 `/actuator` 대신 `/-_-actuator`를 쓰는 이유는 v1.6의 `/{사용자}` 주소와 겹치기 때문입니다.

쿠버네티스 예(서버 포트가 8080일 때. 상태 확인은 별도 관리 포트 없이 서버 포트에서 열립니다):

```yaml
livenessProbe:  { httpGet: { path: /-_-actuator/health/liveness,  port: 8080 } }
readinessProbe: { httpGet: { path: /-_-actuator/health/readiness, port: 8080 } }
```

### 1-3. 개발용 Grafana 스택으로 바로 보기

소스 저장소의 `observability/` 폴더에 Alloy, Prometheus, Tempo, Loki, Grafana 설정이 모두 들어 있습니다.

```bash
docker compose -f observability/docker-compose.yml up -d     # Grafana http://localhost:23000 (admin / admin)
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:24318 java -jar yona-2.0.0-rc2.jar
```

| 구성 요소 | 하는 일 |
|---|---|
| Alloy | OTLP를 받아 지표는 Prometheus, 로그는 Loki, 추적은 Tempo로 나눕니다. 앱 중단 감지용 상태 확인도 합니다 |
| Prometheus, Tempo, Loki | 개발용 단일 프로세스 저장소 |
| Grafana | 데이터 소스 3개와 서로 넘나드는 연결, **대시보드 5개**, **알림 규칙 17개**가 미리 설정되어 있습니다 |

**운영 환경**에서는 개발용 설정을 그대로 쓰지 말고 다음 중 하나로 연결합니다.

- **Mimir**: `alloy/config.alloy`의 지표 내보내기 주소를 `http://mimir:9009/otlp`로 바꿉니다.
- **Grafana Cloud**: 수집기 없이 앱이 직접 보낼 수 있습니다. 엔드포인트를 클라우드의 OTLP 주소로 하고 `OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic <인코딩된 인스턴스ID:토큰>`을 줍니다.
- **그 밖의 OTLP 수집기**: OpenTelemetry Collector, Datadog, New Relic 등 OTLP를 받는 곳이면 됩니다.
- 대시보드와 알림의 임계값은 예시입니다. `observability/tools/generate_grafana.py`의 값을 환경에 맞게 고친 뒤 `python3 observability/tools/generate_grafana.py`로 다시 만드십시오.

### 1-4. 개인정보와 비밀값

- **요청 헤더와 쿼리의 비밀값**(`?token=…`, `Authorization`, `Cookie`)은 추적, 지표, 로그 어느 신호로도 나가지 않습니다.
- 지표 태그에는 프로젝트, 사용자, 경로 이름이 들어가지 않습니다. 경로는 라우트 템플릿(`/{user}/{project}/issues`)으로 묶습니다.
- 사용자는 **번호만** 로그와 추적 속성(`user_id`)에 들어갑니다. 이름, 로그인 ID, 이메일은 넣지 않습니다. 이 번호도 끄려면 `yona.observability-identity-in-logs=false`입니다.
- OTLP로 나가는 로그는 **WARN 이상**만이며 접근 로그는 제외됩니다. 접근 로그와 감사 기록은 기존 파일 그대로입니다.
- SQL 바인딩 값은 나가지 않습니다(JDBC 계측을 켜지 않습니다).

### 1-5. 로그 상관관계와 JSON 로그

- 요청마다 번호(`request_id`)가 정해져 로그의 MDC, 추적 속성, **감사 기록의 `request_id`**에 같은 값으로 들어갑니다. 프록시나 수집기가 `X-Request-Id`(64자 이하, 글자·숫자·`._-`)를 보내면 그 값을 잇고, 아니면 새로 만듭니다. 응답 헤더에는 더하지 않습니다.
- 추적이 켜져 있으면 `traceId`, `spanId`도 로그에 담깁니다.
- 컨테이너에서 Alloy가 표준 출력을 읽어 Loki로 보내려면 `SPRING_PROFILES_ACTIVE=json-log`를 켭니다. 파일 로그(`access.log` 등)는 v1.6 형식 그대로입니다.

---

## 2. 사용자 편: 대시보드와 알림 보기

### 2-1. 대시보드 5개

| 대시보드 | 볼 수 있는 것 |
|---|---|
| 시스템 | CPU, JVM 메모리와 GC, 스레드, DB 풀, HTTP 요청 수와 지연, 디스크 여유 |
| 저장소(git, svn) | clone, fetch, push 요청 수와 지연(p95), 진행 중인 요청, 전송량, 푸시 거부 이유, 훅 시간 |
| 협업과 외부 연동 | 로그인 성공과 실패, 접근 거부, 이슈와 풀 리퀘스트 생성 수, 병합 결과, 메일 발송과 대기열, 웹훅, LDAP, OAuth 토큰, MCP 도구 호출 |
| 백그라운드 작업 | 예약 작업의 마지막 성공 시각과 실행 시간, 푸시 뒤 백그라운드 일, 감사 스트리밍 적체 |
| 로그와 추적 | 오류 로그와 느린 추적 |

### 2-2. 문제를 찾는 순서 예

**"푸시가 느리다"**
1. 저장소 대시보드에서 `receive_pack`의 지연과 진행 중인 요청 수를 봅니다. 진행 중인 요청이 계속 쌓이면 스레드 풀 고갈의 선행 신호입니다.
2. Tempo에서 그 시간대의 추적을 엽니다. `vcs.authenticate`, `vcs.authorize`, `vcs.open_repository`, `vcs.transfer`, `vcs.hook` 구간이 보이므로 어느 단계가 느린지 가릴 수 있습니다.
3. 추적 화면의 "Logs for this trace"로 그 요청의 로그로 넘어갑니다.

**"감사 기록의 이 동작이 왜 실패했는가"**
1. 감사 기록에서 `request_id`를 복사합니다.
2. Loki에서 같은 `request_id`로 검색하면 그 요청의 로그 줄과 `traceId`가 나옵니다.

**"로그인이 갑자기 많이 실패한다"**
- 협업 대시보드의 인증 지표(`login_failure`, `blocked`, `access_denied`)를 봅니다. 급증은 공격이나 설정 오류의 신호입니다. 같은 주소의 차단은 감사 기록에는 1분에 한 번만 남지만 지표는 매번 셉니다.

**"메일이 안 온다"**
- 메일 발송 결과(`success`, `failure`, `skipped`)와 발송 대기열을 봅니다. `skipped`는 메일 서버가 설정되지 않은 경우입니다.

### 2-3. 알림 규칙 17개

앱 중단, 지표 끊김, 디스크 부족, 힙과 GC, 스레드 풀, DB 풀, 5xx 증가, git 지연, 메일 대기열, 감사 스트리밍 적체, 예약 작업 정지(5종)가 미리 만들어져 있습니다. "작업 정지" 알림은 `마지막 성공 시각`이 오래된 것을 보고, 작업이 조용히 멈춘 것을 잡습니다. 임계값은 예시이므로 환경에 맞게 조정하십시오.

### 2-4. 직접 질의할 때 알아 둘 점

Prometheus로 들어온 지표 이름은 OTel 이름의 점이 밑줄로, 단위가 접미사로 바뀝니다. 시간 단위는 **밀리초**입니다.

| Yona 지표 | Prometheus에서의 이름 예 |
|---|---|
| `http.server.requests` | `http_server_requests_milliseconds_count`, `…_bucket` |
| `yona.vcs.request` | `yona_vcs_request_milliseconds_bucket` |
| `yona.job.last.success` | `yona_job_last_success_seconds` |
| `yona.storage.disk.free` | `yona_storage_disk_free_bytes` |

- 서비스 이름(`yona`)이 `job` 레이블이 되므로, 예약 작업 지표의 작업 이름은 `task` 태그입니다.
- 건수형 패널은 지표를 60초마다 내보내기 때문에 `rate`보다 5분 창의 `increase`를 씁니다.
- p95 같은 분위수(`histogram_quantile`)는 대시보드와 알림이 쓰는 타이머 7종(HTTP 요청, git·svn 요청, 저장소 작업, 예약 작업, 백그라운드 일, LDAP, 검색)에만 히스토그램이 있습니다.

### 2-5. 주요 지표 목록

| 지표 | 설명 |
|---|---|
| `yona.vcs.request`, `yona.vcs.request.active`, `yona.vcs.transfer` | git, svn, LFS 요청의 시간과 결과, 진행 중인 수, 전송 바이트 |
| `yona.vcs.pushes` | 푸시한 ref 수와 거부 이유(`ruleset_*`, `reserved`) |
| `yona.vcs.hook.duration`, `yona.vcs.operation.duration` | 푸시 뒤 훅 시간, 코드 보기·이력·diff 같은 저장소 작업 시간 |
| `yona.job.duration`, `yona.job.last.success`, `yona.job.active` | 예약 작업 6종(`notification_mail`, `notification_cleanup`, `temporary_files_cleanup`, `audit_retention`, `audit_stream`, `update_check`) |
| `yona.security.events` | 로그인 성공과 실패, 차단, 접근 거부, API 범위 거부 |
| `yona.entities.created` | 프로젝트, 사용자, 이슈, 댓글, 게시글, 풀 리퀘스트, 첨부 생성 수(커밋된 것만) |
| `yona.pull_requests.merge` | 병합 결과(`merged`, `conflict`, `method_not_allowed`, `not_reviewed`, `updates_restricted`) |
| `yona.mail.sent`, `yona.notification.mail.queue`, `yona.webhook.sent` | 메일, 웹훅 |
| `yona.oauth.tokens`, `yona.mcp.tool_calls` | OAuth 토큰 발급, MCP 도구 호출([[Yona MCP 서버 사용하기|Yona MCP 서버 사용하기]]) |
| `yona.signature.verifications` | 커밋과 태그의 서명 검증 판정 |
| `yona.ldap.authenticate`, `yona.search.duration` | LDAP 인증, 통합 검색 |
| `yona.storage.disk.total`, `yona.storage.disk.free` | 데이터 디렉터리가 있는 파티션의 전체와 여유 용량 |
| `cache.*` | 마크다운 렌더링과 세션 사용자 캐시(적중률) |
| 그 밖의 자동 지표 | CPU, JVM, 스레드, 파일 핸들, DB 풀(`hikaricp.*`), 톰캣 스레드 풀 |

모든 태그는 낮은 카디널리티의 고정 값이며 로그인 ID, 프로젝트 이름, 주소 같은 값은 들어가지 않습니다.

---

## 3. 확인한 것

Yona 2.0.0-rc2 jar를 직접 띄워 확인했습니다.

- `/-_-actuator/health`와 `/-_-actuator/health/readiness`가 인증 없이 `UP`을 돌려주고, `/-_-actuator/env`, `/-_-actuator/metrics`는 `403`입니다.
- `OTEL_EXPORTER_OTLP_ENDPOINT`를 주면 가짜 수집기에 `/v1/metrics`, `/v1/traces`, `/v1/logs` 요청이 모두 도착합니다.

Grafana 스택(Alloy, Prometheus, Tempo, Loki, Grafana 13)을 컨테이너로 띄워 대시보드, 알림, 신호 사이 이동을 확인한 결과는 개발 기록에 있으며, 이 문서를 쓰는 과정에서는 컨테이너를 다시 띄우지 않았습니다.
