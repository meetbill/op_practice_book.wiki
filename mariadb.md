## centos7.3 上安装mariadb

centos7.3默认数据库为mariadb

* yum install mariadb mariadb-server
* systemctl start mariadb ==> 启动mariadb
* systemctl enable mariadb ==> 开机自启动
* mysql_secure_installation ==> 设置 root密码等相关
* mysql -uroot -p123456 ==> 测试登录！