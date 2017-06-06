# 机器准备
通过 VMWare 安装5台机器，信息如下：
```
192.168.56.201 qtj001
192.168.56.202 qtj002
192.168.56.203 qtj003
192.168.56.204 qtj004
192.168.56.205 qtj005
```
设置 /etc/hosts   
关闭 防火墙   
设置 ssh 免登录   

# 准备 hadoop
1. 配置Java home
2. 在 x.201 创建目录  mkdir -p /opt/dev/service/hadoop
3. 下载最新 hadoop(2.8.0) 解压到上述目录，进行如下配置
### ~/.bashrc
```
export JAVA_HOME=/opt/dev/service/jdk
export PATH=$JAVA_HOME/bin:$PATH

export HADOOP_HOME=/opt/dev/service/hadoop
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin

export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME

export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export HADOOP_INSTALL=$HADOOP_HOM
```
### core-site.xml
```
<configuration>
    <!--NameNode URI-->
    <property>
      <name>fs.defaultFS</name>
      <value>hdfs://qtj001:9000</value>
    </property>
    <!-- Size of read/write buffer used in SequenceFiles -->
    <property>
        <name>io.file.buffer.size</name>
        <value>131072</value>
    </property>
</configuration>
```
### hdfs-site.xml
```
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>2</value>
    </property>
    <property>
        <name>dfs.permissions.enabled</name>
        <value>false</value>
    </property>
</configuration>
```
### mapred-site.xml
```
<configuration>
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
</configuration>
```
### yarn-site.xml
```
<configuration>
    <property>
        <name>yarn.resourcemanager.hostname</name>
        <value>qtj001</value>
    </property>
    <property>
        <name>yarn.resourcemanager.bind-host</name>
        <value>192.168.56.201</value>
    </property>
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
</configuration>
```
# 设置 slave
```
tar -zcvf etc.tar.gz etc
scp etc.tar.gz qtj002:/opt/dev/service/hadoop
...
scp etc.tar.gz qtj005:/opt/dev/service/hadoop
分别到各机器解压
```
# 启动
### 去掉 namenode
```
qtj001:  ./bin/hdfs namenode -format
         ./sbin/hadoop-daemon.sh start namenode
```
### 启动 datanode
qtj001:/opt/dev/service/hadoop/etc/hadoop/slave 加入如下内容：
```
qtj002
qtj003
qtj004
```
执行
```
./sbin/start-dfs.sh
```
### 单独启动 datanode (qtj005机器)
```
qtj005:  ./sbin/hadoop-daemon.sh start datanode
```
# 验证
http://192.168.56.201:50070
![image](https://github.com/qintianjie/documents/blob/master/pics/simple/50070.png)
![image](https://github.com/qintianjie/documents/blob/master/pics/simple/50070_datanode.png)
