#  Eclipse 导入 ZK 源码 

### 安装 ant, java ，下载源码并编译
```
1.  git clone https://github.com/apache/zookeeper.git
2.  cd zookeeper
3.  ant eclipse  (Linux OK， Windows 会提示Java 证书有问题，如下处理)
4.  配置 zookeeper/conf/zoo.cfg
5.  打开 eclipse, import exist project
6.  eclipse -> zookeeper -> Properties -> Java Compiler -> 将 Enable Project specific settings 的勾去掉 （去掉编译错误提示）
7.  eclipse -> zookeeper -> Properties -> Java Build Path -> Libraries -> Add Class Folder -> zookeeper/conf
8.  (可选) eclipse -> zookeeper -> Properties -> Java Build Path -> Source 
           删除对应 included
           设置 Default output folder ->  zookeeper/target/classes
```
### Windows 证书问题解决
```
1. 根据错误提示，知道是 ant-eclipse 下载问题。
2. 打开 zookeeper/build.xml  找到对应 <target name="ant-eclipse-download" ...> (倒数第三个)
3. 根据 url 下载对应 tar.bz2 包，提取 lib/ant-eclipse-1.0-jvm1.2.jar 放到 zookeeper/src/java/lib 中
4. 修改 zookeeper/build.xml，删除对应 target
5. 修改 <target name="eclipse" ...> (倒数第二个)对应的依赖，将 depends="..." 里对应 ant-eclipse-download 删除
```
### zoo.cfg sample
```
tickTime=3000
initLimit=10
syncLimit=5
dataDir=D:/dev/workspace-neno3/zk001/data
clientPort=2181
autopurge.snapRetainCount=5
snapCount=1000
```
### 配置 Eclipse  执行
Java Application 配置如下：
```
Name: 任意， 如
Project: zookeeper
Main Class: org.apache.zookeeper.server.quorum.QuorumPeerMain

Arguments:
   Program arguments: -> D:/dev/workspace-neno3/zk001/conf/zoo.cfg
   VM arguments: -> -Dzookeeper.log.dir=D:/dev/workspace-neno3/zk001/logs -Dzookeeper.root.logger=DEBUG,CONSOLE -Dzookeeper.admin.serverPort=8081
```

执行，验证
# ZK Cluster 配置
zoo.cfg 配置如下：
```
dataDir=D:/dev/workspace-neno3/zk001/data
clientPort=2181

tickTime=3000
initLimit=10
syncLimit=5
autopurge.snapRetainCount=5
snapCount=1000
server.1=localhost:2881:3881
server.2=localhost:2882:3882
server.3=localhost:2883:3883
```
前两行不同，后面配置一样。   
在 xxx/data 新建 myid, 设置其内容为 1  

同理配置  zk002, zk003, 不同的地方包括：  
dataDir  
clientPort  
myid  

启动，验证


# 查看 snapshot & log
### 查看 snapshot
```
cd zookeeper_root_dir
java -cp  zookeeper-3.5.3-beta.jar;lib/log4j-1.2.17.jar;lib/slf4j-api-1.7.5.jar; org.apache.zookeeper.server.SnapshotFormatter d:\dev\workspace-neno3\zk003\data\version-2\snapshot.100000000
```
#### 结果范例
```
D:\dev\zookeeper>java -cp  zookeeper-3.5.3-beta.jar;lib/log4j-1.2.17.jar;lib/slf4j-api-1.7.5.jar; org.apache.zookeeper.server.SnapshotFormatter d:\dev\workspace-neno3\zk003\data\version-2\snapshot.100000000
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
ZNode Details (count=5):
----
/
  cZxid = 0x00000000000000
  ctime = Thu Jan 01 08:00:00 CST 1970
  mZxid = 0x00000000000000
  mtime = Thu Jan 01 08:00:00 CST 1970
  pZxid = 0x00000000000000
  cversion = 0
  dataVersion = 0
  aclVersion = 0
  ephemeralOwner = 0x00000000000000
  dataLength = 0
----
/zookeeper
  cZxid = 0x00000000000000
  ctime = Thu Jan 01 08:00:00 CST 1970
  mZxid = 0x00000000000000
  mtime = Thu Jan 01 08:00:00 CST 1970
  pZxid = 0x00000000000000
  cversion = 0
  dataVersion = 0
  aclVersion = 0
  ephemeralOwner = 0x00000000000000
  dataLength = 0
----
/zookeeper/config
  cZxid = 0x00000000000000
  ctime = Thu Jan 01 08:00:00 CST 1970
  mZxid = 0x00000100000000
  mtime = Tue Jun 06 19:53:55 CST 2017
  pZxid = 0x00000000000000
  cversion = 0
  dataVersion = -1
  aclVersion = -1
  ephemeralOwner = 0x00000000000000
  dataLength = 140
----
```

### 查看 log
```
cd zookeeper_root_dir
java -cp  zookeeper-3.5.3-beta.jar;lib/log4j-1.2.17.jar;lib/slf4j-api-1.7.5.jar; org.apache.zookeeper.server.LogFormatter d:\dev\workspace-neno3\zk003\data\version-2\log.100000001
```