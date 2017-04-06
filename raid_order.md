# raid组 和 linux 磁盘的设备文件的关系

## 说明

linux的磁盘设备(有raid情况下)比如/dev/sda, sdb, sdc等等在某些情况下会混乱掉，主要和raid 卡的虚拟磁盘编号相关

如下:/dev/sda,sdb,sdc等是根据以下的虚拟磁盘顺序进行排序的，虚拟磁盘是从0开始的，假如这个时候重新创建个raid组，不论卡槽的位置如何，重启服务器后，新做的raid组的盘会变为sda

```
[root@meetbill ~]# /opt/MegaRAID/MegaCli/MegaCli64 -LdPdInfo -aALL | grep Vir
Number of Virtual Disks: 6
Virtual Drive: 1 (Target Id: 1)
Virtual Drive: 2 (Target Id: 2)
Virtual Drive: 3 (Target Id: 3)
Virtual Drive: 4 (Target Id: 4)
Virtual Drive: 5 (Target Id: 5)
Virtual Drive: 6 (Target Id: 6)
```
## 测试

### 找到系统中的 sdx 对应的卡槽位置

```
[root@meetbill ~]# dd if=/dev/sdb of=/dev/null bs=8k
测试磁盘读能力,可以看下卡槽的哪个硬盘在闪烁
```
