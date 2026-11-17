아래 설명은 진행 과정만 참고만 하시고 실제로는 MariaDB 10.2 이상(2026.11 기준으로 MariaDB 12.3.3)을 설치해 주세요

1. Linux 
   - 배포본의 저장소 및 설치 스크립트는 다음 선택 페이지의 설명을 참고하여 설치 합니다.
   - [Setting up MariaDB Repositories](https://downloads.mariadb.org/mariadb/repositories/)
  
2. Mac/Windows
   - podman를 사용해 컨테이너로 DB를 설치하는 권장합니다.

MariaDB 버전 관련해서

Yona 새 버전은 MariaDB 10.2 이하 버전을 더 이상 지원하지 않습니다.

# podman으로 DB 설치

DB 설치 후 해야하는 일은 MariaDB에 데이터베이스 유저, 데이터베이스를 생성하고 yona 유저에게 새로 생성한 데이터베이스의 모든 권한을 부여하는 것입니다. Podman 컨테이너를 사용할 경우 다음 명령어로 한 번에 가능합니다.

다음 명령에서 {rootpassword} 부분은 데이터베이스에서 root 사용자의 비밀번호이고, {yonadan} 부분은 yona 계정의 비밀번호입니다. 각각 안전한 비밀번호로 변경해주세요.

```
podman run -d --name yona-mariadb -p 3306:3306 \
-v yona-mariadb-data:/var/lib/mysql \
-e MARIADB_ROOT_PASSWORD={rootpassword} -e MARIADB_DATABASE=yona \
-e MARIADB_USER=yona -e MARIADB_PASSWORD={yonadan} \
docker.io/library/mariadb:10.11 --character-set-server=utf8mb4 --collation-server=utf8mb4_bin
```

# 운영체제에 직접 DB 설치

운영체제에 직접 DB를 설치할 경우 yona 유저 생성 및 yona 데이터베이스 권한 부여는 다음 명령을 실행해야 합니다.

```
$ mysql -u root
MariaDB [(none)]> create user 'yona'@'%' IDENTIFIED BY 'yonadan';
MariaDB [(none)]> create database yona
    -> DEFAULT CHARACTER SET utf8mb4
    -> DEFAULT COLLATE utf8mb4_bin
    -> ;
MariaDB [(none)]> GRANT ALL ON yona.* TO 'yona'@'%';
MariaDB [(none)]> GRANT ALL ON yona.* to 'yona'@'localhost';
```

mariadb 셸에서 `exit` 명령어로 쉘로 빠져 나온 다음 yona 유저로 정상 접속되고 yona DB가 사용 가능한지 확인해 봅니다.
참고로 -p 다음에 쓴 글자가 위에서 만든 패스워드입니다.

```
mysql -u yona -p"yonadan"
use yona
```

/etc/my.cnf 파일을 만들어서 아래 내용을 추가해 주세요.

(mac os 유저의 경우에는 db 실행유저의 ~/.my.cnf에 아래 내용을 추가해 주세요)
샘플참고: https://github.com/yona-projects/yona/blob/next/support-script/mariadb/my.cnf

For MariaDB >= 10.3

```
# [client]
# default-character-set=utf8mb4

[mysql]
default-character-set=utf8mb4

[mysqld]
init-connect='SET NAMES utf8mb4'
lower_case_table_names=1
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci

# skip client char-set
skip-character-set-client-handshake
```

메모리를 조금 더 쓰고 성능을 높이고자 한다면 [mysqld] 항목 하단에 쿼리 캐시 옵션도 추가로 설정해주세요.

```
[mysqld]
... 중략
query_cache_type = 1
query_cache_size = 10M
query_cache_min_res_unit = 2k
```
query_cache_size 사이지는 1M ~ 10M 사이정도로 시작하는걸 권장합니다. 테스트 결과 Yona에서는 최대 10M면 캐시가 충분히 좋은 비율로 히트(hit)하는걸 확인했습니다.

꼭 /etc 아래가 아니더라도 [my.cnf 위치 탐색순서](https://mariadb.com/kb/en/mariadb/configuring-mariadb-with-mycnf/) 를 보고 적당한 곳에 my.cnf 파일을 만들어서 넣어도 무방하다고 알려져 있습니다. (Mac OS 유저는 우선은 위 설명대로 해주세요. 추가 확인이 필요합니다)


  > `참고`: user를 'yona'@'loaclhost' 로 생성하면 원격에서는 DB 접속이 되지 않음
  >   - Yona 서버에서 DB에 접근 시 [ID]@[컴퓨터명] 으로 로그인을 시도함 (예: yona@YONA-SERVER)
  >   - 도메인 없이 'yona'로 유저를 생성하면 모든 도메인에서 다 접근을 허용하도록 생성됨
  >   - MariaDB와 Yona를 같은 서버에 설치할 경우 유저 생성 예)
  > ```
  > create user 'yona'@'localhost' IDENTIFIED BY 'yonadan';
  > ```

* DB 설정 확인

```
SHOW VARIABLES WHERE Variable_name LIKE 'character\_set\_%' OR Variable_name LIKE 'collation%';
```

결과가 다음과 같으면 정상입니다.

```
+--------------------------+--------------------+
| Variable_name            | Value              |
+--------------------------+--------------------+
| character_set_client     | utf8mb4            |
| character_set_connection | utf8mb4            |
| character_set_database   | utf8mb4            |
| character_set_filesystem | binary             |
| character_set_results    | utf8mb4            |
| character_set_server     | utf8mb4            |
| character_set_system     | utf8               |
| collation_connection     | utf8mb4_general_ci |
| collation_database       | utf8mb4_unicode_ci |
| collation_server         | utf8mb4_unicode_ci |
+--------------------------+--------------------+
```