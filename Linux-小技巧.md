# SSH 免登录

```
A -> B

在A操作如下:
1. 配置 /etc/hosts 
	17.17.9.24  qtj002
	
2. ssh-keygen -t rsa   							--> 输入文件名为 qtj001
3. 如果文件名不是默认，如本例 qtj001， 则需本步骤：
		echo "IdentityFile ~/.ssh/qtj001" >> ~/.ssh/config   也可以在  /etc/ssh/ssh_config 里添加
		
4. ssh-copy-id -i qtj001.pub root@17.17.9.24   根据提示输入qtj002 密码

5. ssh qtj002   							   验证，第一次需输入密码

注： 确保下列文件权限
		.ssh  			700
		.ssh/authorized_keys 	600
		.ssh/config             600
		
	也可以为每个服务器指定一个Host配置:  
	Host 17.17.9.24
        IdentityFile /path/to/your_id_rsa
		
同上步骤设置  B -> A
```