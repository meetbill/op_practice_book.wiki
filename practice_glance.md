## 镜像服务

### 安装

[官方安装手册](https://docs.openstack.org/mitaka/zh_CN/install-guide-rdo/glance.html)

## FAQ

(1)上传镜像失败，报503
```
[root@localhost ~]# openstack image create "cirros"   --file cirros-0.3.4-x86_64-disk.img   --disk-format qcow2 --container-format bare   --public
503 Service Unavailable: The server is currently unavailable. Please try again at a later time. (HTTP 503)
```
日志
```
[root@localhost ~]# tail /var/log/glance/api.log
2017-07-16 18:55:05.018 21618 WARNING keystonemiddleware.auth_token [-] Identity response: {"error": {"message": "The request you have made requires authentication.", "code": 401, "title": "Unauthorized"}}
```
经分析是`keystone_authtoken`处glance的密码设置为了glance连接数据库的密码，此处密码应该是为认证服务中你为 glance 用户设置的密码。