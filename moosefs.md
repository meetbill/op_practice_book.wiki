## 输出挂载目录的大小
```
df -h | grep <匹配项> | awk '{print $3}' | tr -d G
```