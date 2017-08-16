# hadoop 部署
## 创建 hadoop 用户
root 身份登陆
```
useradd -m hadoop -s /bin/bash 
passwd hadoop
echo "hadoop  ALL=(ALL) NOPASSWD: ALL" >/etc/sudoers.d/hadoop 
```