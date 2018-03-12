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
cd C:\yona\yona-1.9.0\bin  
yona.bat  
```
이렇게 차례로 실행합니다.

### 배치bat 파일로 만들어 실행하기

매번 실행시마다 이렇게 하기가 힘들어서 yona 위치에 yona_start.bat 로 만들었습니다.  
비정상적으로 종료되었을 경우 RUNNING_PID 파일이 남는데 이 파일이 있으면 실행이 안되서 del을 추가 했습니다.  
![image](https://user-images.githubusercontent.com/25476922/37269691-0d94669c-260f-11e8-840a-244db517475e.png)

```
@title YONA Server  
  
SET YONA_DATA=Y:\yona-data  

cd C:\yona\yona-1.9.0\bin  
del RUNNING_PID  
yona.bat 
```

* 원하신다면 부팅할때마다 이 배치파일을 돌도록 만들면 강제로 재부팅된 경우라도 Yona가 자동 실행될 수 있습니다.
[Yona를 Windows Service로 등록하기](https://repo.yona.io/hyunseogi/JHS_TEST/post/2)  

* 메모리 관련 자바 환경 변수도 추가하실수 있습니다.
[자바 환경 변수 설정](https://github.com/yona-projects/yona/wiki/%EC%9E%90%EB%B0%94-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95)