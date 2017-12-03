# 配置 ssh 免密登录
   https://github.com/qintianjie/documents/wiki/Linux-%E5%B0%8F%E6%8A%80%E5%B7%A7
 
# 安装 gitlab
  参考 https://about.gitlab.com/installation/#centos-7 
  ```
   <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.sogo.webim</groupId>
	<artifactId>webim-demo</artifactId>
	<version>0.0.3-SNAPSHOT</version>

	<dependencies>
		<dependency>
			<groupId>io.netty</groupId>
			<artifactId>netty-all</artifactId>
			<version>4.1.17.Final</version>
		</dependency>
	</dependencies>

	<distributionManagement>
		<repository>
			<id>releases</id>
			<name>Nexus Release Repository</name>
			<url>http://192.168.56.20:8081/nexus/content/repositories/releases/</url>
		</repository>
		<snapshotRepository>
			<id>snapshotsdeploy</id>
			<name>Nexus Snapshot Repository</name>
			<url>http://192.168.56.20:8081/nexus/content/repositories/snapshots/</url>
		</snapshotRepository>
	</distributionManagement>
	<scm>
		<connection>scm:git:http://192.168.56.20/qtj/webim-demo.git</connection>
		<developerConnection>scm:git:http://192.168.56.20/qtj/webim-demo.git</developerConnection>
		<url>http://192.168.56.20/qtj/webim-demo/tree/master</url>
	  <tag>webim-demo-0.0.1</tag>
  </scm>

	<build>
		<plugins>
			<!-- mvn scm:checkin -Dmessage="代码提交日志" #代码提交 
				 mvn scm:update #代码更新 
		    -->
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-scm-plugin</artifactId>
				<version>1.9.5</version>
				<configuration>
					<connectionType>developerConnection</connectionType>
				</configuration>
			</plugin>

			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-release-plugin</artifactId>
				<version>2.5.3</version>
				<!-- 
				<configuration>
					<username>qtj</username>
					<password>qtjqtj001</password>
					<tagBase>http://192.168.56.20/qtj/webim-demo/tree/tags</tagBase>
					<releaseProfiles>release</releaseProfiles>
				</configuration>
				 -->
			</plugin>
			<plugin>  
              <groupId>org.apache.maven.plugins</groupId>  
              <artifactId>maven-compiler-plugin</artifactId>  
              <version>3.7.0</version>
              <configuration>
              	 <source>1.8</source>
                 <target>1.8</target>
                  <encoding>UTF-8</encoding>
              </configuration>
          </plugin>  
		</plugins>
	</build>
</project>
  ```
  
# 安装 nexus
  下载 nexus， 解压，执行：  
   /opt/dev/service/nexus/bin/nexus  start
   ```
      <?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <pluginGroups>
  </pluginGroups>

  <proxies>
  </proxies>

  <servers>
	<server>
      <id>snapshotsdeploy</id>
      <username>deployment</username>
      <password>deployment123</password>
    </server>
	<server>
      <id>releasesdeploy</id>
      <username>deployment</username>
      <password>deployment123</password>
    </server>
  </servers>
 
  <mirrors> 
	 <mirror>
      <id>nexus-snapshots</id>
      <mirrorOf>snapshots</mirrorOf>
      <url>http://192.168.56.20:8081/nexus/content/repositories/snapshots/</url>
    </mirror>
    <mirror>
      <id>nexus-releases</id>
      <mirrorOf>releases</mirrorOf>
      <url>http://192.168.56.20:8081/nexus/content/repositories/releases/</url>
    </mirror>
	<mirror>
      <id>nexus-public</id>
      <mirrorOf>public</mirrorOf>
      <url>http://192.168.56.20:8081/nexus/content/repositories/public/</url>
    </mirror> 
    <mirror>
      <id>nexus-central</id>
	  <mirrorOf>*</mirrorOf>
	  <url>http://192.168.56.20:8081/nexus/content/repositories/central/</url>
    </mirror>
  </mirrors>

  <profiles>
	<profile>    
		<id>jdk-1.8</id>    
		<activation>    
			<activeByDefault>true</activeByDefault>    
			<jdk>1.8</jdk>    
		</activation>    
		<properties>    
			<maven.compiler.source>1.8</maven.compiler.source>    
			<maven.compiler.target>1.8</maven.compiler.target>    
			<maven.compiler.compilerVersion>1.8</maven.compiler.compilerVersion>    
		</properties>    
	</profile>
    <profile>
      <id>public</id>
      <repositories>
        <repository>
          <id>central</id>
          <url>http://nexus-central</url>
          <releases>
				<enabled>true</enabled>
				<updatePolicy>always</updatePolicy>
		  </releases>
          <snapshots>
				<enabled>true</enabled>
				<updatePolicy>always</updatePolicy>
		  </snapshots>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>central</id>
          <url>http://nexus-central</url>
          <releases><enabled>true</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </pluginRepository>
      </pluginRepositories>
    </profile>
    <profile>
      <id>public-snapshots</id>
      <repositories>
        <repository>
          <id>public-snapshots</id>
          <url>http://public-snapshots</url>
          <releases><enabled>false</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </repository>
      </repositories>
     <pluginRepositories>
        <pluginRepository>
          <id>public-snapshots</id>
          <url>http://public-snapshots</url>
          <releases><enabled>false</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </pluginRepository>
      </pluginRepositories>
    </profile>
	<profile>
      <id>nexus-releases</id>
      <repositories>
        <repository>
          <id>nexus-releases</id>
          <url>http://nexus-releases</url>
          <releases><enabled>false</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </repository>
      </repositories>
     <pluginRepositories>
        <pluginRepository>
          <id>nexus-releases</id>
          <url>http://nexus-releases</url>
          <releases><enabled>false</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
</settings>
   ```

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
    3. 构建触发器 --> URL:  http://192.168.56.20:8880/project/webim-demo-dev-build , 拷贝
    -----
    4. 打开 gitlab ,   http://192.168.56.20
    5. 选择对应 project
    6. setting --> integrations -->  将 3 得到的URL填到 webhooks 对应的 URL, 点击 "Add Webhook" 完成
   ```
  
 