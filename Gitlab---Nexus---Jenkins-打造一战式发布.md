# 相关命令
mvn clean deploy

mvn release:clean
mvn release:prepre
mvn release:rollback
mvn release:perform

# ======================================= 具体配置 ===================================================
## 配置 ssh 免密登录
   https://github.com/qintianjie/documents/wiki/Linux-%E5%B0%8F%E6%8A%80%E5%B7%A7
 
## 安装 gitlab
  参考 https://about.gitlab.com/installation/#centos-7 
  ```
   <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.colorcc.parent</groupId>
	<artifactId>base-springboot-parent</artifactId>
	<version>1.0.6-SNAPSHOT</version>
	<packaging>pom</packaging>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.0.0.M7</version>
		<relativePath /> <!-- lookup parent from repository -->
	</parent>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-jdbc</artifactId>
		</dependency>
		<dependency>
			<groupId>org.mybatis.spring.boot</groupId>
			<artifactId>mybatis-spring-boot-starter</artifactId>
			<version>1.3.1</version>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webflux</artifactId>
		</dependency>

		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>io.projectreactor</groupId>
			<artifactId>reactor-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>

	
	<build>
		<finalName>${project.version}</finalName>
		<resources>
			<resource>
				<directory>src/main/resources/base</directory>
				<filtering>true</filtering>
			</resource>
			<resource>
				<directory>src/main/resources/${package.environment}</directory>
			</resource>
		</resources>
		<pluginManagement>
			<plugins>
				<plugin>
					<groupId>org.apache.maven.plugins</groupId>
					<artifactId>maven-release-plugin</artifactId>
					<version>2.5.3</version>
				</plugin>
				<!-- mvn mybatis-generator:generate -->
				<plugin>
					<groupId>org.mybatis.generator</groupId>
					<artifactId>mybatis-generator-maven-plugin</artifactId>
					<version>${plugin.mybatis.generator}</version>
					<configuration>
						<configurationFile>generatorConfig.xml</configurationFile>
						<verbose>true</verbose>
						<overwrite>true</overwrite>
					</configuration>
				</plugin>
			</plugins>
		</pluginManagement>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
					<encoding>UTF-8</encoding>
				</configuration>
			</plugin>
			
			<!-- mvn scm:checkin -Dmessage="代码提交日志" #代码提交 
			     mvn scm:update #代码更新 -->
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-scm-plugin</artifactId>
				<version>1.9.5</version>
				<configuration>
					<connectionType>developerConnection</connectionType>
				</configuration>
			</plugin>
			<!-- 
			    mvn release:clean
				mvn release:prepare
				mvn release:rollback
				mvn release:perform
			 -->
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-release-plugin</artifactId>
			</plugin>
		</plugins>
	</build>

	<profiles>
		<profile>
			<id>product</id>
			<properties>
				<profileActive>product</profileActive>
				<package.environment>product</package.environment>
			</properties>
		</profile>
		<profile>
			<id>dev</id>
			<activation>
				<activeByDefault>true</activeByDefault>
			</activation>
			<properties>
				<profileActive>dev</profileActive>
				<package.environment>dev</package.environment>
			</properties>
		</profile>
		<profile>
			<id>qa</id>
			<properties>
				<profileActive>qa</profileActive>
				<package.environment>qa</package.environment>
			</properties>
		</profile>
	</profiles>

	<repositories>
		<repository>
			<id>spring-snapshots</id>
			<name>Spring Snapshots</name>
			<url>https://repo.spring.io/snapshot</url>
			<snapshots>
				<enabled>true</enabled>
			</snapshots>
		</repository>
		<repository>
			<id>spring-milestones</id>
			<name>Spring Milestones</name>
			<url>https://repo.spring.io/milestone</url>
			<snapshots>
				<enabled>false</enabled>
			</snapshots>
		</repository>
	</repositories>

	<pluginRepositories>
		<pluginRepository>
			<id>spring-snapshots</id>
			<name>Spring Snapshots</name>
			<url>https://repo.spring.io/snapshot</url>
			<snapshots>
				<enabled>true</enabled>
			</snapshots>
		</pluginRepository>
		<pluginRepository>
			<id>spring-milestones</id>
			<name>Spring Milestones</name>
			<url>https://repo.spring.io/milestone</url>
			<snapshots>
				<enabled>false</enabled>
			</snapshots>
		</pluginRepository>
	</pluginRepositories>

	<scm>
		<connection>scm:git:git@192.168.56.200:common-tools/base-springboot-parent.git</connection>
		<developerConnection>scm:git:git@192.168.56.200:common-tools/base-springboot-parent.git</developerConnection>
		<url>git@192.168.56.200:common-tools/base-springboot-parent/tree/master</url>
    <tag>HEAD</tag>
  </scm>
	<distributionManagement>
		<repository>
			<id>releasesdeploy</id>
			<name>Nexus Release Repository</name>
			<url>http://192.168.56.200:8081/nexus/content/repositories/releases/</url>
		</repository>
		<snapshotRepository>
			<id>snapshotsdeploy</id>
			<name>Nexus Snapshot Repository</name>
			<url>http://192.168.56.200:8081/nexus/content/repositories/snapshots/</url>
		</snapshotRepository>
	</distributionManagement>
</project>
  ```
  
