# docker
<!-- vim-markdown-toc GFM -->
* [应用](#应用)
    * [mysql](#mysql)
* [centos 6.5 上安装docker](#centos-65-上安装docker)
* [Alpine Linux](#alpine-linux)
* [docker tag](#docker-tag)
    * [语法](#语法)
    * [实例](#实例)
* [docker 容器故障致无法启动解决实例](#docker-容器故障致无法启动解决实例)
    * [启动容器失败](#启动容器失败)
* [centos7 上运行容器挂载卷没有写入权限](#centos7-上运行容器挂载卷没有写入权限)

<!-- vim-markdown-toc -->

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

## centos 6.5 上安装docker

```
rpm -ivh http://dl.Fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6
yum -y install docker-io
//更新device-mapper-libs
yum install device-mapper-*
/etc/init.d/docker start
```
**常见错误**
```
启动docker报错，错误log：
INFO[0000] Listening for HTTP on unix (/var/run/docker.sock) 
WARN[0000] You are running linux kernel version 2.6.32-431.el6.x86_64, which might be unstable running docker. Please upgrade your kernel to 3.10.0. 

docker: relocation error: docker: symbol dm_task_get_info_with_deferred_remove, version Base not defined in file libdevmapper.so.1.02 with link time reference

原因：是因为libdevmapper版本太旧，需要update【yum install device-mapper-*】 
```

## Alpine Linux 
Alpine Linux 打出的包非常小

Alpine Linux,一个只有5M的Docker镜像

## docker tag

docker tag : 标记本地镜像，将其归入某一仓库。

### 语法

docker tag [OPTIONS] IMAGE[:TAG] [REGISTRYHOST/][USERNAME/]NAME[:TAG]

### 实例
将镜像ubuntu:15.10标记为 runoob/ubuntu:v3 镜像。
```
root@runoob:~# docker tag ubuntu:15.10 runoob/ubuntu:v3
root@runoob:~# docker images   runoob/ubuntu:v3
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
runoob/ubuntu       v3                  4e3b13c8a266        3 months ago        136.3 MB
```

## docker 容器故障致无法启动解决实例
docker zabbix-server 启动异常退出后，启动失败，，，解决的方法如下

查找启动文件
```
root@ubuntu:~#find / -name 'docker-zabbix'
/xxxx/subvolumes/2086357831.../bin/docker-zabbix
/xxxx/subvolumes/080fd911a6.../bin/docker-zabbix
/xxxx/subvolumes/87bb2f9818...-init/bin/docker-zabbix
/xxxx/87bb2f98185649304c505.../bin/docker-zabbix
```
修改配置文件进行调试(多输出一些信息进行判断和调试)

### 启动容器失败
提示如下
```
Error response from daemon: driver failed programming external connectivity on endpoint zabbix (f76e6128eb80f9b9b2a50bc8642d7d9d25dc491b58fcccadcc700943487960bd):  (iptables failed: iptables --wait -t nat -A DOCKER -p tcp -d 0/0 --dport 10080 -j DNAT --to-destination 172.17.0.11:80 ! -i docker0: iptables: No chain/target/match by that name.
 (exit status 1))
Error: failed to start containers: zabbix
```
解决方法
```
重启docker
#systemctl restart docker
```

## centos7 上运行容器挂载卷没有写入权限

在CentOS7中运行容器，发现挂载的本地目录在容器中没有执行权限，原因是CentOS7中的安全模块selinux把权限禁掉了，至少有以下三种方式解决挂载的目录没有权限的问题：

1，在运行容器的时候，给容器加特权：

示例：docker run -i -t --privileged=true -v /home/docs:/src waterchestnut/nodejs:0.12.0

2，临时关闭selinux：

示例：su -c "setenforce 0"

之后执行：docker run -i -t -v /home/docs:/src waterchestnut/nodejs:0.12.0

注意：之后要记得重新开启selinux，命令：su -c "setenforce 1"

3，添加selinux规则，将要挂载的目录添加到白名单：

示例：chcon -Rt svirt_sandbox_file_t /home/docs

之后执行：docker run -i -t -v /home/docs:/src waterchestnut/nodejs:0.12.0