### **YONA_DATA ?**

* Yona의 주요 환경변수인 YONA_DATA 변수를 지정합니다.
* 이 위치는 Yona의 사용자 데이터의 위치를 나타내고 있습니다.
* Yona 서버의 실행전, 사용자변수를 지정해주시거나, 쉘 환경변수 기본값에 넣어주시면 됩니다.


Yona를 실행시(yona의 압축 푼 위치가 /yona, 사용자 데이터가 /yona_data로 가정)
* Yona data 위치

* Yona 위치

예시)
<code>
SET YONA_DATA=Y:\yona-data
cd\
cd C:\yona\yona-1.9.0\bin
yona.bat
</code>

이렇게 차례로 실행합니다.

### 쉘 스크립트로 만들어 실행하기

매번 실행시마다 이렇게 하기가 힘들어서 /yona 위치에 yona_start.bat 로 만들었습니다.

@title YONA Server

SET YONA_DATA=Y:\yona-data
cd\
cd C:\yona\yona-1.9.0\bin
yona.bat