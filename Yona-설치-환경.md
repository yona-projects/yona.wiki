> **알림**: yona는 2026년에 legacy(Play 2.3/Java 8/Ebean) 스택에서 **Spring Boot 4 / Kotlin / JPA / JDK 21**
> 스택으로 전면 재작성됐습니다. 이 문서는 그 새 스택 기준으로 갱신한 내용입니다 — Java 8/Play 시절
> 정보(예: "Yona 1.16", "Oracle JAVA 8")를 보신 적이 있다면 더 이상 유효하지 않습니다. 자세한 배경은
> 저장소 [README](https://github.com/yona-projects/yona#readme)의 "Yona (New): 무엇이 바뀌었나" 절과
> [docs/guide/system-requirements.md](https://github.com/yona-projects/yona/blob/next/docs/guide/system-requirements.md)를
> 참고하세요.

### HW 사양
 - CPU : x86_64, ARM64(Apple Silicon 포함) 등 **JDK 21**이 구동되는 CPU면 동작합니다.
 - RAM : 최소 2GB 이상 권장. Spring Boot 4 + Hibernate/JPA 스택이라 legacy(Play/Java 8, 1GB대)보다
   요구 메모리가 늘었습니다 — 다만 정확한 운영 환경 벤치마크 수치는 아직 별도로 측정·문서화되지
   않았으니(과장된 특정 수치를 단정하지 않습니다), 실제 배포 전에는 부하 테스트(k6/Locust 등)로
   직접 확인하는 것을 권장합니다.
 - 라즈베리 파이 등 소형 PC : JDK 21(aarch64) 빌드가 정상 동작하는 기종이면 이론상 가능하지만,
   이 위키의 기존 "라즈베리 파이3에 Yona 설치하기" 문서는 legacy Java 8/Play 버전 기준으로 작성된
   것이라 새 스택에는 그대로 적용되지 않습니다 — 재검증이 필요합니다.

### SW 사양
 - OS : 리눅스, 윈도우, macOS 등 JDK 21 실행이 가능한 OS면 됩니다(리눅스 권장).
 - 필수 런타임 : **JDK 21** (Oracle JDK 8 아님 — legacy Yona는 Java 8 전용이었지만, 새 yona는
   `build.gradle.kts`의 `java.toolchain.languageVersion`이 JDK 21을 요구합니다).
 - 빌드 도구 : Gradle(저장소에 포함된 `gradlew`/`gradlew.bat` 래퍼로 별도 설치 없이 사용 가능).
 - 데이터베이스 : 아래 중 하나를 선택해서 사용합니다(`spring.profiles.active`로 지정).

   | 프로파일 | DB |
   |---|---|
   | `mariadb` (기본값) | MariaDB |
   | `postgres` | PostgreSQL |
   | `mysql` | MySQL |
   | `mssql` | Microsoft SQL Server |
   | `cubrid` | CUBRID |
   | `h2` | H2(내장형) — 별도 DB 서버/Docker 설치 없이 파일 기반으로 바로 실행 가능 |

   로컬 개발/평가용으로 DB 서버 설치 없이 바로 써보려면 H2 프로파일을 쓰면 됩니다:
   ```bash
   ./gradlew bootRun --args='--spring.profiles.active=h2'
   ```
 - Git : v1.6.6 이상 (Git 저장소 호스팅 기능을 쓰는 경우).
 - 클라이언트(브라우저) : 최신 Chrome/Firefox/Safari/Edge 권장. legacy처럼 특정 구버전(IE10+,
   Chrome 30+ 등)을 명시적으로 검증·명문화한 적은 아직 없습니다 — evergreen 브라우저 기준으로
   만들어졌다는 의미이며, 별도의 브라우저 호환성 매트릭스가 있는 것은 아닙니다.

### 빌드 & 실행
```bash
# Linux / macOS
./gradlew bootRun

# Windows
gradlew.bat bootRun
```
자세한 배포용 실행 방법(jar 빌드, systemd 서비스 등록 등)은
[docs/guide/run-and-restart.md](https://github.com/yona-projects/yona/blob/next/docs/guide/run-and-restart.md)를
참고하세요.
