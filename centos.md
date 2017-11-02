## 常见问题

### 1 分区时提示 You have not created a /boot/efi partition

EFI启动，安装的时候就需要建立 /boot/efi 分区

**解决方法**

> * (1)进BIOS，把启动模式EFI改成Legacy
> * (2)划分一个/boot/efi分区，挂载点/boot/efi，默认Efi System Partion类型（文件系统格式为FAT），大小200M，系统会自动强制为主分区

### 2 查看网卡UUID
虚拟机新增的网卡没有生成配置文件时可以使用
```
#nmcli con
```
### 3 从虚拟机硬盘文件.vmdk恢复数据

使用`Disk Genius`可以直接打开虚拟硬盘文件并导出数据

选择【硬盘】-->【打开虚拟硬盘文件】进行导出下数据

### 4 Linux 开机提示 kernel panic - not syncing: Attempted to kill init!
> * 开机到 grub 界面时按 e
> * 选择 kernel 行按 e
> * 在最后一行添加 enforcing=0 按回车保存退出
> * 按 b 重启