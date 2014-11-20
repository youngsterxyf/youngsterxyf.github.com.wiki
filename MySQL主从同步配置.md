1. 创建复制账号，http://dev.mysql.com/doc/refman/5.5/en/replication-howto-repuser.html
2. 配置主数据库，http://dev.mysql.com/doc/refman/5.5/en/replication-howto-masterbaseconfig.html
3. 获取复制日志的信息，如复制日志文件名，当前日志的位置，http://dev.mysql.com/doc/refman/5.5/en/replication-howto-masterstatus.html
4. 在第3步锁住主数据库的同时，获取主数据库的一个快照，应用到从数据库，然后释放第3步中的锁，http://dev.mysql.com/doc/refman/5.5/en/replication-howto-mysqldump.html
5. 配置从数据库，http://dev.mysql.com/doc/refman/5.5/en/replication-howto-slavebaseconfig.html ， http://dev.mysql.com/doc/refman/5.5/en/replication-howto-slaveinit.html

------

完整步骤见：http://dev.mysql.com/doc/refman/5.5/en/replication-howto-existingdata.html