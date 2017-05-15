# nc检测端口

nc检测端口更方便，同时批量进行检测端口的话是非常好的工具

# nc检测端口的用法

nc -z %IP %PORT

-z表示检测或者扫描端口

```
[root@meetbill ~]# nc -z  192.168.1.197 22
Connection to 192.168.1.197 22 port [tcp/ssh] succeeded!
```
检测失败时无返回结果