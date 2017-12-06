# 例子
   git@192.168.56.200:common-tools/base-springboot-parent.git/

# Jenkins 配置
   ```
   1. Jenkins 创建 base-springboot-parent
   2. 选择项目 --> 配置 -->  源码管理 --> Git --> Repositories
          	Repository URL: git@192.168.56.200:common-tools/base-springboot-parent.git
                Credentials:    ssh 配置 
      ---> 高级 ----> RefSpec:  
                +refs/tags/*:refs/remotes/origin/tags/*
      ---> Branch Specifier (blank for 'any')
                */master
    3.  --> 构建触发器  
         勾选： Build when a change is pushed to GitLab. GitLab CI Service URL: http://192.168.56.200:8880/project/base-springboot-parent
         如需安全码，可:
          ---> 高级 ---> Secret token ---> Generate --> 得到  Secret Token 【150553a19b0047af31d2f87d497e8938】
         勾选:  Poll SCM
   ```

# Gitlab  配置
  ```
    1. 根据上述 3 得到 【URL】http://192.168.56.200:8880/project/base-springboot-parent
                      【Secret Token】 150553a19b0047af31d2f87d497e8938
    2.  Gitlab --> project --> base-springboot-parent  --> Settings --> Integration 
          将 1 的URL和Secret Token 分别填入对应输入框
    3.  Trigger 勾选：
          Tag push events
  ```

# 测试
  ```
   1.  修改源码，通过 git 提交，观察 jenkins 无自动触发
   2.  执行 mvn release 相关命令
       mvn release:clean
       mvn release:prepare   ----> jenkins 触发新的构建
       mvn release:perform
   3.  观察 nexus 同时发现 对应 tag 也发布
  ```