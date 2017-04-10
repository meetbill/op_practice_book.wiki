# docker

Docker daemon日志的位置，根据系统不同各不相同。  
* Ubuntu - /var/log/upstart/docker.log
* CentOS - /var/log/daemon.log | grep docker
* Red Hat Enterprise Linux Server - /var/log/messages | grep docker