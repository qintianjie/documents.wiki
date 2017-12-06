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
          ---> 高级 ---> Secret token ---> Generate --> 得到  Secret Token
         勾选:  Poll SCM
   ```

# Gitlab  配置
  ```
    1. 根据上述 3 得到的URL： http://192.168.56.200:8880/project/base-springboot-parent
    2.  Gitlab --> project --> base-springboot-parent  --> Settings --> Integration 
  ```