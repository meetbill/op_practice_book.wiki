## 常见问题

### 分区时提示 You have not created a /boot/efi partition

EFI启动，安装的时候就需要建立 /boot/efi 分区

**解决方法**

> * (1)进BIOS，把启动模式EFI改成Legacy
> * (2)划分一个/boot/efi分区，挂载点/boot/efi，默认Efi System Partion类型（文件系统格式为FAT），大小200M，系统会自动强制为主分区