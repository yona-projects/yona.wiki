### **YONA_DATA ?**

* Yona의 주요 환경변수인 YONA_DATA 변수를 지정합니다.
* 이 위치는 Yona의 사용자 데이터의 위치를 나타내고 있습니다.
* Yona 서버의 실행전, 사용자변수를 지정해주시거나, 쉘 환경변수 기본값에 넣어주시면 됩니다.


Yona를 실행시 (사용자 데이터가 Y:\yona_data로 가정, 저는 yona-data가 NAS에 네트워크 드라이브로 연결되어있습니다. C:, D: 등 관계 없습니다.)
* Yona data 위치  
![1](https://user-images.githubusercontent.com/25476922/37266357-fa865d10-25fc-11e8-962c-6f145f91b94c.JPG)

실행 방법
예시)  
```
SET YONA_DATA=Y:\yona-data  
cd\  
cd C:\yona\yona-1.9.0\bin  
yona.bat  
```
이렇게 차례로 실행합니다.

### 배치bat 파일로 만들어 실행하기

매번 실행시마다 이렇게 하기가 힘들어서 yona 위치에 yona_start.bat 로 만들었습니다.  
![image](https://user-images.githubusercontent.com/25476922/37266365-047a0d26-25fd-11e8-8d90-bb492d2f3788.png)
```
@title YONA Server  
  
SET YONA_DATA=Y:\yona-data  
cd\  
cd C:\yona\yona-1.9.0\bin  
yona.bat
```