# docker

Docker daemon日志的位置，根据系统不同各不相同。  
* Ubuntu - /var/log/upstart/docker.log
* CentOS - /var/log/daemon.log | grep docker
* Red Hat Enterprise Linux Server - /var/log/messages | grep docker

## 应用
### mysql
**(1)拉取镜像**
这里我们拉取官方的镜像,标签为5.6

meetbill@Linux:~$ docker pull mysql:5.6

等待下载完成后，我们就可以在本地镜像列表里查到REPOSITORY为mysql,标签为5.6的镜像。

**(2)使用mysql镜像**

运行容器
```
meetbill@Linux:~$mkdir mysql;cd mysql
meetbill@Linux:~/mysql$ docker run -d \
--restart always \
-p 3306:3306 \
--name mymysql \
-v $PWD/data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=123456  mysql:5.6
```
命令说明：
> * -p 3306:3306：将容器的3306端口映射到主机的3306端口
> * -v $PWD/data:/var/lib/mysql：将主机当前目录下的data目录挂载到容器的/mysql_data
> * -e MYSQL_ROOT_PASSWORD=123456：初始化root用户的密码

## 常见问题

### ip转发功能

创建容器的时候报错 WARNING: IPv4 forwarding is disabled. Networking will not work.

**查看**
```
[root@meetbill ~]#sysctl net.ipv4.ip_forward
```

**临时更改**

```
[root@meetbill ~]#sysctl -w net.ipv4.ip_forward=1
```

**永久更改**

```
[root@meetbill ~]#sed -i '/net.ipv4.ip_forward/ s/\(.*= \).*/\11/' /etc/sysctl.conf
```

## centos 6.5 上安装docker

```
rpm -ivh http://dl.Fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6
yum -y install docker-io
//更新device-mapper-libs
yum install device-mapper-*
/etc/init.d/docker start
```