## 新拉版本号修改
pom.xml 添加   
`
<plugin>   
  <groupId>org.codehaus.mojo</groupId>   
  <artifactId>versions-maven-plugin</artifactId>
				<configuration>
					<generateBackupPoms>false</generateBackupPoms>
				</configuration>
			</plugin>
`

命令行  
`
mvn versions:set -DnewVersion=1.0.18-SNAPSHOT
`