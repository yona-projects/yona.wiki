Welcome to the yona wiki!

21세기 협업 개발 플랫폼 Yona에 오신 것을 환영합니다.

### 참고 사이트
* Yona 공식 사이트: http://yona.dev
  * Yona 데모서버: ~http://repo.yona.io~ (현재 작동하지 않음)
  * Yona 구경서버: https://yona.beeto.kr (위키 관리자의 개인 서버(1.16). 가입 신청 받지 않아요. 구경만 해주세요.)
  * Yona 다운로드: https://github.com/yona-projects/yona/releases
* Yona 사용자그룹 채널: [Telegram Group Chat](https://telegram.me/joinchat/A-3VSTyfpszxjOcW2IzR2g)
* Yona 개발 문서: [한국어 버전](https://github.com/yona-projects/yona/tree/master/docs/ko)

### 읽어보기
* [[Yona가 무엇인가?|Yona가 무엇인가?]]
* [[왜 Yona를 써야 하나?|왜 Yona를 써야 하나?]]
* [[Yona 배포 라이선스|Yona 배포 라이선스]]
* [[Yona 2.0 화면 둘러보기|Yona 2.0 화면 둘러보기]] - 이슈, 코드, 리뷰, 위키, 관리 화면
* [[Yona 설치 환경|Yona 설치 환경]] - HW/SW 요구사양
* [Yona 버전별 릴리즈 정보](https://github.com/yona-projects/yona/tags)
* [[Yona 개발 원칙과 철학]]

### Yona 설치 및 업그레이드 
* Yona 설치하기
  * [[Yona 2.0 설치하기|Yona 2.0 설치하기]] - 시스템 설치(기본), 컨테이너, Helm / PostgreSQL 권장
  * [[Yona 설치하기|Yona 설치하기]]
  * [소스코드를 직접 내려 받아서 실행하기](https://repo.yona.io/yona-projects/yona/post/5)
  * [[라즈베리 파이에 Yona 설치하기|라즈베리 파이에 Yona 설치하기]] - 리눅스 환경에서의 설치
  * [Kenu 님의 Yona 설치 동영상](https://www.youtube.com/watch?v=B3Q2FVXZWBM) - Amazon AWS + nginx

* Yona 업그레이드
  * [[Yona 업그레이드|Yona 업그레이드]]
    * [[yobi 0.7x 에서 yobi 0.8.x 로 업그레이드 하기|yobi 0.7x 에서 yobi 0.8.x 로 업그레이드 하기]]
    * [[Yobi에서 Yona로 업그레이드|Yobi에서 Yona로 업그레이드]]
  * [[Yona 1.3으로 업그레이드 하기|Yona 1.3으로 업그레이드 하기]] **(중요!!)**
  * [[Yona 1.9.0 업그레이드 하기(라즈베리파이)|Yona 1.9.0 업그레이드 하기(라즈베리파이)]]
  * [[Yona 2.0 업그레이드 하기|Yona 2.0 업그레이드 하기]]
  * [[Yona v1.6에서 2.0.0-rc2로 이전하기|Yona v1.6에서 2.0.0-rc2로 이전하기]] - MariaDB, H2, 내보내기 파일
  * [[Yona 업그레이드용 쉘 스크립트|Yona 업그레이드용 쉘 스크립트]] - 1.3 버전 이상용/리눅스

### Yona 명령줄 도구
* [[yona-cli 설치부터 사용까지|yona-cli 설치부터 사용까지]] - 터미널에서 프로젝트, 이슈, 풀 리퀘스트, 위키 다루기
* [[Yona VS Code 확장(yonaco) 사용하기|Yona VS Code 확장(yonaco) 사용하기]] - VS Code에서 이슈 보기, 만들기, 댓글, 커밋 메시지 자동 완성

### Yona AI 연동과 운영 관측
* [[Yona MCP 서버 사용하기|Yona MCP 서버 사용하기]] - Claude Code, Codex 같은 AI 에이전트 연결(사용자, 관리자)
* [[Yona 관측성 사용하기|Yona 관측성 사용하기]] - 지표, 추적, 로그를 OpenTelemetry로 내보내고 Grafana로 보기(운영자, 사용자)

### Yona 설정하기
* Yona 환경변수 설정하기 - Yona 사용자 데이터 위치 지정
  * [[YONA_DATA 설정 (v1.3 이후 버전)|YONA_DATA 설정 (v1.3 이후 버전)]]
  * [[YONA_DATA 설정 (v1.3 이후 버전) (Windows)]]
  * [[자바 환경 변수 설정|자바 환경 변수 설정]] - 사용 메모리 용량 범위 지정
  * [[사용 포트 변경하기|사용 포트 변경하기]] - 기본값 9000에서 변경

* application.conf 파일 설정하기 - 수정 후 Yona 재실행 필요(가급적 종료 후 수정)
  * [[Yona 메일서버 설정|Yona 메일서버 설정]]
  * [[첨부파일 최대 용량 수정하기|첨부파일 최대 용량 수정하기]]

* 웹서버 설정
  * [[Windows 에서 9000 포트 없애고 서브도메인으로 접속하기 (IIS Reverse proxy 사용)]]
  * [repo.yona.io 서버 구성 사례](https://repo.yona.io/yona-projects/yona-help/post/5)

### Yona 관리 방법
* [Yona 데이터 백업](https://github.com/yona-projects/yona/blob/master/docs/ko/yona-backup-restore.md)
* MariaDB 관리하기 
  * [[MariaDB 재시작 방법|MariaDB 재시작 방법]]
  * [[MariaDB 767 byte 에러 대책|MariaDB 767 byte 에러 대책]]
  * [[MariaDB 백업 및 이전 복구 방법|DB 백업 및 이전 복구 방법]]
* [[Yona 종료하기|Yona 종료하기]]
* 부팅 시 Yona 자동 실행하기
  * [[Linux|부팅 시 Yona 자동 실행하기(리눅스)]]
  * [Windows (서비스 등록)](https://repo.yona.io/hyunseogi/JHS_TEST/post/2)
* [[관리자 암호를 잊어버렸을 때]]
* [[Maria DB 내용을 잃어버린 상태에서의 복구 방법]]
* [[게스트계정(Guest Account) 처리와 게스트 계정의 권한]]
* [Yona 이슈/코드 주고받기 등에 대해 Slack 연동하기](https://repo.yona.io/yona-projects/yona-help/post/6)


### 이전(Migration)

* [레드마인(Redmine) to Yona](https://github.com/hurcy/redmine-to-yona)
* [Yona에서 Github으로 이사가는 방법 - Yona to Github](https://repo.yona.io/yona-projects/yona-help/post/4)
* [Yona에서 다른 Yona로 특정 프로젝트만 옮기기](https://github.com/yona-projects/yona-export)

### 기타
* [Yona C# Issue Helper](https://github.com/lotiony/YonaHelper)
* [Yona Installer](https://github.com/yona-projects/yona-install)