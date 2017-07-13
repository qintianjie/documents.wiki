# 环境配置
Windows 下载 hadoop 并安装(如：D:\dev\hadoop) 
## 环境变量配置
```
HADOOP_HOME=D:\dev\hadoop
HADOOP_USER_NAME=my
PATH=%PATH%;D:\dev\hadoop\bin
```
## hadoop 配置文件
```
1. 替换 bin 目录：下载 https://github.com/SweetInk/hadoop-common-2.7.1-bin, 备份原有 hadoop/bin, 并用该文件夹替换 
2. 替换 etc 目录: 将 hadoop_cluster 任意一台  $HADOOP_HOME/etc 拷贝覆盖到 windows 对应目录
```

## eclipse 配置
```
将 hadoop-eclipse-plugin-2.7.3.jar 加入 eclipse\plugins
```
在 eclipse 里选择 map/reduce视图，按下图箭头步骤连接，成功后如左上角所示：　　　
![image](https://github.com/qintianjie/documents/blob/master/pics/simple/eclipse_hadoop.png)

#　运行问题解决
##　缺少log4j的warning
```
log4j:WARN No appenders could be found for logger (org.apache.hadoop.metrics2.lib.MutableMetricsFactory).
log4j:WARN Please initialize the log4j system properly.
log4j:WARN See http://logging.apache.org/log4j/1.2/faq.html#noconfig for more info.
```
参考网络，增加log4j.properties配置

##　Connecting to ResourceManager at /0.0.0.0:8032
```
17/07/13 15:28:08 INFO client.RMProxy: Connecting to ResourceManager at /0.0.0.0:8032
17/07/13 15:28:11 INFO ipc.Client: Retrying connect to server: 0.0.0.0/0.0.0.0:8032. Already tried 0 time(s); retry policy is RetryUpToMaximumCountWithFixedSleep(maxRetries=10, sleepTime=1000 MILLISECONDS)
17/07/13 15:28:13 INFO ipc.Client: Retrying connect to server: 0.0.0.0/0.0.0.0:8032. Already tried 1 time(s); retry policy is RetryUpToMaximumCountWithFixedSleep(maxRetries=10, sleepTime=1000 MILLISECONDS)
17/07/13 15:28:15 INFO ipc.Client: Retrying connect to server: 0.0.0.0/0.0.0.0:8032. Already tried 2 time(s); retry policy is RetryUpToMaximumCountWithFixedSleep(maxRetries=10, sleepTime=1000 MILLISECONDS)
```
将 core-site.xml, hdfs-site.xml, yarn-site.xml, mapred-site.xml 放到 eclipse 执行路径里，如 src/main/resources　
