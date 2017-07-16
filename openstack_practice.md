# openstack 实践

## 环境准备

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
### FAQ
python-crypto 安装失败
```
这个是个bug
# mv /usr/lib64/python2.7/site-packages/pycrypto* /tmp/
# yum -y install python-crypto
```