## 去掉字符串中的重复 IP

```
ip_all="127.0.0.1 127.0.0.2 127.0.0.1"
ip_all_new=$(echo ${ip_all} | awk '{for(i =1; i <=NF; i++){ if($i~/[0-9]\.[0-9]/) print $i }}'|sort -u)
echo $ip_all_new
```