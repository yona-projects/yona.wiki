리눅스에서 Yona를 부팅 시에 자동시작하게 하는 방법입니다.

**/etc/rc.local** 파일을 수정합니다.

마지막에..
```
(sudo /home/yona/bin/yona) &
exit 0
```
이런 식으로 넣어주시면 됩니다. (반드시 exit 0 위에 넣어주세요.)

