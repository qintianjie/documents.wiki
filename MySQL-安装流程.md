# 安装包
```
mysql-5.7.19-linux-glibc2.12-x86_64.tar.gz
```
参考： https://dev.mysql.com/doc/refman/5.7/en/binary-installation.html 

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




