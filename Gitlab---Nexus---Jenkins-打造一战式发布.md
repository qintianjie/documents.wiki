# 配置 ssh 免密登录
   https://github.com/qintianjie/documents/wiki/Linux-%E5%B0%8F%E6%8A%80%E5%B7%A7
 
# 安装 gitlab
  参考 https://about.gitlab.com/installation/#centos-7 
  
# 安装 nexus
  下载 nexus， 解压，执行：  
   /opt/dev/service/nexus/bin/nexus  start

# 安装 jenkins 
   ```java
   1. download  jenkins.war
   2. java -jar jenkins.war --httpPort=8880 &
   3. login by default pasword & create admin user
   4. 用户 --> 选择用户名 --> 设置 --> 查看 API token --> set SSH public key
   ---- 配置 ----
   1. 系统管理设置里面设置：  java, maven
   2. create build, execute shell:
	 #!/bin/bash
	 scp target/webim*.jar qtj@aly001:/opt/qtj/project
	 echo "scp to aly001"
   ```
  
 