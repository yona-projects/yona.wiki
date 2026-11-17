### Windows 용 MariaDB 설치 방법

Windows 에 MariaDB 설치 방법은 바이너리를 받아 설치하는 방법과 컨테이너를 사용하는 방법이 있습니다.
바이너리를 사용하는 경우 Linux와 다른 부분이 있어 따로 정리합니다.

#### 1. Windows용 MariaDB 다운로드 
 * https://mariadb.org/download/?t=mariadb&p=mariadb&r=12.3.3&os=windows&cpu=x86_64&pkg=msi&mirror=blendbyte

#### 2. DB 설치
 * 설치 4번째 화면
   + root 패스워드 입력
   + 'Use UTF8 as default server's character set' 체크박스 체크
 * 설치 5번째 화면
   + Install as service : Service Name 에 윈도우 서비스로 등록될 서비스명 입력 (기본 MySQL)

#### 3. DB 설치후 유저 및 Database 생성

DB 설치 후 진행할 것은 MariaDB에 yona 유저 생성, DB 생성, yona 유저에게 생성한 DB의 모든 권한을 부여하는 것입니다.

 * my.ini 파일 설정
   - [DB설치폴더]/data/my.ini 파일을 열어 [MariaDB 설치](/MariaDB-설치) 의 내용을 추가해 주세요. 
     + (또는 시작 > 모든 프로그램 > MariaDB 12.3.3 > my.ini 바로가기 클릭)
   - 샘플참고: https://github.com/yona-projects/yona/blob/next/support-script/mariadb/my.cnf

 * MariaDB 서비스 재시작
   - DB 설치가 완료되면서 서비스가 자동 실행되므로 상기에 설정한 my.ini 의 내용을 적용하기 위해 서비스를 재시작해야 합니다.
   - 시작 > services.msc 입력 후 엔터
     + 설치 시 설정한 윈도우 서비스명 (기본 MySQL) 을 찾아 '재시작'

 * MariaDB root 유저로 접속
   + 시작 > 모든 프로그램 > MariaDB 12.3.3 > Command Prompt 를 마우스 우클릭 : (자세히->) 관리자 권한으로 실행
    ```
    mysql -uroot -p[패스워드]
    ```

 * yona 유저 생성. password는 IDENTIFIED BY 다음에 지정한 문자가 됩니다. 아래 예시에서는 yonadan
  ```
  create user 'yona' IDENTIFIED BY 'yonadan';
  ```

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