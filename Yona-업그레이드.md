## 공식 문서
* [Yona 업그레이드(공식문서)](https://github.com/yona-projects/yona/blob/master/docs/ko/yona-upgrade.md) - 1.3버전 이상은 이렇게!!

### 오래된 Yona 업그레이드 방법(~1.2.x 버전까지)
* 설치할 때와 똑같이, 최신 버전을 내려받아 Yona가 설치된 디렉터리에 압축파일을 풉니다.

* **주의사항!** `repo`와 `uploads` 디렉터리를 삭제하거나 덮어쓰지 않도록 주의하세요!

* 참고 : [Yona 1.0.4에서 1.1로 업그레이드 하기(깃 허브 이슈)](https://github.com/yona-projects/yona/issues/100)

### Yobi(Yona Fork 이전의 오래된 버전) 업그레이드 방법

* [[yobi 0.7x 에서 yobi 0.8.x 로 업그레이드 하기|yobi 0.7x 에서 yobi 0.8.x 로 업그레이드 하기]]



### [[Yona 1.2에서 1.3으로 업그레이드 하기|Yona 1.3으로 업그레이드 하기]]

#### 업그레이드 오류시 옵션 조절

업그레이드를 하는 경우 다음과 같이 데이터베이스 스키마 마이그레이션이
필요하다는 경고 메시지와 함께 실행되지 않는 상황을 겪을 수 있습니다.

    [warn] play - Your production database [default] needs evolutions!

그런 경우에는 자동으로 마이그레이션이 되도록 다음과 같이
applyEvolutions.default 자바 프로퍼티를 true로 설정합니다.

    SET JAVA_OPTS=-DapplyEvolutions.default=true
    bin\yona.bat
