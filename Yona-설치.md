Yona 최신 버전을 https://github.com/yona-projects/yona/releases 에서 다운받아 압축을 풉니다. 
wget으로 받아서 unzip으로 압축을 푼다면 미리 다운로드 링크 주소를 확인한 다음 내려받습니다.

예)

    wget https://github.com/yona-projects/yona/releases/download/v1.4.1/yona-v1.4.1-bin.zip
    unzip yona.zip

### application.conf 파일등 생성하기

압축이 풀린 곳으로 이동해서 bin/yona 을 실행합니다. (Java 8 이상이 필요합니다)
**주의**: 아래와 같이 yona 설치 폴더에서 실행하여야 합니다. 또한 윈도우 사용자는 bin/yona 대신 bin/yona.bat을 실행해야 합니다.

```
cd yona
bin/yona
```

실행하면 패스워드가 틀렸다는 에러와 함께 실행이 종료 될겁니다. 이제 압축을 풀었을때는 안 보였던 conf 디렉터리가 보일 겁니다. 

#### DB 설정 수정

앞서 설치한 MariaDB에 맞게 DB 연결 설정을 수정해야 합니다.

conf 폴더 아래의 application.conf 파일에서 아래 부분에서 password를 위에서 설정한 password로 수정해 주세요
```
...
db.default.driver=org.mariadb.jdbc.Driver
db.default.url="jdbc:mariadb://127.0.0.1:3306/yona?useServerPrepStmts=true"
db.default.user=yona
db.default.password="yonadan"
...
```

`yonadan`은 예시일뿐 그대로 사용하지 않는 걸 권장합니다. 

#### 실행

압축이 풀린 디렉터리로 이동해서 다시 yona를 실행합니다.

    cd yona
    bin/yona


이제 웹 브라우저로 http://127.0.0.1:9000 에 접속하면 환영 페이지를 보실 수 있습니다. 
어드민 설정을 마치고 다시 쉘을 시작합니다.

**유의! windows os 사용자의 경우**
[#windows의-경우](https://github.com/yona-projects/yona#windows의-경우)를 꼭 참고해주세요


만약 콘솔에 DB 관련 에러 특히 
```
[error] play - Specified key was too long; max key length is 767 bytes [ERROR:1071, SQLSTATE:42000] 
```
가 발생할 경우 [[MariaDB 767 byte 에러|MariaDB 767 byte 에러 대책]] 항목을 참고해 주세요
