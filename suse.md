# suse

## 安装完后需要操作

```
# 关闭防火墙 
systemctl stop SuSEfirewall2.service
systemctl stop SuSEfirewall2_init.service

systemctl disable SuSEfirewall2.service
systemctl disable SuSEfirewall2_init.service

# 设置密码可以登陆
sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config

# 启动sshd服务
systemctl restart sshd
systemctl enable sshd
```
## suse本地源
```
# 只下载包
zypper install --download-only <packagename>

# 创建目录
mkdir /tmp/meetbill

# 将下载的包移动到创建的目录中(下载的包缓存载/var/cache/zypp/packages/目录)
find /var/cache/zypp/packages/ -name "*.rpm" |  xargs -i cp {} /tmp/meetbill/

--------------------------------------------------------------
# 使用本地源
zypper ar file:///tmp/meetbill local-sles
zypper install <packagename>
```
## 文本界面与图形界面切换
```
开机为文本界面，由文本界面切换到图形界面   
方法1：
运行命令 #startx，需要先配置图形界面信息  
```