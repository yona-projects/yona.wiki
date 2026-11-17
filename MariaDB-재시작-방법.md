자주하진 마세요!

### 1. Linux
DB를 설치한 유저로 DB를 재시작합니다. (root나 sudo 설치했을 경우 명령어 앞에 sudo를 붙여주세요)

```
systemctl restart mysql

혹은

/etc/init.d/mysql restart

혹은

mysql.server restart
```

참고: http://coolestguidesontheplanet.com/start-stop-mysql-from-the-command-line-terminal-osx-linux/

### 2. Windows
 1. 시작 > services.msc 입력 후 엔터
 2. 설치 시 설정한 윈도우 서비스명 (기본 MySQL) 을 찾아 '다시 시작'
