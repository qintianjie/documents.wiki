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





