# docker

Docker daemon日志的位置，根据系统不同各不相同。  
* Ubuntu - /var/log/upstart/docker.log
* CentOS - /var/log/daemon.log | grep docker
* Red Hat Enterprise Linux Server - /var/log/messages | grep docker

## 导入导出镜像

导出 #docker save -o centos.tar imagesid 

导出 #docker load -i centos.tar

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
