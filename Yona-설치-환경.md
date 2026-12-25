이 문서는 Yona 2.0(2.0.0-rc2 기준)을 설치하는 데 필요한 환경을 설명합니다. 설치 순서는 [[Yona 2.0 설치하기|Yona 2.0 설치하기]]에 있습니다.

### HW 사양

- CPU: Java 25가 동작하는 x86_64 또는 ARM64
- RAM: 2GB 이상을 권장합니다. 데이터베이스를 같은 서버에서 운영하면 그만큼 더 필요합니다.
- 디스크: 저장소와 첨부 파일의 크기에 맞춥니다. 데이터 폴더가 있는 디스크의 여유 공간이 5%보다 적으면 상태 확인이 `DOWN`을 돌려줍니다.

### SW 사양

- OS: Java 25를 실행할 수 있는 리눅스, Windows, macOS(리눅스 권장)
- **Java 25 이상**: 실행에는 JRE로 충분합니다. v1.6의 H2 파일을 옮기는 변환 도구에는 JDK가 필요합니다.
- 데이터베이스: 아래 중 하나를 고릅니다.

  | 데이터베이스 | 비고 |
  |---|---|
  | **PostgreSQL** | 권장 |
  | MariaDB, MySQL | 문자 집합은 `utf8mb4`, 정렬 규칙은 `utf8mb4_bin` |
  | Microsoft SQL Server | `READ_COMMITTED_SNAPSHOT`을 켭니다 |
  | CUBRID | 데이터베이스를 UTF-8 로캘로 만듭니다 |
  | H2 파일 | 별도 서버가 필요 없습니다. 시험용이나 아주 작은 규모에만 씁니다 |

  사용할 데이터베이스는 `spring.datasource.url` 설정으로 정합니다.
- 브라우저: 최신 Chrome, Firefox, Safari, Edge

### 네트워크 포트

| 포트 | 용도 |
|---|---|
| 8080 | 웹(기본값, `server.port`로 변경) |
| 2222 | 내장 SSH 서버(기본은 꺼짐, `yona.ssh.mina.port`로 변경) |

### 컨테이너와 쿠버네티스

Docker Compose와 Helm으로도 설치할 수 있습니다. 배포 파일은 [yona 저장소의 deploy](https://github.com/yona-projects/yona/tree/next/deploy) 폴더에 있습니다.

### v1.6을 쓰는 경우

v1.6은 Java 8에서 실행되며 이 문서의 환경과 다릅니다. 2.0으로 옮기는 방법은 [[Yona v1.6에서 2.0.0-rc2로 이전하기|Yona v1.6에서 2.0.0-rc2로 이전하기]]를 보십시오.
