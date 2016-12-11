참고 : [간단한 재시작 쉘 예제](https://github.com/yona-projects/yona/blob/next/restart.sh)

#### Linux, OSX의 경우

`YONA_HOME` 속성을 통해 Yona가 데이터, 데이터베이스, 설정파일을 불러오고 저장할
홈 디렉터리를 지정할 수 있습니다. 예를 들어, /home/user/.yona를 홈 디렉터리로
사용하려면 Yona를 시작할 때 다음과 같이 지정합니다.

    YONA_HOME=/home/user/.yona bin/yona

#### Windows의 경우

Yona를 시작할 때, YONA_HOME 폴더의 위치를 지정해서 아래 명령순서로 실행해주세요!
아래 내용이 들어가 있는 run.bat을 따로 만드셔도 좋습니다!

```
SET YONA_HOME=c:\yona\yona-1.0.4
SET JAVA_OPTS=-Dyona.home=%YONA_HOME% -Dconfig.file=%YONA_HOME%\conf\application.conf -Dlogger.file=%YONA_HOME%\conf\application-logger.xml
bin\yona.bat
```