# ubuntu 常见问题
## ssh无法登陆

ubuntu-14.04.5-server版本。

解决办法：

(1)关闭Ubuntu14.04的防火墙
```
root@meetbill:~# sudo ufw disable
```
防火墙在系统启动时自动禁用

(2)Ubuntu系统上安装、启动sshd服务
```
sudo apt-get install openssh-server
sudo /etc/init.d/ssh restart  
```