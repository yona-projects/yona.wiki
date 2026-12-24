본 문서는 Yona V2 설치 방법을 다루고 있습니다. 서버를 새로 설치하는 절차는 [[Yona 2.0 설치하기|Yona 2.0 설치하기]]에 있습니다.

## v1.6에서 옮겨 오는 경우

이미 Yona v1.6을 운영하고 있다면 새로 설치하지 말고 [[Yona v1.6에서 2.0.0-rc2로 이전하기|Yona v1.6에서 2.0.0-rc2로 이전하기]]를 따라 하십시오. 이슈, 게시글, 사용자, 저장소, 첨부 파일을 V2로 옮기는 순서를 설명합니다.

옮기는 방법은 v1.6이 쓰는 데이터베이스에 따라 다릅니다.

| v1.6의 데이터베이스 | 방법 |
|---|---|
| MariaDB, MySQL | 길 A: 같은 데이터베이스에서 제자리로 이관합니다 |
| H2 파일(공식 배포의 기본값) | 길 B: 옛 H2 파일을 변환 도구로 읽어 새 데이터베이스에 넣습니다 |
| 데이터베이스 종류를 바꾸고 싶은 경우 | 길 B(H2에서 출발) 또는 길 C(v1.6의 내보내기 파일 사용) |

- V2는 **Java 25 이상**에서 실행됩니다. v1.6에서 쓰던 Java 8로는 시작하지 않습니다.
- 어느 방법이든 저장소와 첨부 파일은 따로 옮기고, Git 저장소는 풀 리퀘스트 숨은 참조의 이름도 바꿔야 합니다.
- 시작하기 전에 반드시 백업하고, 백업본으로 먼저 연습하십시오.

## 설치한 뒤 함께 쓰는 도구

아래 두 도구는 사용자의 컴퓨터에 설치하며, 서버에는 따로 설치할 것이 없습니다. 둘 다 **Yona V2 서버 전용**이므로 v1.6 서버에는 연결할 수 없습니다.

| 도구 | 쓰는 곳 | 할 수 있는 일 | 매뉴얼 | 내려받기 |
|---|---|---|---|---|
| **yona-cli** | 터미널, 스크립트, CI | 프로젝트, 이슈, 풀 리퀘스트, 위키 다루기 | [yona-cli 설치부터 사용까지](https://github.com/yona-projects/yona/wiki/yona-cli-%EC%84%A4%EC%B9%98%EB%B6%80%ED%84%B0-%EC%82%AC%EC%9A%A9%EA%B9%8C%EC%A7%80) | [GitHub 릴리스](https://github.com/yona-projects/yona-cli/releases) |
| **yonaco** | VS Code | 이슈 보기와 만들기, 댓글, 커밋 메시지의 이슈 번호 자동 완성 | [Yona VS Code 확장(yonaco) 사용하기](https://github.com/yona-projects/yona/wiki/Yona-VS-Code-%ED%99%95%EC%9E%A5%28yonaco%29-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0) | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=yonaprojects.yona-issue-tracker) |

### yona-cli

터미널에서 Yona를 다루는 명령줄 도구이며, 명령 이름은 `yona`입니다. GitHub CLI(`gh`)와 사용법이 같습니다. Linux, macOS, Windows에서 쓸 수 있습니다.

Linux와 macOS에서는 다음과 같이 설치하고 로그인합니다. Windows에서는 릴리스 페이지에서 압축 파일을 받습니다.

```bash
curl -fsSL https://raw.githubusercontent.com/yona-projects/yona-cli/main/install.sh | sh
yona auth login --server https://yona.example.com
```

로그인하면 Git 자격 증명도 함께 설정되어, 그 서버의 `git clone`과 `git push`에 같은 로그인 정보를 씁니다.

### yonaco (VS Code 확장)

VS Code 안에서 Yona 이슈를 다루는 확장입니다. Marketplace에는 **Yona Issue Tracker for VS Code**라는 이름으로 올라가 있고, `yonaco`는 소스 저장소의 이름입니다. VS Code 1.90 이상이 필요합니다.

```bash
code --install-extension yonaprojects.yona-issue-tracker
```

설치한 뒤 서버 주소를 등록하고, Yona 웹의 **설정 → 개인 액세스 토큰**에서 만든 토큰으로 로그인합니다. 인터넷에 연결되지 않은 환경에서 설치하는 방법과 사설 CA 인증서를 지정하는 방법은 매뉴얼에 있습니다.
