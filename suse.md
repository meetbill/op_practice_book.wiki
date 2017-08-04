# suse

## 安装完后需要操作

```
# 关闭防火墙 
systemctl stop SuSEfirewall2.service
systemctl disable SuSEfirewall2.service

# 设置密码可以登陆
sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config

# 启动sshd服务
systemctl restart sshd
systemctl enable sshd
```