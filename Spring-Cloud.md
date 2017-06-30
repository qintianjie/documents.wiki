# Eureka
## client 添加自定义属性
### 在 application.yml 添加如下属性:
```
eureka: 
  instance: 
    metadata-map: 
      group: gray
      user:  qtj
      version: 20170629
```
### 启动时更改属性
```
nohup java -jar -Dspring.profiles.active=qa hello-sample-provider.jar --eureka.instance.metadata-map.group=nogray > hello-provider.out &
```

### 查看验证：
http://192.168.56.201:8761/eureka/apps 
```
<?xml version="1.0" encoding="utf-8"?>

<applications> 
  <versions__delta>1</versions__delta>  
  <apps__hashcode>UP_2_</apps__hashcode>  
  <application> 
    <name>HELLO-SAMPLE-PROVIDER</name>  
    <instance> 
      <instanceId>qtj002:hello-sample-provider:11011</instanceId>  
      <hostName>qtj002</hostName>  
      ...
      <metadata> 
        <user>qtj</user>  
        <version>20170629</version>  
        <group>nogray</group> 
      </metadata>  
      ...
    </instance>  
    <instance> 
      <instanceId>qtj001:hello-sample-provider:11011</instanceId>  
      <hostName>qtj001</hostName>  
      ...
      <metadata> 
        <user>qtj</user>  
        <version>20170629</version>  
        <group>gray</group> 
      </metadata>  
      ...
    </instance> 
  </application> 
</applications>
```
