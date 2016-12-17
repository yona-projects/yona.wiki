MariaDB를 사용하면 매우 간단하게 백업 및 이전, 복구가 가능합니다.

백업
---
mysqldump yona -uyona -p암호 > backup.sql


복구
--
- Yona 중지
- mysql -uroot -p암호
- drop database yona
- exit
- mysql yona -uroot < backup.sql
- Yona 재시작

로그 예)
```
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 2755
Server version: 10.1.19-MariaDB Homebrew

Copyright (c) 2000, 2016, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> use yona
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
MariaDB [yona]> drop database yona
    -> ;
Query OK, 51 rows affected (0.19 sec)

MariaDB [(none)]> create database yona
    ->   DEFAULT CHARACTER SET utf8mb4
    ->   DEFAULT COLLATE utf8mb4_bin
    -> ;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> GRANT ALL ON yona.* to 'yona'@'localhost';
Query OK, 0 rows affected (0.01 sec)

MariaDB [(none)]> exit
Bye

mysql yona -uroot < backup.sql
```

참조: https://mariadb.com/kb/en/mariadb/backup-and-restore-overview/