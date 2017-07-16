## keystone

### 安装手册

> * [安装 mariadb](https://github.com/BillWang139967/op_practice_book/wiki/mariadb)
> * [官方keystone手册](https://docs.openstack.org/mitaka/zh_CN/install-guide-rdo/keystone.html)

### 安装中问题

(1)创建keystone身份认证服务组件失败
```
[root@localhost ~]# openstack service create   --name keystone --description "OpenStack Identity" identity
An unexpected error prevented the server from fulfilling your request. (HTTP 500) (Request-ID: req-bf416d0b-f752-457b-b5b4-8fda97ce93ab)
```
日志
```
[root@localhost ~]# tail -f /var/log/keystone/keystone.log 
2017-07-16 17:48:27.603 21074 ERROR keystone.common.wsgi ProgrammingError: (pymysql.err.ProgrammingError) (1146, u"Table 'keystone.service' doesn't exist") [SQL: u'INSERT INTO service (id, type, enabled, extra) VALUES (%(id)s, %(type)s, %(enabled)s, %(extra)s)'] [parameters: {'type': u'identity', 'enabled': 1, 'id': '16f0eb934de74ccd8a4352a1bc0a8e95', 'extra': '{"description": "OpenStack Identity", "name": "keystone"}'}]
```
解决
```
#keystone-manage db_sync
然后再执行
# openstack service create   --name keystone --description "OpenStack Identity" identity
```

