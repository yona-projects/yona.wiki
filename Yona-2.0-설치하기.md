이 문서는 Yona 2.0.0-rc2 서버를 **새로 설치하는 방법**을 설명합니다. 운영 중인 v1.6을 옮기려면 이 문서 대신 [[Yona v1.6에서 2.0.0-rc2로 이전하기|Yona v1.6에서 2.0.0-rc2로 이전하기]]를 따라 하십시오.

## 1. 설치 방법 고르기

| 방법 | 알맞은 경우 | 절 |
|---|---|---|
| **시스템 설치(기본)** | 리눅스 서버 한 대에서 서비스로 운영합니다 | [2절](#2-시스템-설치-기본) |
| 컨테이너 배포 | Docker로 Yona와 데이터베이스를 함께 띄웁니다 | [3절](#3-컨테이너-배포) |
| Helm 배포 | 이미 운영하는 쿠버네티스 클러스터에 Yona와 데이터베이스를 함께 올립니다 | [4절](#4-helm-배포) |

특별한 이유가 없다면 시스템 설치를 권합니다. 어느 방법이든 다음은 같습니다.

- **데이터베이스는 PostgreSQL을 권장합니다.** MariaDB, MySQL, SQL Server, CUBRID도 쓸 수 있습니다. H2 파일은 시험용이나 아주 작은 규모에만 쓰십시오.
- **Java 25 이상**이 필요합니다. 컨테이너와 Helm 배포는 이미지 안에 들어 있습니다.
- 서버는 한 대만 띄웁니다. 두 서버가 같은 데이터 폴더를 함께 쓰면 안 됩니다.
- 데이터 폴더가 있는 디스크의 여유 공간을 **5% 이상** 유지하십시오. 그보다 적으면 상태 확인이 `DOWN`(HTTP 503)을 돌려줍니다.

아래 예시의 `yona.example.com`과 비밀번호는 실제 값으로 바꾸십시오.

## 2. 시스템 설치 (기본)

### 2-0. 한 줄로 설치하기

아래 명령을 실행하고 질문에 답하면 Java, PostgreSQL, Yona 서비스를 한 번에 설치합니다. `sudo`를 쓸 수 있는 일반 사용자로 실행합니다.

```bash
curl -fsSL https://github.com/yona-projects/yona/releases/latest/download/bootstrap.sh | bash
```

- 대부분의 질문은 Enter를 눌러 기본값을 쓰면 됩니다. 데이터베이스 비밀번호는 직접 정합니다.
- 설치가 끝나면 [2-7절](#2-7-관리자-계정-만들기)에서 관리자 계정을 만듭니다. HTTPS로 운영하려면 [2-6절](#2-6-https-프록시-연결)의 프록시도 연결합니다.
- 설치에 실패하면 이번에 만든 파일과 설정을 되돌립니다. 이미 설치된 패키지(Java, PostgreSQL)는 남습니다.
- 파일은 `/opt/yona`(설정은 `/opt/yona/conf`)와 `/var/lib/yona`에 놓입니다. 자세한 내용은 `/opt/yona/INSTALL-REPORT.md`에 적힙니다.
- 스크립트를 먼저 읽어 보거나 옵션을 쓰려면 [yona-install](https://github.com/yona-projects/yona-install) 저장소를 보십시오. Windows용 설치 프로그램도 그곳에 있습니다.

설치 과정을 직접 제어하려면 2-1절부터 차례대로 진행합니다. 두 방법을 섞어 쓰지는 마십시오.

아래 절차는 Ubuntu 24.04와 PostgreSQL을 기준으로 설명합니다. 다른 배포판에서는 패키지 설치 명령만 다릅니다.

### 2-1. Java와 PostgreSQL 설치

```bash
sudo apt update
sudo apt install openjdk-25-jre-headless postgresql
java -version
```

배포판에 Java 25 패키지가 없으면 [Eclipse Temurin](https://adoptium.net/temurin/releases/?version=25)을 설치하고, 2-5절의 `/usr/bin/java`를 설치한 경로로 바꿉니다.

### 2-2. 데이터베이스 만들기

테이블은 서버가 처음 시작할 때 만듭니다. 빈 데이터베이스와 사용자만 준비합니다.

```bash
sudo -u postgres psql <<'SQL'
CREATE USER yona WITH PASSWORD 'change-this-db-password';
CREATE DATABASE yona OWNER yona ENCODING 'UTF8' TEMPLATE template0;
SQL
```

<details>
<summary>MariaDB를 쓰는 경우</summary>

```sql
CREATE DATABASE yona DEFAULT CHARACTER SET utf8mb4 DEFAULT COLLATE utf8mb4_bin;
CREATE USER 'yona'@'localhost' IDENTIFIED BY 'change-this-db-password';
GRANT ALL PRIVILEGES ON yona.* TO 'yona'@'localhost';
```

2-4절의 접속 주소는 `jdbc:mariadb://localhost:3306/yona`로 적습니다.

</details>

### 2-3. 계정과 폴더, 서버 파일 준비

```bash
sudo useradd --system --home-dir /var/lib/yona --shell /usr/sbin/nologin yona
sudo install -d -o yona -g yona -m 750 /var/lib/yona
sudo install -d -m 755 /opt/yona
sudo install -d -o root -g yona -m 750 /etc/yona

sudo curl -fL -o /opt/yona/yona.jar \
  https://github.com/yona-projects/yona/releases/download/v2.0.0-rc2/yona-2.0.0-rc2.jar
sha256sum /opt/yona/yona.jar
```

출력된 값이 [릴리스 페이지](https://github.com/yona-projects/yona/releases/tag/v2.0.0-rc2)에 적힌 SHA-256과 같은지 확인하십시오.

| 경로 | 내용 |
|---|---|
| `/opt/yona/yona.jar` | 서버 파일 |
| `/etc/yona/application.properties` | 설정 |
| `/var/lib/yona` | 저장소, 첨부 파일, 비밀 키, 로그 |

### 2-4. 설정 파일

`/etc/yona/application.properties`를 만듭니다. HTTPS 프록시 뒤에서 운영하는 예입니다.

```properties
server.port=8080
server.address=127.0.0.1
yona.data-dir=/var/lib/yona

spring.datasource.url=jdbc:postgresql://localhost:5432/yona
spring.datasource.username=yona
spring.datasource.password=change-this-db-password

yona.hostname=yona.example.com
yona.scheme=https
server.forward-headers-strategy=framework

yona.smtp.mock=true
```

비밀번호가 들어 있으므로 다른 사용자가 읽지 못하게 합니다.

```bash
sudo chown root:yona /etc/yona/application.properties
sudo chmod 640 /etc/yona/application.properties
```

- `spring.datasource.url`을 빠뜨리면 메모리 데이터베이스로 시작하고, **서버를 끄면 데이터가 모두 사라집니다.**
- `yona.hostname`은 저장소 주소와 메일의 링크에 쓰입니다. 운영 서버에서는 반드시 정하십시오.
- 프록시 없이 사내망에서 바로 접속한다면 `server.address`, `yona.scheme`, `server.forward-headers-strategy` 줄을 빼고 `yona.port=8080`을 더합니다. 이때 접속 주소는 `http://yona.example.com:8080`입니다.
- `yona.smtp.mock=true`는 메일을 실제로 보내지 않는 설정입니다. 메일을 보내려면 [5절](#5-메일과-ssh-설정)을 보십시오.

### 2-5. 서비스로 등록하고 시작하기

`/etc/systemd/system/yona.service`를 만듭니다.

```ini
[Unit]
Description=Yona
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
User=yona
Group=yona
WorkingDirectory=/var/lib/yona
ExecStart=/usr/bin/java -XX:MaxRAMPercentage=50 -jar /opt/yona/yona.jar --spring.config.additional-location=file:/etc/yona/
Restart=on-failure
RestartSec=5
SuccessExitStatus=143
TimeoutStopSec=60
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now yona
curl http://localhost:8080/-_-actuator/health
```

`"status":"UP"`이 나오면 시작된 것입니다. 첫 시작은 테이블을 만드느라 조금 더 걸립니다. 문제가 있으면 `journalctl -u yona -f`로 로그를 확인합니다.

### 2-6. HTTPS 프록시 연결

nginx를 쓰는 예입니다. 인증서 경로는 실제 경로로 바꿉니다.

```nginx
server {
    listen 443 ssl;
    server_name yona.example.com;
    ssl_certificate     /etc/ssl/yona/cert.pem;
    ssl_certificate_key /etc/ssl/yona/key.pem;

    client_max_body_size 0;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_request_buffering off;
        proxy_buffering off;
        proxy_read_timeout 600s;
    }
}
```

`client_max_body_size 0`은 큰 `git push`와 첨부 파일이 막히지 않게 합니다.

### 2-7. 관리자 계정 만들기

1. 브라우저로 접속하면 환영 화면이 나옵니다. 관리자(`admin`)의 이름, 이메일, 비밀번호를 정합니다. 비밀번호는 8자 이상이어야 하며, 흔한 비밀번호는 거절됩니다.

   ![관리자 계정을 만드는 환영 화면](images/yona-2.0/setup-admin.png)

2. 저장한 뒤 서버를 다시 시작합니다.

   ```bash
   sudo systemctl restart yona
   ```

   ![서버를 다시 시작하라는 안내 화면](images/yona-2.0/setup-restart.png)

3. `admin`으로 로그인해 사이트 관리(`/admin`)가 열리면 설치가 끝난 것입니다.

> **주의:** 관리자를 정하기 전에는 접속한 사람 누구나 이 화면을 볼 수 있습니다. 외부에 공개하기 전에 이 단계를 마치십시오.

설치한 뒤 볼 수 있는 화면은 [[Yona 2.0 화면 둘러보기|Yona 2.0 화면 둘러보기]]에 있습니다.

## 3. 컨테이너 배포

Docker와 Docker Compose로 Yona와 PostgreSQL을 함께 띄웁니다. 배포 파일은 [yona 저장소의 deploy](https://github.com/yona-projects/yona/tree/next/deploy) 폴더에 있고, 이미지는 [`ghcr.io/yona-projects/yona`](https://github.com/yona-projects/yona/pkgs/container/yona)에서 받습니다. 이미지는 amd64와 arm64를 지원합니다.

### 3-1. 배포 파일 받기

```bash
git clone --depth 1 -b next https://github.com/yona-projects/yona.git
cd yona
```

이미지는 [3-3절](#3-3-시작과-관리자-설정)에서 시작할 때 자동으로 받습니다. `latest` 태그는 없으므로 버전을 꼭 적습니다.

서버가 인터넷에 접속할 수 없으면 다른 컴퓨터에서 이미지를 파일로 저장해 옮깁니다. PostgreSQL 이미지(`postgres:16`)도 같은 방법으로 옮깁니다.

```bash
# 인터넷이 되는 컴퓨터
docker pull ghcr.io/yona-projects/yona:2.0.0-rc2
docker save -o yona-image.tar ghcr.io/yona-projects/yona:2.0.0-rc2

# 서버
docker load -i yona-image.tar
```

두 컴퓨터의 CPU 종류가 다르면 `docker pull`에 `--platform linux/amd64`나 `--platform linux/arm64`를 붙여 서버에 맞춥니다.

### 3-2. 설정

```bash
cd deploy/compose
```

이 폴더에 `.env`를 만듭니다. PostgreSQL은 따로 지정하지 않아도 함께 시작합니다.

```bash
YONA_IMAGE=ghcr.io/yona-projects/yona
YONA_VERSION=2.0.0-rc2
YONA_DB_NAME=yona
YONA_DB_USER=yona
YONA_HTTP_PORT=8080
YONA_HOSTNAME=yona.example.com
YONA_SCHEME=https
YONA_FORWARD_HEADERS=framework
TZ=Asia/Seoul
```

HTTPS 프록시 없이 쓸 때는 `YONA_SCHEME=http`, `YONA_FORWARD_HEADERS=none`으로 바꿉니다.

**이미 운영하는 PostgreSQL을 쓴다면** `.env`에 접속 주소를 적습니다.

```bash
YONA_DB_URL=jdbc:postgresql://db.example.com:5432/yona
```

그리고 `docker-compose.yml`에서 `postgres` 서비스 블록과, `yona`의 `depends_on`에 있는 아래 세 줄을 지웁니다.

```yaml
      postgres:
        condition: service_healthy
        required: false
```

파일을 고치지 않으려면 지우는 대신 `.env`에 `YONA_POSTGRES_REPLICAS=0`을 적어도 됩니다. MariaDB와 H2를 쓰는 예는 `env/` 폴더에 있습니다.

데이터베이스 비밀번호 파일을 만듭니다.

```bash
openssl rand -hex 24 > secrets/db_password
chmod 700 secrets
chmod 444 secrets/db_password
```

컨테이너 안의 전용 계정이 읽어야 하므로 파일은 444로 두고, 서버의 다른 사용자는 폴더 권한 700으로 막습니다.

### 3-3. 시작과 관리자 설정

```bash
docker compose up -d
docker compose ps
```

두 컨테이너가 `healthy`가 되면 접속해 [2-7절](#2-7-관리자-계정-만들기)처럼 관리자를 정하고 다시 시작합니다.

```bash
docker compose restart yona
```

- HTTPS가 필요하면 앞에 [2-6절](#2-6-https-프록시-연결)의 프록시를 둡니다.
- `docker compose down`은 데이터를 남기지만, **`docker compose down -v`는 저장소와 데이터베이스를 모두 지웁니다.**

## 4. Helm 배포

Helm 차트도 같은 폴더에 있습니다. 기본으로 **Yona와 PostgreSQL을 함께** 설치합니다. 이미 운영하는 데이터베이스를 쓸 수도 있습니다([4-5절](#4-5-이미-운영하는-데이터베이스-쓰기)).

### 4-1. 배포 파일과 이미지

배포 파일은 [3-1절](#3-1-배포-파일-받기)처럼 받습니다. 차트는 `ghcr.io/yona-projects/yona` 이미지를 기본으로 씁니다.

클러스터가 `ghcr.io`에 접속할 수 없을 때만 이미지를 내부 레지스트리로 복사합니다.

```bash
docker pull ghcr.io/yona-projects/yona:2.0.0-rc2
docker tag ghcr.io/yona-projects/yona:2.0.0-rc2 registry.example.com/yona:2.0.0-rc2
docker push registry.example.com/yona:2.0.0-rc2
```

PostgreSQL 이미지(`postgres:16`)도 같은 방법으로 복사하고, 값 파일의 `postgresql.image.repository`를 그 주소로 바꿉니다.

### 4-2. 네임스페이스와 비밀번호

```bash
kubectl create namespace yona
```

PostgreSQL 비밀번호는 설치할 때 무작위로 만들어 `yona-db` Secret에 저장하므로 따로 정하지 않아도 됩니다.

**Argo CD처럼 `helm template`으로 배포하는 도구를 쓴다면** 배포할 때마다 비밀번호가 새로 만들어져 접속이 끊깁니다. 이때는 Secret을 직접 만들고, 값 파일에 `database.existingSecret: yona-db-password`를 적습니다.

```bash
openssl rand -hex 24 | tr -d '\n' > db-password.txt
kubectl -n yona create secret generic yona-db-password --from-file=password=db-password.txt
rm db-password.txt
```

### 4-3. 값 파일

`values-yona.yaml`을 만듭니다.

```yaml
image:
  repository: ghcr.io/yona-projects/yona
  tag: "2.0.0-rc2"

postgresql:
  persistence:
    size: 20Gi

yona:
  hostname: yona.example.com
  scheme: https
  behindHttpsProxy: true
  timezone: Asia/Seoul

ingress:
  enabled: true
  className: nginx
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
  hosts:
    - host: yona.example.com
      path: /
  tls:
    - secretName: yona-tls
      hosts:
        - yona.example.com

persistence:
  size: 50Gi
```

`persistence`는 저장소와 첨부를 두는 볼륨이고, `postgresql.persistence`는 데이터베이스 볼륨입니다. `ingress`의 클래스와 주석은 클러스터에서 쓰는 인그레스 컨트롤러에 맞춥니다. `yona-tls`는 인증서가 든 Secret의 이름입니다. 내부 레지스트리를 쓴다면 `image.repository`를 그 주소로 바꾸고, 로그인이 필요하면 `imagePullSecrets`도 지정합니다.

### 4-4. 설치와 관리자 설정

3-1절에서 받은 `yona` 폴더의 바깥에서 실행합니다.

```bash
helm install yona ./yona/deploy/helm/yona -n yona -f values-yona.yaml
kubectl -n yona rollout status statefulset/yona
```

접속해 [2-7절](#2-7-관리자-계정-만들기)처럼 관리자를 정한 뒤 다시 시작합니다.

```bash
kubectl -n yona rollout restart statefulset/yona
```

- 복제본은 1개로 고정되어 있으며, 늘리면 안 됩니다. 업데이트할 때는 잠깐 접속이 끊깁니다.
- `helm uninstall`을 해도 Yona와 PostgreSQL의 볼륨, 비밀번호 Secret은 남습니다. 같은 이름으로 다시 설치하면 이어서 씁니다.
- 자동 백업은 없습니다. 아래처럼 데이터베이스를 내려받고, Yona의 데이터 볼륨도 함께 백업하십시오.

```bash
kubectl -n yona exec yona-postgresql-0 -c postgresql -- pg_dump -U yona -Fc yona > yona.dump
```

- `postgresql.image.tag`의 주 버전(16)은 그냥 올리면 안 됩니다. 기존 볼륨을 읽지 못하므로 백업한 뒤 새 볼륨에 복원해야 합니다.

### 4-5. 이미 운영하는 데이터베이스 쓰기

[2-2절](#2-2-데이터베이스-만들기)처럼 데이터베이스를 만들고, 비밀번호를 Secret에 저장합니다.

```bash
printf '%s' 'change-this-db-password' > db-password.txt
kubectl -n yona create secret generic yona-db-password --from-file=password=db-password.txt
rm db-password.txt
```

값 파일에서 `postgresql` 블록을 빼고 아래를 넣습니다. `database.url`을 적으면 차트가 PostgreSQL을 띄우지 않습니다.

```yaml
database:
  type: postgresql
  url: jdbc:postgresql://db.example.com:5432/yona
  username: yona
  existingSecret: yona-db-password
```

## 5. 메일과 SSH 설정

아래는 시스템 설치의 설정 파일 예입니다. 컨테이너와 Helm에서는 같은 설정을 환경 변수로 줍니다.

**메일:** 알림과 비밀번호 재설정 메일에 필요합니다.

```properties
yona.smtp.mock=false
yona.smtp.user=yona
yona.smtp.domain=example.com
spring.mail.host=smtp.example.com
spring.mail.port=587
spring.mail.username=yona@example.com
spring.mail.password=change-this-mail-password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

`yona.smtp.user`와 `yona.smtp.domain`은 보내는 주소(`yona@example.com`)를 정합니다.

**SSH:** 기본으로 꺼져 있습니다. 아래 설정으로 내장 SSH 서버를 켜고 방화벽에서 2222번 포트를 엽니다.

```properties
yona.ssh.mina.enabled=true
yona.ssh.mina.port=2222
```

컨테이너 배포에서는 `docker compose -f docker-compose.yml -f docker-compose.ssh.yml up -d`로, Helm에서는 값 파일의 `ssh.enabled: true`로 켭니다. Helm에서 클러스터 밖으로 열려면 `service.ssh.type`도 정해야 합니다.

## 6. Git으로 접속하기

HTTP로 `git clone`과 `git push`를 할 때는 웹 비밀번호를 쓸 수 없습니다. **설정 → 개인 액세스 토큰**에서 토큰을 만들어 비밀번호 자리에 넣거나, 아래의 `yona-cli`로 로그인하십시오.

## 7. 백업과 버전 올리기

**데이터베이스와 데이터 폴더를 함께 백업해야 합니다.** 데이터 폴더의 `config/secret.properties`는 서버의 비밀 키이므로 반드시 포함하십시오. 시스템 설치에서는 다음과 같이 합니다.

```bash
sudo systemctl stop yona
sudo install -d -m 700 /root/yona-backup
sudo -u postgres pg_dump -Fc yona | sudo tee /root/yona-backup/yona-db.dump > /dev/null
sudo tar -czf /root/yona-backup/yona-files.tar.gz /var/lib/yona /etc/yona
sudo systemctl start yona
```

새 버전으로 올릴 때는 먼저 백업한 뒤 `/opt/yona/yona.jar`를 새 파일로 바꾸고 `sudo systemctl restart yona`를 실행합니다. 바뀐 테이블은 서버가 시작할 때 반영합니다.

## 8. 문제 해결

| 증상 | 원인과 해결 |
|---|---|
| `UnsupportedClassVersionError` | Java가 25보다 낮습니다. `java -version`을 확인합니다 |
| 서버를 다시 시작하니 데이터가 사라짐 | `spring.datasource.url`을 읽지 못해 메모리 데이터베이스로 시작했습니다. 설정 파일의 경로와 읽기 권한을 확인합니다 |
| 상태 확인이 `DOWN`(503)인데 화면은 열림 | 데이터 폴더가 있는 디스크의 여유 공간이 5%보다 적거나 데이터베이스에 문제가 있습니다 |
| 관리자를 정했는데 다시 시작하라는 화면만 나옴 | 서버를 아직 다시 시작하지 않았습니다 |
| 메일의 링크가 `localhost:9000`으로 나옴 | `yona.hostname`을 정하지 않았습니다 |
| `Password authentication is not supported` | Git에 웹 비밀번호를 넣었습니다. 개인 액세스 토큰을 씁니다 |
| 컨테이너가 `AccessDeniedException`으로 다시 시작을 반복함 | 컨테이너가 `secrets/db_password`를 읽지 못합니다. 파일 권한을 444로 둡니다(3-2절) |
| 파드가 `read-only file system` 오류로 시작하지 못하거나 로그에 `For input string: "tcp://..."`가 나옴 | 차트 0.1.0의 결함입니다. 배포 파일을 다시 받아 0.1.1 이상을 씁니다 |

## 9. 설치한 다음

- [[yona-cli 설치부터 사용까지|yona-cli 설치부터 사용까지]]: 터미널에서 프로젝트, 이슈, 풀 리퀘스트, 위키를 다루는 도구입니다.
- [[Yona VS Code 확장(yonaco) 사용하기|Yona VS Code 확장(yonaco) 사용하기]]: VS Code에서 이슈를 보고 만드는 확장입니다.
- [[Yona MCP 서버 사용하기|Yona MCP 서버 사용하기]]: Claude Code, Codex 같은 AI 에이전트를 연결합니다.
- [[Yona 관측성 사용하기|Yona 관측성 사용하기]]: 지표와 로그를 Grafana로 봅니다.
