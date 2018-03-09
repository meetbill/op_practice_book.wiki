## 初始化

> * 安装 Vim-ide
> * 设置终端启动界面样式和默认样式
> * 安装 Virtual box
>   * 安装虚拟机后，安装驱动以自动适配分辨率【打开虚拟机】，设备(D) -> 安装增强功能(I)
> * 安装 OmniGraffle 流程图
>   * OmniGraffle7 注册码 Name: Appked SN: MFWG-GHEB-HYTW-CGHT-CSXU-QCNC-SXU 
> * 配置 rz，sz
>   * 其一,不需要输入很长的命令和密码，直接使用rz,sz加文件名，就能实现文件的收发。速度还很快。
>   * 其二,在中转了一台主机时，要在目标主机和本地主机之类，要传送文件，scp 相当的麻烦，需要输入多次命令用户密码.但 sz 直接可以穿透。
### 其他配置

连接外接的普通键盘时，”Windows” 键会被设置成 “Command（⌘）” 键，即，日常要进行复制粘贴时，需要使用 “Windows” 键进行使用

## 日常命令 
### sed
今天用 Mac 用 sed 写几个文本替换，用 -i 参数原地替换，发现不行.

`man sed`发现 `-i` 需要带一个字符串，用来备份源文件，这个字符串加在源文件名后面组成备份文件名。

如果这个字符串长度为0，就是说是个空串，那么不备份。
```
sed -i "bs" 's/Atl/Dog/g' example.txt  
```
这样会生成一个example.txtbs的备份文件。
如果不备份，直接给个空
```
sed -i "" 's/Atl/Dog/g' example.txt  
```
但是，不能省略。
## 日常问题处理
### outlook for mac 断电后重启，再次打开闪退

按住键盘上的 option，然后点 outlook ，修复 database 就可以了