# yona-cli 설치부터 사용까지

`yona-cli`(명령 이름 `yona`)는 Yona 서버의 REST API를 감싼 커맨드라인 도구입니다. GitHub CLI(`gh`)와 사용법이 같아서, 터미널에서 프로젝트, 이슈, 풀 리퀘스트, 위키를 다룰 수 있습니다. 이 문서는 설치, 로그인, 일상적인 사용, 스크립트 연동 순서로 설명합니다.

- 소스와 릴리스: https://github.com/yona-projects/yona-cli
- 대상 서버: Yona v2(`/-_-api/v1` REST)

## 1. 설치

### 1-1. 설치 스크립트(Linux, macOS)

```bash
curl -fsSL https://raw.githubusercontent.com/yona-projects/yona-cli/main/install.sh | sh
```

스크립트는 OS와 CPU(amd64, arm64)를 판별해 [GitHub Releases](https://github.com/yona-projects/yona-cli/releases)에서 바이너리를 받고, `checksums.txt`로 무결성을 확인한 뒤 `~/.local/bin`에 설치합니다.

| 환경 변수 | 뜻 | 기본값 |
|---|---|---|
| `YONA_INSTALL_DIR` | 설치 경로 | `$HOME/.local/bin` |
| `YONA_VERSION` | 설치할 버전 | 최신 릴리스 |

`~/.local/bin`이 `PATH`에 없으면 셸 설정에 추가하십시오.

### 1-2. 직접 내려받기(Windows 포함)

Releases 페이지에서 환경에 맞는 아카이브를 받습니다.

| 환경 | 파일 |
|---|---|
| Linux amd64, arm64 | `yona_<버전>_linux_amd64.tar.gz`, `yona_<버전>_linux_arm64.tar.gz` |
| macOS Intel, Apple Silicon | `yona_<버전>_darwin_amd64.tar.gz`, `yona_<버전>_darwin_arm64.tar.gz` |
| Windows amd64 | `yona_<버전>_windows_amd64.zip` |

압축을 풀면 실행 파일(`yona`, Windows는 `yona.exe`)과 `README.md`가 나옵니다. 실행 파일을 `PATH`에 있는 폴더에 두십시오. 받은 파일은 같은 릴리스의 `checksums.txt`와 비교해 확인할 수 있습니다.

```bash
sha256sum -c checksums.txt --ignore-missing
```

### 1-3. 소스에서 빌드

Go 도구체인이 필요합니다.

```bash
git clone https://github.com/yona-projects/yona-cli.git
cd yona-cli
go build -o bin/yona .
```

### 1-4. 설치 확인

```bash
yona --version
```

셸 자동 완성은 `yona completion bash`, `yona completion zsh`, `yona completion fish`, `yona completion powershell`로 만들 수 있습니다.

## 2. 로그인

### 2-1. 기기 인증(기본)

```bash
yona auth login --server https://yona.example.com
```

화면에 일회용 코드와 승인 주소가 나옵니다.

```text
! 먼저 아래 일회용 코드를 복사하세요: ZRND-BMQP
  브라우저에서 아래 주소를 열어 로그인하고 코드를 승인하세요:
  https://yona.example.com/users/device?user_code=ZRND-BMQP
  승인을 기다리는 중입니다...
```

브라우저에서 그 주소를 열어 로그인하고 코드를 승인하면 CLI가 토큰을 받아 설정 파일(`~/.config/yona-cli/config.yml`, 권한 0600)에 저장합니다. 기본으로 브라우저를 자동으로 열며, 원격 서버나 헤드리스 환경에서는 `--no-browser`를 주고 주소를 다른 기기에서 여십시오.

| 옵션 | 뜻 |
|---|---|
| `--no-browser` | 브라우저를 열지 않고 주소와 코드만 보여 줍니다 |
| `--scopes <목록>` | 요청할 권한 범위(쉼표나 공백으로 구분). 생략하면 서버 기본인 일반 범위 전체입니다 |
| `--no-git-setup` | Git 자격 증명 도우미 설정을 건너뜁니다 |

### 2-2. 발급받은 토큰으로 로그인

웹 화면(`/user/editform/tokens`)에서 미리 만든 토큰이 있으면 기기 인증 없이 저장할 수 있습니다.

```bash
yona auth login --server https://yona.example.com --token <토큰>
echo "<토큰>" | yona auth login --server https://yona.example.com --with-token
```

### 2-3. 상태 확인과 로그아웃

```bash
yona auth status     # 로그인한 서버, 사용자, 마스킹된 토큰
yona auth token      # 저장된 토큰 출력(스크립트용)
yona auth logout     # 저장된 로그인 정보 삭제
```

### 2-4. 서버와 토큰이 정해지는 순서

1. `--server`, `--token` 플래그
2. `YONA_HOST`, `YONA_TOKEN` 환경 변수
3. 설정 파일에 저장된 값(`yona auth login`이 기록)

서버가 여러 대이면 각각 로그인한 뒤 전환합니다.

```bash
yona server list                          # 로그인된 서버 목록(현재 서버에 * 표시)
yona server use https://other.example.com # 다시 로그인하지 않고 전환
```

## 3. Git 연동

`yona auth login`은 기본으로 Git 자격 증명 도우미를 설정합니다. 이후 해당 서버의 `git clone`과 `git push`가 저장된 토큰을 씁니다. 로그인할 때 `--no-git-setup`을 줬다면 나중에 한 번 실행하십시오.

```bash
yona auth setup-git
git clone https://yona.example.com/acme/widgets
```

Yona의 HTTP 저장소 주소는 `https://서버/소유자/프로젝트` 형식이며 `.git`을 붙이지 않습니다.

## 4. 프로젝트 지정 방법

대부분의 명령은 대상 프로젝트를 `-R owner/project`(`--repo`)로 받습니다. 저장소 안에서 실행하면 `git remote get-url origin`에서 소유자와 프로젝트를 자동으로 알아내므로 생략할 수 있습니다. Git 저장소 밖에서 `-R` 없이 실행하면 오류가 납니다.

이 문서의 예시는 `acme/widgets`를 씁니다.

## 5. 따라 해 보기

### 5-1. 프로젝트

```bash
yona project create acme/widgets --overview "위젯 프로젝트" --scope PUBLIC --vcs GIT
yona project list acme
yona project view acme/widgets
yona project edit acme/widgets --default-branch master
yona project fork acme/widgets --to-name widgets-fork
```

프로젝트 만들기는 토큰의 권한 범위에 따라 서버가 거절할 수 있습니다. `project delete <owner/project> --yes`는 되돌릴 수 없습니다.

### 5-2. 이슈

```bash
yona issue create -R acme/widgets --title "첫 이슈" --body "본문입니다"
yona issue list -R acme/widgets
yona issue view 1 -R acme/widgets
yona issue comment 1 -R acme/widgets --body "댓글"
yona issue close 1 -R acme/widgets
yona issue reopen 1 -R acme/widgets
yona issue list -R acme/widgets --state all --json number,title,state
```

목록 필터는 `--state open|closed|all`, `--assignee`, `--author`, `--label`(반복 지정하면 모두 가진 이슈), `--created-since`, `--created-until`입니다. 기간은 `2026-02-01`처럼 날짜만 쓰면 UTC 0시이고, ISO-8601 시각도 됩니다. `--created-since`는 이상, `--created-until`은 미만입니다.

그 밖에 `yona issue edit`(제목, 본문, 담당자, 라벨), `yona issue transfer <번호> --to <owner/project>`(다른 프로젝트로 이동), `yona issue status`(내 이슈 현황)가 있습니다.

### 5-3. 라벨과 태그

```bash
yona label create -R acme/widgets --name bug --color '#ff0000' --category 종류
yona label list -R acme/widgets
yona tag create v1.0 -R acme/widgets --target master --message "첫 릴리스"
yona tag list -R acme/widgets
```

`--message`를 주면 주석 태그(annotated), 생략하면 가벼운 태그(lightweight)가 만들어집니다. 태그 삭제는 프로젝트 관리자 권한이 필요합니다.

### 5-4. 풀 리퀘스트

fork에서 브랜치를 올린 뒤 원 프로젝트로 풀 리퀘스트를 엽니다.

```bash
yona project fork acme/widgets --to-name widgets-fork
git push https://yona.example.com/acme/widgets-fork feature

yona pr create -R acme/widgets --title "기능 추가" --body "본문" \
  --from acme/widgets-fork --from-branch feature --to-branch master
yona pr list -R acme/widgets
yona pr view 1 -R acme/widgets
yona pr diff 1 -R acme/widgets
yona pr review 1 -R acme/widgets --comment --body "확인했습니다"   # --approve, --request-changes도 있습니다
yona pr checkout 1 -R acme/widgets                                   # 로컬 브랜치 pr-1로 가져오기
yona pr merge 1 -R acme/widgets --method squash --json state,mergeMethod
```

| 명령 | 설명 |
|---|---|
| `pr merge --method merge\|squash\|rebase` | 병합 방식. 생략하면 프로젝트 기본 방식이며, 프로젝트가 허용하지 않은 방식은 서버가 거절합니다 |
| `--commit-title`, `--commit-message` | 스쿼시 병합 커밋의 제목과 본문 |
| `pr edit --add-reviewer ID[,ID]`, `--remove-reviewer ID[,ID]` | 리뷰어 추가와 제거 |
| `pr list --state open\|closed\|merged\|all` | 상태 필터. `--author`, `--review-requested`, `--label`, `--sort updated\|created`, 기간 옵션(`--created-since`, `--merged-since` 등)도 있습니다 |
| `pr comment`, `pr close`, `pr reopen` | 댓글, 닫기, 다시 열기 |

### 5-5. 위키

```bash
yona wiki create Home -R acme/widgets --content "# 환영합니다" --message "첫 페이지"
yona wiki list -R acme/widgets
yona wiki view Home -R acme/widgets
yona wiki edit Home -R acme/widgets --content-file page.md      # 표준입력은 --content-file -
yona wiki history Home -R acme/widgets
yona wiki attach ./diagram.png -R acme/widgets                  # 본문에 넣을 마크다운 조각을 출력
yona wiki file diagram.png -R acme/widgets > diagram.png        # 첨부 내려받기
```

- 페이지는 제목으로 가리키며, 제목의 공백은 하이픈이 됩니다(`My Page`와 `My-Page`는 같은 페이지).
- `edit`에 `--new-title`만 주면 이름만 바뀝니다.
- `wiki view --revision <커밋>`으로 옛 시점의 내용을, `wiki diff <커밋> <제목>`과 `wiki compare <리비전A> <리비전B> <제목>`으로 변경 내용을 볼 수 있습니다.
- 위키 읽기는 프로젝트를 읽을 수 있으면 되고, 쓰기는 프로젝트 구성원이어야 합니다.

### 5-6. 검색, 조직, 내 현황

```bash
yona search issues 로그인
yona search prs 병합
yona search projects widgets
yona org list
yona org view acme
yona status      # 내가 담당한 것, 리뷰 요청, 멘션, 최근 알림
```

### 5-7. 관리 명령

```bash
yona admin webhook create --repo acme/widgets --url https://example.com/hook --git-push
yona admin webhook delete 1 --repo acme/widgets
yona admin permission list --repo acme/widgets
yona admin permission add <loginId> --repo acme/widgets
yona admin backup export -o backup.zip     # 사이트 매니저 전용
```

`admin backup import <파일>`은 기존 데이터를 완전히 교체하므로 신중히 쓰십시오.

## 6. 출력과 스크립트 연동

- **JSON 출력**: 목록과 조회 명령에 `--json 필드1,필드2`를 주면 그 필드만 JSON으로 나옵니다. 필드 목록은 필수입니다. `jq`와 함께 쓰기 좋습니다.
- **개수 제한**: `-L, --limit <N>`
- **브라우저로 열기**: `--web`(목록, 조회 명령), 또는 `yona browse`, `yona browse issue 42`, `yona browse pr 7`
- **원시 API 호출**: `gh api`와 같은 개념입니다.

```bash
yona api /-_-api/v1/owners/acme/projects
yona api -X PATCH -f title=hello -f body=world /-_-api/v1/owners/acme/projects/widgets/issues/1
```

- **별칭**: `yona alias set pv "pr view"`로 만들고 `yona pv 1`처럼 씁니다. 목록은 `yona alias list`, 삭제는 `yona alias delete`입니다.
- **CI와 봇**: 권한을 좁힌 Fine-grained 토큰을 발급해 호출마다 넘기면 설정 파일을 건드리지 않습니다.

```bash
YONA_HOST=https://yona.example.com YONA_TOKEN=<제한된 토큰> yona issue list -R acme/widgets
yona issue list -R acme/widgets --token <제한된 토큰>
```

## 7. 문제 해결

| 증상 | 확인할 것 |
|---|---|
| `로그인된 yona 서버가 없습니다` | `yona auth login --server <주소>`를 실행합니다 |
| `HTTP 401` | 토큰이 만료되었거나 지워졌습니다. 다시 로그인합니다 |
| `HTTP 403` | 토큰의 권한 범위가 부족합니다. `--scopes`를 주고 다시 로그인하거나 범위가 넓은 토큰을 씁니다 |
| `HTTP 404 no pull request by request` 등 | 프로젝트 이름(`-R`)과 번호를 확인합니다 |
| `HTTP 400 no branch by request` | 그 브랜치가 서버 저장소에 아직 없습니다. 먼저 `git push`합니다 |
| `-R` 없이 실행하면 오류 | Git 저장소 밖이거나 `origin`이 Yona 주소가 아닙니다. `-R owner/project`를 줍니다 |
| `git clone`에서 저장소를 찾지 못함 | 주소 끝에 `.git`을 붙이지 않았는지 확인합니다 |

## 8. 설정 파일과 삭제

- 설정과 토큰: `~/.config/yona-cli/config.yml`(권한 0600). `yona config list`로 설정 가능한 키를 볼 수 있습니다.
- 삭제: `yona auth logout`으로 로그인 정보를 지우고 실행 파일을 삭제합니다.

## 9. 이 문서의 확인 범위

Yona 2.0.0-rc2 서버에 `yona` 0.1.0을 연결해 기기 인증 로그인, Git 자격 증명 도우미를 통한 clone과 push, 프로젝트, 이슈, 라벨, 위키(첨부 포함), 태그, fork, 풀 리퀘스트(생성, 리뷰, 체크아웃, 스쿼시 병합), 검색, 별칭, 웹훅 생성, 로그아웃을 실행해 확인했습니다.
