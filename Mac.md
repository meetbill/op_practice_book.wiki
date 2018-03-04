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