**YONA_DATA ?**

* Yona의 주요 환경변수인 YONA_DATA 변수를 지정합니다.
* 이 위치는 Yona의 사용자 데이터의 위치를 나타내고 있습니다.
* Yona 서버의 실행전, 사용자변수를 지정해주시거나, 쉘 환경변수 기본값에 넣어주시면 됩니다.

Yona를 실행시(yona의 압축 푼 위치가 /yona, 사용자 데이터가 /yona_data로 가정)

예시) Yona data 위치
![yonadata](D:\1.JPG)

SET YONA_DATA=Y:\yona-data

cd\
cd C:\yona\yona-1.9.0\bin
yona.bat


이렇게 차례로 실행합니다.

쉘 스크립트로 만들어 실행하기

매번 실행시마다 이렇게 하기가 힘들어서.. (기억이 잘 안나서요..) 저는 쉘 스크립트로 만들어 씁니다. (리눅스 기준)

/yona 위치에 yona_start 로 만들었습니다.(유닉스에서는 확장자가 크게 의미가 없습니다)

#!/bin/bash
#이 스크립트는 요나 실행용 쉘 스크립트입니다.
YONA_DATA=/yona_data;export YONA_DATA
bin/yona&
이렇게 만들어두고, chmod +x ./yona_start로 실행권한을 넣어주면, 다음번에는 해당 폴더 가서 ./yona_start 하면 알아서 환경변수 설정하고 백그라운드로 실행됩니다.