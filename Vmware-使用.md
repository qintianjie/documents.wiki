一键启停多个VM虚拟机

创建 xxx.bat 文件，加入如下内容，双击验证。
```
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" start "H:\vmware\centos7v64h001\centos7v64h001.vmx" nogui
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" start "H:\vmware\centos7v64h002\centos7v64h002.vmx" nogui
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" start "H:\vmware\centos7v64h003\centos7v64h003.vmx" nogui
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" start "H:\vmware\centos7v64h004\centos7v64h004.vmx" nogui
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" start "H:\vmware\centos7v64h005\centos7v64h005.vmx" nogui
```
停止则将 start 替换成 stop 即可
```
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" stop "H:\vmware\centos7v64h001\centos7v64h001.vmx" nogui
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" stop "H:\vmware\centos7v64h002\centos7v64h002.vmx" nogui
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" stop "H:\vmware\centos7v64h003\centos7v64h003.vmx" nogui
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" stop "H:\vmware\centos7v64h004\centos7v64h004.vmx" nogui
"D:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe" stop "H:\vmware\centos7v64h005\centos7v64h005.vmx" nogui
```