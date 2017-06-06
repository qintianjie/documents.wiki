## Eclipse 导入 ZK 源码 

安装 ant, java 等
```
1.  git clone https://github.com/apache/zookeeper.git
2.  cd zookeeper
3.  ant eclipse  (Linux OK， Windows 会提示Java 证书有问题，如下处理)
4.  配置 zookeeper/conf/zoo.cfg
5.  打开 eclipse, import exist project
6.  
7.  
```
Windows 证书问题解决
```
1. 根据错误提示，知道是 ant-eclipse 下载问题。
2. 打开 zookeeper/build.xml  找到对应 <target name="ant-eclipse-download" ...> (倒数第三个)
3. 根据 url 下载对应 tar.bz2 包，提取 lib/ant-eclipse-1.0-jvm1.2.jar 放到 zookeeper/src/java/lib 中
4. 修改 zookeeper/build.xml，删除对应 target
5. 修改 <target name="eclipse" ...> (倒数第二个)对应的依赖，将 depends="..." 里对应 ant-eclipse-download 删除
```