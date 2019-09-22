# Eclipse 创建项目，默认JDK版本设置

在 ~/.m2/setting.xml 里添加如下内容:  

```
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
```

# 新拉版本号修改
pom.xml 添加   
```
<plugin>
   <groupId>org.codehaus.mojo</groupId>
   <artifactId>versions-maven-plugin</artifactId>
   <configuration>
      <generateBackupPoms>false</generateBackupPoms>
   </configuration>
</plugin>
```

命令行  
```
mvn versions:set -DnewVersion=1.0.18-SNAPSHOT
```