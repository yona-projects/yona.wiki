이 페이지는 운영 중인 Yona v1.6(Play 2.3, 공식 배포 1.16.x까지)을 Yona 2.0.0-rc2로 옮기는 순서를 설명합니다.
2.0.0-rc2는 릴리스 후보입니다. 운영 데이터에 적용하기 전에 **백업본으로 먼저 연습**하고, 연습에서 걸린 시간과 결과를 확인한 뒤 본 작업을 하십시오.

- 서버 파일: [GitHub 릴리스](https://github.com/yona-projects/yona/releases/tag/v2.0.0-rc2)의 `yona-2.0.0-rc2.jar` (실행 가능한 jar 하나)
- 이관 스크립트와 변환 도구: 같은 태그(`v2.0.0-rc2`)의 저장소에 있는 `scripts/`와 `tools/` 폴더
- 더 자세한 기술 근거와 검증 기록: [v1.6 DB 이관 가이드](https://github.com/yona-projects/yona/blob/next/yona-v2-wiki/architecture/v16-migration-guide.md)

## 1. 먼저 알아 둘 것

| 항목 | v1.6 | 2.0.0-rc2 |
|---|---|---|
| 실행 환경 | Java 8 이상 | **Java 25 이상** (낮은 버전은 `UnsupportedClassVersionError`로 시작하지 못합니다) |
| 실행 방법 | `bin/yona`(Play 배포판) | `java -jar yona-2.0.0-rc2.jar` |
| 기본 포트 | 9000 | 8080 (`--server.port`로 바꿉니다) |
| 설정 | `conf/application.conf` | 속성 파일, 환경 변수, 실행 옵션(스프링 방식). 변환기가 옛 설정을 바꿔 줍니다 |
| 데이터 위치 | `YONA_DATA` 환경 변수 | `yona.data-dir` 설정 (`--yona.data-dir=/var/yona`) |
| 데이터베이스 | H2(기본), MariaDB, MySQL | H2, MariaDB/MySQL, PostgreSQL, MSSQL, Cubrid |
| 비밀번호 저장 | SHA-256 1024회 + 솔트 | argon2id. 옛 비밀번호는 **그대로 로그인되고**, 로그인에 성공할 때 새 방식으로 바뀝니다 |
| 사용자 API 토큰 | 사용자 테이블의 토큰 | 해시로 저장하는 별도 테이블. 이관이 옛 토큰을 옮기므로 **같은 값이 계속 동작합니다** |
| 소셜 로그인(GitHub, Google 등) | 있음 | **없어졌습니다.** 소셜 계정으로만 로그인하던 사용자는 비밀번호 재설정으로 비밀번호를 만들어 씁니다 |
| 메일 모의 발송(`smtp.mock`) | 키가 없으면 `true` | 변환기가 v1.6 값을 그대로 고정합니다. 실제로 보내려면 이관 뒤 `yona.smtp.mock=false`로 바꿉니다 |
| SSH 접근 | 없음 | 있습니다. 기본은 **꺼져 있고**, 이관해도 자동으로 켜지지 않습니다 |
| **Git 풀 리퀘스트 숨은 참조** | 저장소 안의 `refs/yobi/pull/<번호>/head`, `merged` | **`refs/yona/pull/<번호>/head`, `merged`.** v1.6 저장소의 참조 이름을 **스크립트로 한 번 옮겨야 합니다**(4절). 옮기지 않으면 기존 풀 리퀘스트의 보내는 쪽 사본과 병합 결과를 찾지 못합니다 |
| 로그인 유지 쿠키 | `yobi.token` | `yona.token`. 옛 쿠키는 읽지 않으므로 **로그인 유지 중이던 사용자는 이관 직후 한 번 로그아웃**됩니다 |
| Git·SVN 인증 영역(realm) | `Yobi` | `Yona`. 인증 정보를 영역 이름별로 저장하는 클라이언트(예: SVN)는 비밀번호를 한 번 다시 물을 수 있습니다 |
| 웹훅 `User-Agent` | `Yobi-Hookshot` | `Yona-Hookshot`. **받는 쪽이 이 이름으로 요청을 거르고 있다면** 고쳐야 합니다 |
| 사이트 백업 파일 이름 | `yobi-data-...` | `yona-data-...` |

화면 주소, 요청과 응답 계약, 데이터베이스 테이블의 기존 열은 v1.6을 따릅니다. 테이블은 새로 **더해지기만** 하고 기존 열은 지우거나 바꾸지 않습니다.

## 2. 어느 길로 갈지 정하기

v1.6이 쓰는 데이터베이스를 확인하십시오. `conf/application.conf`의 `db.default.url`을 보면 됩니다.

| v1.6의 DB | 권장 길 | 설명 |
|---|---|---|
| MariaDB, MySQL | **길 A. 같은 DB에서 제자리 이관** | 같은 DB에 테이블을 더하고 데이터를 고칩니다. 설정도 함께 변환됩니다 |
| H2 파일 (`jdbc:h2:file:...`, 공식 배포의 기본값) | **길 B. H2 파일을 직접 읽어 옮기기** | v2의 H2는 v1.6의 옛 H2 파일을 읽지 못합니다. 변환 도구가 v1.6을 켜지 않고 옛 파일을 읽어 새 DB에 넣습니다 |
| DB 종류를 바꾸고 싶음(예: PostgreSQL) | 길 B(H2에서 출발) 또는 **길 C. 내보내기 파일로 옮기기** | 대상 DB는 비어 있어야 합니다 |

세 길 모두 **저장소와 첨부 파일은 따로 옮겨야 하고, Git 저장소는 숨은 참조 이름도 바꿔야 합니다**(4절).

## 3. 공통 준비

1. **Java 25**를 설치합니다. 길 B의 변환 도구는 소스를 바로 실행하므로 JRE가 아니라 **JDK 25**가 필요하고, `JAVA_HOME`이 그것을 가리켜야 합니다.
2. **v1.6을 끕니다.** 이관은 v1.6이 꺼진 상태에서 합니다.
3. **백업합니다.** 이관은 데이터를 바꾸므로 백업 없이 시작하지 않습니다.
   - DB: MariaDB/MySQL은 `mariadb-dump`, H2는 `yona.h2.db`(와 `yona.lobs.db` 폴더가 있으면 함께) 파일 복사
   - `YONA_DATA` 폴더 전체(`conf/`, `repo/`, `uploads/`, `logs/`)
4. 새 서버가 쓸 폴더를 정합니다(예: `/var/yona`). 저장소, 첨부, 비밀 키, 로그가 모두 여기에 쌓입니다.
5. 릴리스의 `yona-2.0.0-rc2.jar`를 받고, 같은 태그의 저장소에서 `scripts/`와 `tools/`를 받습니다.
   ```bash
   git clone --depth 1 --branch v2.0.0-rc2 https://github.com/yona-projects/yona.git yona-src
   ```
6. v1.6이 돌던 **시간대**를 확인해 둡니다(길 B에서 씁니다). 예: `Asia/Seoul`.

## 4. 저장소와 첨부 파일 옮기기

DB 이관 스크립트는 DB만 옮깁니다. 파일은 새 데이터 폴더(`<data-dir>`)로 직접 복사하십시오. 배치는 v1.6과 같습니다.

| v1.6 | 2.0.0-rc2 |
|---|---|
| `repo/git/` | `<data-dir>/repo/git/` |
| `repo/svn/` | `<data-dir>/repo/svn/` |
| `uploads/` | `<data-dir>/uploads/` |

```bash
mkdir -p /var/yona
cp -a /opt/yona-1.6/repo    /var/yona/repo
cp -a /opt/yona-1.6/uploads /var/yona/uploads
```

- `--yona.data-dir`를 v1.6 폴더로 직접 줘도 동작하지만, 되돌리기가 어려워지므로 **복사를 권장**합니다.

### Git 풀 리퀘스트 숨은 참조 옮기기 (필수)

v1.6은 풀 리퀘스트마다 받는 Git 저장소 안에 `refs/yobi/pull/<번호>/head`(보내는 브랜치의 사본)와 `refs/yobi/pull/<번호>/merged`(시험 병합 결과)를 만들어 둡니다. 2.0은 이 참조를 `refs/yona/pull/...`로 씁니다. **저장소를 복사한 뒤, 서버를 시작하기 전에** 저장소의 참조 이름을 한 번 바꿔야 합니다. 가리키는 커밋은 그대로이고 이름만 바뀝니다.

#### 길 A와 길 B

5절과 6절의 이관 스크립트(`scripts/migrate-v16.sh`, `scripts/migrate-v16-h2.sh`)가 데이터 이관이 성공한 뒤 이 일을 **자동으로 함께** 합니다. 이관 명령에 `--yona.data-dir=<데이터 디렉터리>`를 주고(또는 환경 변수 `YONA_DATA_DIR`), 그 전에 저장소를 복사해 두면 됩니다. 데이터 디렉터리를 알 수 없으면 건너뛰고 안내합니다. 직접 돌리려면 `--skip-git-refs`를 주고 아래 명령을 쓰십시오.

#### 길 C
내보내기한 파일을 가져오거나 직접 돌리고 싶을 때는 다음 명령을 씁니다.

```bash
cd yona-src
# 무엇이 바뀔지 먼저 확인합니다(아무것도 바꾸지 않습니다)
tools/migrate-git-refs.sh --dry-run /var/yona
# 실제로 옮깁니다
tools/migrate-git-refs.sh /var/yona
```

- `git` 명령이 필요하고, 서버가 꺼져 있을 때 돌리는 것을 권장합니다. 저장소 하나의 참조는 한 트랜잭션으로 옮기므로 모두 옮기거나 모두 그대로입니다.
- 몇 번을 돌려도 결과가 같습니다. 옛 참조가 없는 저장소는 건드리지 않고, 하나라도 실패하면 종료 코드 1을 돌려줍니다.
- 인자는 `repo/git/`의 위가 되는 **데이터 디렉터리**(`/var/yona`)입니다. 저장소를 복사한 뒤에 돌립니다.
- 서버를 시작할 때는 자동으로 옮기지 않습니다. 길 C의 가져오기(`/sites/import`)도 이 일을 하지 않습니다.
- v1.6이 풀 리퀘스트 충돌 확인 때 잠깐 만들어 두는 `refs/yobi/pull-check/...`도 같은 스크립트가 옮깁니다.
- 길 A와 길 B의 이관은 `repo/`의 Git 저장소 브랜치를 읽어 리뷰어 규칙을 만듭니다. **저장소를 먼저 복사한 뒤** 이관을 돌리십시오. 저장소를 읽지 못하면 경고만 남기고 기본 브랜치 이름 하나로 규칙을 만듭니다(실패하지는 않지만 브랜치별 규칙이 하나로 줄어듭니다).
- 이슈 트래커로만 쓰던 프로젝트처럼 저장소가 없는 프로젝트는 v1.6처럼 "저장소가 비어 있다"는 안내가 보입니다. 오류가 아닙니다.

## 5. 길 A: MariaDB/MySQL 제자리 이관

**순서**: 설정 변환과 데이터 이관을 스크립트 한 번으로 합니다. v2를 한 번도 시작하지 않은 v1.6 DB에서도 됩니다.

**주의**: v1.6의 배포본은 DB별로 두 종류입니다. 길 A로 올릴 v1.6이 MariaDB나 MySQL에서 동작 중이었다면 `yona-v1.16.0-bin.zip`(MariaDB판)이 만든 스키마를 가진 DB입니다. `yona-h2-v1.16.0-bin.zip`(H2판)에 든 DB 변경 스크립트는 H2 문법이어서 MariaDB에서는 실행되지 않으므로, H2판으로 MariaDB를 새로 만들어 연습할 수 없습니다. 연습용 v1.6을 MariaDB로 띄울 때는 MariaDB판을 쓰십시오.

### 5-1. 설정만 먼저 변환해 확인하기

```bash
cd yona-src
scripts/migrate-v16.sh ../yona-2.0.0-rc2.jar \
  --v16-conf=/opt/yona-1.6/conf/application.conf --v16-conf-only
```

`./yona-v16.properties`가 만들어집니다(비밀번호가 들어 있어 소유자만 읽을 수 있습니다). 화면에 나오는 보고를 읽으십시오.

- **대응하는 v2 키를 모르는 키**: 직접 확인합니다.
- **v2에서 없어진 기능의 키**(소셜 로그인 등): 옮기지 않습니다.
- `include "social-login.conf"` 같은 `include` 줄은 따라가지 않고 파일 이름만 알려 줍니다. 소셜 로그인 파일은 옮길 것이 없습니다. 그 밖의 파일을 `include`했다면 그 파일의 키를 `application.conf` 본문에 붙여 넣은 임시 파일을 만들어 `--v16-conf`로 다시 주십시오.
- `jdbc:mysql:` 주소는 `jdbc:mariadb:`로 바뀝니다.
- `application.secret`은 `yona.secret`이 됩니다. **이 값은 v1.6의 값을 그대로 쓰고 이후 바꾸지 마십시오.** v2는 2단계 인증 비밀 값, 백업 코드, LDAP 조회 계정 비밀번호, SSO 비밀 값을 이 값으로 암호화합니다. 운영 중에 바꾸면 이미 저장한 값을 읽지 못합니다.

### 5-2. 이관 실행

```bash
scripts/migrate-v16.sh ../yona-2.0.0-rc2.jar \
  --v16-conf=/opt/yona-1.6/conf/application.conf \
  --yona.data-dir=/var/yona
```

- **`--server.port`를 주지 마십시오.** 스크립트가 `--server.port=0`을 붙입니다.
- 이미 v2 설정 파일이 있다면 `--v16-conf` 대신 `--spring.config.additional-location=file:/etc/yona/`처럼 서버를 시작할 때 쓰던 옵션을 그대로 줍니다.
- 몇 번을 돌려도 결과가 같고, 하나라도 실패하면 데이터는 아무것도 바뀌지 않습니다. 종료 코드 0이 성공입니다.

스크립트가 하는 일은 다음과 같습니다.

| 단계 | 내용 |
|---|---|
| 스키마 | 새 테이블 29개와 기존 테이블의 새 열 10개를 더합니다. 기존 열은 그대로입니다 |
| 1 | 번호가 빈 풀 리퀘스트에 번호를 붙이고 `REJECTED` 상태를 `CLOSED`로 바꿉니다 |
| 2 | 옛 사용자 토큰을 해시해 새 토큰 테이블로 옮깁니다(옛 열은 비웁니다) |
| 3 | 프로젝트의 리뷰어 수 설정을 브랜치별 규칙으로 옮깁니다 |
| 4 | 승인 집합에만 있던 승인에 리뷰 행을 만듭니다 |
| 5 | 설정 파일로 켜 둔 LDAP을 사이트 설정(DB)으로 옮깁니다 |

## 6. 길 B: H2 파일을 직접 읽어 옮기기

v1.6을 켤 필요도 관리자 로그인도 필요 없습니다. 원본 H2 파일은 복사본으로 읽으므로 바뀌지 않습니다.

```bash
export JAVA_HOME=/path/to/jdk-25
cd yona-src
V16_TIMEZONE=Asia/Seoul scripts/migrate-v16-h2.sh ../yona-2.0.0-rc2.jar \
  --v16-dir=/opt/yona-1.6 --yes \
  --v16-conf=/opt/yona-1.6/conf/application.conf \
  --yona.data-dir=/var/yona \
  --spring.datasource.url="jdbc:h2:file:/var/yona/db;DB_CLOSE_DELAY=-1"
```

| 옵션 | 뜻 |
|---|---|
| `--v16-dir=DIR` | v1.6 설치 폴더입니다. `DIR/yona.h2.db`와 `DIR/lib/com.h2database.h2-1.3.176.jar`를 씁니다 |
| `--h2-file`, `--h2-jar` | H2 파일과 옛 H2 jar를 따로 지정합니다 |
| `--yes` | **대상 v2 DB의 테이블을 비우고 교체하는 것**을 확인합니다. 없으면 시작하지 않습니다 |
| `--keep-export=FILE` | 변환한 JSON을 남깁니다(비밀번호 해시가 들어 있습니다) |

지킬 것:

- **`V16_TIMEZONE`은 v1.6 서버가 돌던 시간대**와 같게 주십시오. 다르면 모든 시각이 어긋납니다(KST로 돌던 서버를 UTC로 읽으면 9시간 차이).
- 대상 v2 DB는 **새 DB**를 쓰십시오. 가져오기는 대상 테이블을 비웁니다. 위 예는 새 H2 파일에 넣는 경우이고, MariaDB나 PostgreSQL로 옮기려면 `--spring.datasource.url`, `--spring.datasource.username`, `--spring.datasource.password`에 그 접속 정보를 줍니다.
- **`--spring.datasource.url`을 반드시 직접 주십시오.** v1.6 설정의 `db.default.url`은 `jdbc:h2:file:...;MVCC=FALSE;...`처럼 v2가 거부하는 옛 옵션을 가지고 있습니다. 변환기는 이 주소를 그대로 옮기면서 보고에 경고를 남기고, 실행 옵션으로 준 주소가 설정 파일보다 우선합니다.
- **v1.6의 H2 파일에 v2를 그냥 연결하지 마십시오.** v2의 H2는 옛 파일을 읽지 못하고 **옆에 빈 DB를 새로 만들어 빈 사이트로 뜹니다**(오류가 나지 않아 알아채기 어렵습니다).
- v2가 쓰지 않는 테이블에 행이 있으면 결과에 이름과 행 수가 나옵니다. 옛 DB의 `PLAY_EVOLUTIONS`는 항상 나옵니다. 정상입니다.

## 7. 길 C: 내보내기 파일로 옮기기

H2 설치나 DB 종류를 바꿀 때 쓸 수 있습니다. v1.6이 켜져 있어야 합니다.

1. v1.6 사이트 관리에서 데이터를 내보냅니다(`/sites/export`).
2. 새 v2를 시작합니다. `yona.secret`을 정하지 않았다면 첫 화면에서 관리자 계정과 비밀 키를 정하고 서버를 다시 시작합니다. 새 설치의 자세한 순서는 [새 설치 가이드](https://github.com/yona-projects/yona/blob/next/yona-v2-wiki/architecture/fresh-install-guide.md)에 있습니다.
3. 4절대로 저장소와 첨부를 `<data-dir>`에 복사하고, **Git 숨은 참조 옮기기**까지 마칩니다.
4. 사이트 관리의 데이터 화면에서 내보낸 파일을 가져옵니다(`/sites/import`). v2는 이어 올리기를 지원해 큰 파일도 끊겨도 이어 올립니다(한 파일 10GB까지). **대상 테이블의 기존 행은 지우고 교체합니다.**
5. 가져온 직후 데이터 보정이 자동으로 이어서 돕니다.

알아 둘 것:

- **옛 사용자 API 토큰은 옮겨지지 않습니다.** 내보내기 파일에 토큰이 없으므로 사용자가 새로 발급합니다(길 A와 B는 토큰을 옮깁니다).
- 웹훅, 즐겨찾기, 최근 방문, 사용자 설정 등 14개 테이블은 v1.6 내보내기가 다루지 않아 비어 있습니다.
- 설정은 따로 `scripts/migrate-v16.sh ... --v16-conf-only`로 변환해 씁니다.

## 8. 이관 뒤 서버 시작

변환한 설정 파일을 그대로 쓰는 예입니다.

```bash
java -jar yona-2.0.0-rc2.jar \
  --spring.config.additional-location=file:/path/to/yona-v16.properties \
  --yona.data-dir=/var/yona \
  --server.port=9000
```

- 포트를 주지 않으면 8080입니다. v1.6과 같이 9000을 쓰려면 `--server.port=9000`을 줍니다. 변환기는 v1.6의 `%prod.http.port` 값을 `server.port`로 옮깁니다.
- 변환 결과를 `/etc/yona/` 같은 곳의 `application.yml`이나 속성 파일로 옮겨 두면 옵션을 줄일 수 있습니다.
- 이관하지 않고 시작해도 서버는 뜹니다. 다만 `v1.6 data has not been migrated: ...` 경고가 남고 옛 토큰이 동작하지 않습니다.

### 이관 뒤 손볼 설정

| 설정 | 설명 |
|---|---|
| `yona.hostname`(`application.hostname`) | 메일과 웹훅, 비밀번호 재설정 메일의 링크에 쓰는 주소입니다. 비우면 `localhost:9000`처럼 되므로 **운영에서는 반드시** 정합니다 |
| `yona.scheme=https`, `server.forward-headers-strategy=framework` | HTTPS 프록시 뒤에서 운영할 때 둘 다 줍니다 |
| `yona.smtp.mock` | v1.6이 모의 발송(메일을 보내지 않음)이었다면 그대로 `true`로 고정됩니다. 실제로 보내려면 `false`로 바꿉니다 |
| LDAP | 이관 5단계가 사이트 설정으로 옮깁니다. 이후 사이트 관리 화면에서 고치고, 설정 파일의 LDAP 값은 지워도 됩니다 |
| SSH 접근 | 필요하면 `yona.ssh.mina.enabled=true`(내장 서버, 기본 포트 2222) 등으로 켭니다. [새 설치 가이드](https://github.com/yona-projects/yona/blob/next/yona-v2-wiki/architecture/fresh-install-guide.md)의 6절을 보십시오 |

## 9. 이관 뒤 확인

- 서버 시작 로그에 `v1.6 data has not been migrated` 경고가 없습니다.
- 옛 비밀번호로 로그인되고 틀린 비밀번호는 거부됩니다.
- (길 A, B) 옛 토큰으로 `Authorization: token <값>` 또는 `Yona-Token: <값>`을 보냈을 때 보호된 API가 200을 돌려줍니다. 예: `/-_-api/v1/user/ssh_keys`
- 풀 리퀘스트 목록에서 번호가 비었던 요청에 번호가 있고 `REJECTED`였던 요청이 `CLOSED`로 보입니다.
- **열려 있던 풀 리퀘스트를 하나 열어** 변경 내용(커밋과 파일)과 병합 가능 여부가 보입니다. 숨은 참조를 옮기지 않았다면 이 화면에서 보내는 쪽 사본을 찾지 못합니다.
- 저장소에서 `git for-each-ref refs/yobi/`를 실행했을 때 아무것도 나오지 않고, `refs/yona/pull/`에 열린 풀 리퀘스트의 참조가 있습니다.
- 프로젝트 코드 화면에서 커밋 이력과 파일이 보이고, 이슈의 첨부 파일이 열립니다.
- 상태 확인: `GET /-_-actuator/health`가 `UP`입니다.
- 사이트 관리(`/admin`)가 열리고, 사용자·프로젝트·이슈 수가 v1.6과 같습니다.

## 10. 되돌리기

- **이관은 되돌리는 도구가 없습니다.** 길 A는 같은 DB를 고치므로, 되돌리려면 3절에서 만든 **DB 백업을 복원**하십시오. 이관한 DB로 v1.6을 다시 켜지 마십시오(옛 토큰 열이 비워지고 `REJECTED` 상태가 바뀐 상태입니다).
- 길 B와 길 C는 v1.6의 파일을 건드리지 않으므로 v1.6을 그대로 다시 켤 수 있습니다.
- v1.6의 `YONA_DATA` 폴더는 이관이 끝나고 충분히 확인할 때까지 지우지 마십시오.

## 11. 문제 해결

| 증상 | 원인과 해결 |
|---|---|
| `UnsupportedClassVersionError`(클래스 파일 69) | Java가 25보다 낮습니다. `java -version`을 확인하고 `JAVA_HOME`을 맞춥니다 |
| `Invalid value '0,19700'` 같은 포트 오류 | 이관 스크립트에 `--server.port`를 줬습니다. 빼십시오 |
| 이관 스크립트가 `Unsupported connection setting "MVCC"`로 실패 | v1.6의 H2 주소를 그대로 쓰려 했습니다. 길 B를 쓰십시오 |
| 시작은 되는데 사이트가 비어 있음 | v1.6의 H2 파일에 v2를 연결해 빈 DB가 새로 만들어졌습니다. 길 B를 쓰십시오(원래 `yona.h2.db`는 바뀌지 않습니다) |
| 모든 시각이 몇 시간씩 어긋남 | 길 B에서 `V16_TIMEZONE`이 v1.6의 시간대와 달랐습니다. 대상 DB를 비우고 다시 합니다 |
| 첫 화면에 환영(관리자 만들기) 화면이 나옴 | `yona.secret`이 비어 있거나 기본 문자열입니다. 변환한 설정을 읽게 했는지 확인합니다 |
| 2단계 인증이나 LDAP 비밀번호를 읽지 못함 | `yona.secret`이 v1.6의 `application.secret`과 다릅니다. 같은 값으로 되돌립니다 |
| 메일이 오지 않음 | `yona.smtp.mock`이 `true`입니다(v1.6 기본 동작). `false`로 바꿉니다 |
| 저장소 화면이 비어 있음 | 4절의 복사를 하지 않았거나 `yona.data-dir`가 다릅니다 |
| 기존 풀 리퀘스트의 변경 내용이나 병합 결과가 비어 있거나 병합이 실패함 | Git 풀 리퀘스트 숨은 참조를 옮기지 않았습니다(이관 때 데이터 디렉터리를 알려 주지 않았거나 `--skip-git-refs`를 줬거나 길 C입니다). 4절의 `tools/migrate-git-refs.sh`를 돌립니다 |
| 이관 직후 모든 사용자가 로그아웃됨 | 정상입니다. 로그인 유지 쿠키 이름이 `yobi.token`에서 `yona.token`으로 바뀌었습니다 |
| 웹훅이 받는 쪽에서 거절됨 | `User-Agent`가 `Yobi-Hookshot`에서 `Yona-Hookshot`으로 바뀌었습니다. 받는 쪽의 조건을 고칩니다 |
| LDAP 로그인이 끊김 | v1.6은 최상위 `protocol`만 읽고 `ldap.protocol`은 무시했습니다. 변환기는 `ldap.protocol`을 옮기지 않습니다. 사이트 관리의 LDAP 화면에서 확인합니다 |

## 12. 이 절차가 보증하지 않는 것

- 검증은 공식 v1.6 1.16.0 설치의 H2 파일, v1.6 스키마로 만든 MariaDB 10.11의 합성 데이터, v1.6 내보내기 파일로 했습니다. **수만 건의 실제 운영 데이터에서의 소요 시간과 이상 값(깨진 날짜, 고아 행)은 확인하지 못했습니다.** 그래서 연습을 권합니다.
- 스크립트로 v2를 호출할 때는 CSRF 보호가 켜져 있습니다. 쓰기 요청은 먼저 화면을 한 번 가져와 받은 `XSRF-TOKEN` 쿠키 값을 `X-XSRF-TOKEN` 헤더로 보내야 합니다.
- 1.16.0보다 옛 v1.6 버전은 먼저 1.16.0으로 올려 v1.6의 DB 변경(evolutions)을 마친 뒤 이관하는 것을 권장합니다.
- 큰 첨부(CLOB) 본문이 `yona.lobs.db` 폴더에 있는 H2 설치와 시간대가 다른 서버에서의 시각은 따로 시험하지 못했습니다.
- 이 페이지는 서버를 옮기는 절차입니다. 2.0에서 새로 생긴 기능(Mercurial, 2단계 인증, OAuth 인가 서버, SSO, 감사 기록 등)은 [릴리스 노트](https://github.com/yona-projects/yona/releases/tag/v2.0.0-rc2)와 [Yona v2 위키](https://github.com/yona-projects/yona/blob/next/yona-v2-wiki/index.md)를 보십시오.
