# 无解释安装


```
tar -zxvf mysql-5.7.19-linux-glibc2.12-x86_64.tar.gz
sudo mv mysql-5.7.19-linux-glibc2.12-x86_64 /usr/local/mysql
sudo mkdir -p /usr/local/data/mysql
sudo mkdir -p /usr/local/logs/mysql
sudo chown -R qtj.qtj /usr/local/data
sudo chown -R qtj.qtj /usr/local/logs

bin/mysqld --initialize --user=qtj --initialize-insecure
bin/mysqld_safe --user=qtj &
./bin/mysql -uroot -p
ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
grant all privileges on *.* to 'root' @'%' identified by 'root';
flush privileges;
```
# ~/.my.cnf 配置
```
[client]
default-character-set = utf8mb4
port=3306
socket=/usr/local/data/mysql/mysql.sock

[mysqld]
# 字符编码
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
init_connect='SET NAMES utf8mb4'

basedir=/usr/local/mysql
datadir=/usr/local/data/mysql
port = 3306
socket=/usr/local/data/mysql/mysql.sock

log-bin=/usr/local/logs/mysql/binlog
log-bin-index=/usr/local/logs/mysql/binlog.index
# relay-log=/usr/local/logs/mysql/relaylog
# relay-log-index=/usr/local/logs/mysql/relaylog.index

[mysql]
default-character-set = utf8mb4

[mysqld_safe]
general-log-file=/usr/local/logs/mysql/mysql.log
log-error=/usr/local/logs/mysql/mysql_err.log
slow-query-log-file=/usr/local/logs/mysql/mysql_slow_query.log
pid-file=/usr/local/logs/mysql/mysql.pid
```


# 安装包
```
mysql-5.7.19-linux-glibc2.12-x86_64.tar.gz
```
参考：  https://dev.mysql.com/doc/refman/5.7/en/binary-installation.html   
       https://dev.mysql.com/doc/refman/5.7/en/default-privileges.html   

# 准备
解压上述安装包并拷贝到 /usr/local/mysql 目录  
手动创建  /usr/local/data/mysql  

设置文件夹用户权限（本列为  qtj）

# 配置文件配置
### ./bin/mysql --help |grep my.cnf   查看配置文件路劲
### 配置
vim ~/.my.cnf 内容如下：
```
[client]
default-character-set = utf8mb4
port=3306
socket=/usr/local/data/mysql/mysql.sock

[mysqld]
# 字符编码
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
init_connect='SET NAMES utf8mb4'

basedir=/usr/local/mysql
datadir=/usr/local/data/mysql
port = 3306
socket=/usr/local/data/mysql/mysql.sock

[mysql]
default-character-set = utf8mb4

[mysqld_safe]
log-error=/usr/local/data/mysql/mysql.log
pid-file=/usr/local/data/mysql/mysql.pid
```
# 预安装必须软件
```
sudo yum install libaio.x86_64 libaio-devel.x86_64
```
# 安装
```
bin/mysqld --initialize --user=qtj &
     ....
     2017-07-24T08:56:45.182000Z 1 [Note] A temporary password is generated for root@localhost: d4jf)ttwrNfl

bin/mysql_ssl_rsa_setup

如果如下，则无初始化密码：
bin/mysqld --initialize --user=qtj --initialize-insecure
```
# 设置和验证
```
 bin/mysqld_safe --user=qtj &
 sudo cp support-files/mysql.server /etc/init.d/mysql
 ./bin/mysql -uroot -p  // 密码为上步日志里的 "d4jf)ttwrNfl"
```

# 收尾
### 修改密码
```
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
Query OK, 0 rows affected (0.00 sec)
```
### 增加用户
```
grant all privileges on *.* to 'root' @'%' identified by 'root';
flush privileges;
```

### MySQL 8 增加用户
```
grant all privileges on *.* to priv_to_all;
create user 'root'@'%' identified by 'root';
grant 'priv_to_all' to 'root'@'%';
```
or
```
create user 'userrw'@'%' identified by '123';
grant all privileges on db_name.* to 'userrw'@'%';
flush privileges;
```
### 开机自动启动
```
sudo chkconfig --add mysql
sudo chkconfig mysql on
chkconfig
```
### 设置环境变量
vim ~/.bashrc
```
export MYSQL_HOME=/usr/local/mysql
export PATH=$PATH:$MYSQL_HOME/bin
```
source ~/.bashrc

# 使用
```
mysql -uroot -proot
```

# 小技巧
通过 alias 配置傻瓜式启动方式

vim ~/.bashrc
```
alias mysqlstart='/usr/local/mysql/bin/mysqld --user=qtj &'
```

# 问题及解决方案
### 2017-07-25T06:35:08.247027Z 0 [Warning] Changed limits: max_open_files: 1024 (requested 5000)
```
ulimit -a   --> "open files (-n) 1024"
sudo vi /etc/security/limits.conf  添加后重启机器:
     *   soft    nofile      65535
     *   hard    nofile      65535
```
### 问题2
```
2017-07-25T08:49:17.930917Z 0 [ERROR] Plugin group_replication reported: 'This member has more executed transactions than those present in the group. Local transactions: 4ba62144-7115-11e7-aec7-000c29ccc0cb:1-3 > Group transactions: 34888898-43e5-4e23-9378-72ef1edf0757:1-7,
91e08a54-7112-11e7-bc89-000c29326c3b:1-3'
2017-07-25T08:49:17.930945Z 0 [ERROR] Plugin group_replication reported: 'The member contains transactions not present in the group. The member will now exit the group.'
2017-07-25T08:49:17.930949Z 0 [Note] Plugin group_replication reported: 'To force this member into the group you can use the group_replication_allow_local_disjoint_gtids_join option'
2017-07-25T08:49:18.934717Z 3 [Note] Plugin group_replication reported: 'Going to wait for view modification'
```
解决方案
```
set global group_replication_allow_local_disjoint_gtids_join=ON;
再
START GROUP_REPLICATION;
```

### 问题3
```
2017-07-25T09:00:07.762923Z 3 [ERROR] Plugin group_replication reported: 'Timeout on wait for view after joining group'
2017-07-25T09:00:08.587387Z 0 [Warning] Plugin group_replication reported: '[GCS] Rejecting this message. Group still not configured.'
2017-07-25T09:00:08.766458Z 3 [Note] Plugin group_replication reported: 'Requesting to leave the group despite of not being a member'
2017-07-25T09:00:08.766519Z 3 [ERROR] Plugin group_replication reported: '[GCS] The member is leaving a group without being on one.'
2017-07-25T09:00:08.766911Z 0 [Note] Plugin group_replication reported: 'cli_err 1'
2017-07-25T09:00:38.769120Z 0 [ERROR] Plugin group_replication reported: '[GCS] Timeout while waiting for the group communication engine to exit!'
2017-07-25T09:00:38.769170Z 0 [ERROR] Plugin group_replication reported: '[GCS] The member has failed to gracefully leave the group.'
```
解决方案
```
确保几台机器如下配置相同：
loose-group_replication_group_name = "34888898-43e5-4e23-9378-72ef1edf0757"    # 组名，此处可拿select uuid();生成. 注意：所有机器相同
```





