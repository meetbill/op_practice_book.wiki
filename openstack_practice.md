# openstack 实践

## keystone

启用OpenStack仓库源

在CentOS中
```
# yum install centos-release-openstack-mitaka
```
安装 OpenStack 客户端：
```
# yum install python-openstackclient
```
RHEL 和 CentOS 默认启用了 SELinux . 安装 openstack-selinux 软件包以便自动管理 OpenStack 服务的安全策略:
```
# yum install openstack-selinux
```