# 常用技巧

## Linux

### 查看某进程真正的当前目录地址

即发出命令启动该进程时所在的目录

/proc/<进程pid>/cwd 为一个链接文件，这个文件所链接的地址就是进程真正的当时目录地址

ls -l /proc/process_pid/cwd 命令就可以看到了

## .ssh 目录权限

```
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

## systemctl 文件位置

* /etc/systemd/system      系统或用户提供的配置文件
* /run/systemd/system      软件运行时生成的配置文件
* /usr/lib/systemd/system  系统或第三方软件安装时添加的配置文件

