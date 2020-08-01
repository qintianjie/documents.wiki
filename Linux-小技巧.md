### 内核升级  
```
yum -y update
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
rpm -Uvh https://www.elrepo.org/elrepo-release-7.0-3.el7.elrepo.noarch.rpm
yum --disablerepo="*" --enablerepo="elrepo-kernel" list available
# 其中 kernel-lt 是长期支持， kernel-mt 是最新稳定版
yum --enablerepo=elrepo-kernel install -y kernel-lt

awk -F\' '$1=="menuentry " {print i++ " : " $2}' /etc/grub2.cfg
vim /etc/default/grub  修改  GRUB_DEFAULT=0  

重启 unmae -r 查看

升级安装的组件
dnf update
```

### 安装源
```
yum -y install epel-release
```
### SSH 免登录 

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

###  免登录 shell 脚本, 注意输入参数与 ssh-key-gen 输入的文件名相同  
https://github.com/qintianjie/documents/wiki/ssh.sh 

###  CentOS 关闭防火墙
```
sudo systemctl stop firewalld.service #停止firewall
sudo systemctl disable firewalld.service #禁止firewall开机启动
```
### CentOS  设置 hostname
```
hostnamectl set-hostname qtj001
```
### CentOS 脚本颜色
```
export PS1="\[\e[31;1m\]\u@\h\[\e[31;1m\] \w \$\[\e[32;0m\]"
export PS1="\[\e[35;1m\]\u@\h\[\e[35;1m\] \w \$\[\e[32;0m\]"
```

### IPV6 禁用
netstat -tuln  
/etc/default/grub  在GRUB_CMDLINE_LINUX加上的后面句首加上ipv6.disable=1  
grub2-mkconfig -o /boot/grub2/grub.cfg   
重启 

### 网卡从 eth0 开始  
ifconfig / ip a / dmesg |grep eth 等查看  
/etc/default/grub  在GRUB_CMDLINE_LINUX加上的后面句首加上 net.ifnames=0 biosdevname=0     
grub2-mkconfig -o /boot/grub2/grub.cfg  
重启  

最终的配置:   
```
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="ipv6.disable=1 net.ifnames=0 biosdevname=0 crashkernel=auto rd.lvm.lv=centos/root rd.lvm.lv=centos/swap rhgb quiet"
GRUB_DISABLE_RECOVERY="true"
```

修改网卡名：  
```
root@qtj04 /etc/sysconfig/network-scripts $mv ifcfg-ens33 ifcfg-eth0
root@qtj04 /etc/sysconfig/network-scripts $mv ifcfg-ens37 ifcfg-eth1
root@qtj04 /etc/sysconfig/network-scripts $vim ifcfg-eth0
root@qtj04 /etc/sysconfig/network-scripts $vim ifcfg-eth1

修改
NAME=eth0
DEVICE=eth0

/etc/init.d/network restart

ifconfig  查看

新系统，确保 /etc/resolve.conf 有
nameserver 192.168.56.2
```

### Python & pip3 安装  
```
./configure --prefix=/usr/local/python3 --enable-optimizations --with-ssl
```