## 安装 nexus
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
      <id>snapshots</id>
      <mirrorOf>snapshots</mirrorOf>
      <url>http://192.168.56.200:8081/nexus/content/repositories/snapshots/</url>
    </mirror>
    <mirror>
      <id>releases</id>
      <mirrorOf>releases</mirrorOf>
      <url>http://192.168.56.200:8081/nexus/content/repositories/releases/</url>
    </mirror>
	<mirror>
      <id>central</id>
      <mirrorOf>central</mirrorOf>
      <url>http://192.168.56.200:8081/nexus/content/repositories/central/</url>
    </mirror>
  </mirrors>
  
  <profiles>
    <profile>
      <id>snapshots</id>
	  <activation>    
			<activeByDefault>false</activeByDefault>    
			<jdk>1.8</jdk>    
		</activation>    
		<properties>    
			<maven.compiler.source>1.8</maven.compiler.source>    
			<maven.compiler.target>1.8</maven.compiler.target>    
			<maven.compiler.compilerVersion>1.8</maven.compiler.compilerVersion>    
	  </properties> 
      <repositories>
        <repository>
          <id>snapshots</id>
          <url>http://snapshots</url>
          <releases><enabled>true</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </repository>
      </repositories>
     <pluginRepositories>
        <pluginRepository>
          <id>snapshots</id>
          <url>http://snapshots</url>
          <releases><enabled>true</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </pluginRepository>
      </pluginRepositories>
    </profile>
	
	<profile>
      <id>releases</id>
	  <activation>    
			<activeByDefault>false</activeByDefault>    
			<jdk>1.8</jdk>    
		</activation>    
		<properties>    
			<maven.compiler.source>1.8</maven.compiler.source>    
			<maven.compiler.target>1.8</maven.compiler.target>    
			<maven.compiler.compilerVersion>1.8</maven.compiler.compilerVersion>    
	  </properties> 
      <repositories>
        <repository>
          <id>releases</id>
          <url>http://releases</url>
          <releases><enabled>true</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </repository>
      </repositories>
     <pluginRepositories>
        <pluginRepository>
          <id>releases</id>
          <url>http://releases</url>
          <releases><enabled>true</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </pluginRepository>
      </pluginRepositories>
    </profile>
	
	<profile>
      <id>central</id>
	  <activation>    
			<activeByDefault>false</activeByDefault>    
			<jdk>1.8</jdk>    
		</activation>    
		<properties>    
			<maven.compiler.source>1.8</maven.compiler.source>    
			<maven.compiler.target>1.8</maven.compiler.target>    
			<maven.compiler.compilerVersion>1.8</maven.compiler.compilerVersion>    
	  </properties>    
      <repositories>
        <repository>
          <id>central</id>
          <url>http://central</url>
          <releases><enabled>true</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>central</id>
          <url>http://central</url>
          <releases><enabled>true</enabled><updatePolicy>always</updatePolicy></releases>
          <snapshots><enabled>true</enabled><updatePolicy>always</updatePolicy></snapshots>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles> 
  
  <activeProfiles>
	<activeProfile>snapshots</activeProfile>
	<activeProfile>releases</activeProfile>
	<activeProfile>central</activeProfile>
  </activeProfiles>
</settings>
   ```

## 安装 jenkins 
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

## 配置gitlab 提交自动触发
   ```
    1. 打开 jenkins
    2. 选择 build-project
    3. 构建触发器 --> URL:  http://192.168.56.20:8880/project/webim-demo-dev-build , 拷贝
    -----
    4. 打开 gitlab ,   http://192.168.56.20
    5. 选择对应 project
    6. setting --> integrations -->  将 3 得到的URL填到 webhooks 对应的 URL, 点击 "Add Webhook" 完成
   ```


  
 