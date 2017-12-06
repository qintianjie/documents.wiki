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
         勾选:  Poll SCM
   ```