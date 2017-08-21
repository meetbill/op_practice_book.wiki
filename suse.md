# suse

<!-- vim-markdown-toc GFM -->
* [查看版本](#查看版本)
* [安装完后需要操作](#安装完后需要操作)
* [suse 本地源](#suse-本地源)
* [文本界面与图形界面切换](#文本界面与图形界面切换)
* [配置网络](#配置网络)

<!-- vim-markdown-toc -->
## 查看版本
```
cat /etc/SuSE-release
```

## 安装完后需要操作

```
# 关闭防火墙
systemctl stop SuSEfirewall2.service
systemctl stop SuSEfirewall2_init.service

systemctl disable SuSEfirewall2.service
systemctl disable SuSEfirewall2_init.service

# 设置密码可以登陆
sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config

# 启动 sshd 服务
systemctl restart sshd
systemctl enable sshd
```
## suse 本地源
```
# 只下载包
zypper install --download-only <packagename>

# 创建目录
mkdir /tmp/meetbill

# 将下载的包移动到创建的目录中（下载的包缓存载 /var/cache/zypp/packages/ 目录）
find /var/cache/zypp/packages/ -name "*.rpm" |  xargs -i cp {} /tmp/meetbill/

--------------------------------------------------------------
# 使用本地源
zypper ar file:///tmp/meetbill local-sles
zypper install <packagename>
```
## 文本界面与图形界面切换
```
开机为文本界面，由文本界面切换到图形界面
方法 1：
运行命令 #startx，需要先配置图形界面信息
```

## 配置网络
1、设置 ip 地址
```
vi /etc/sysconfig/network/ifcfg-eth0   #编辑配置文件
BOOTPROTO='static'   # 【静态 IP】
BROADCAST='192.168.21.255'   # 广播地址
IPADDR='192.168.21.172'   # 【IP 地址】
NETMASK='255.255.255.0'   # 【子网掩码】
NETWORK='192.168.21.0'  # 网络地址
STARTMODE='auto'    # 【开机启动网络】
```
2、设置网关
```
vi /etc/sysconfig/network/routes #编辑文件
default 192.168.21.2 # 【网关】
```
3、设置 dns
```
vi /etc/resolv.conf   #编辑文件
nameserver 8.8.8.8
```

systemctl restart network#重启网络