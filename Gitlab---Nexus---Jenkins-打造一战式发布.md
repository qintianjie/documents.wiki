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

# 配置gitlab 提交自动触发
   ```
    1. 打开 jenkins
    2. 选择 build-project
    3. 构建触发器 --> URL:  http://192.168.56.200:8880/project/webim-demo-dev-build , 拷贝
    -----
    4. 打开 gitlab ,   http://192.168.56.200
    5. 选择对应 project
    6. setting --> integrations -->  将 3 得到的URL填到 webhooks 对应的 URL, 点击 "Add Webhook" 完成
   ```
  
 