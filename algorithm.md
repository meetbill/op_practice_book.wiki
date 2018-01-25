## 最大公约数

两个正整数a和b（a>b），它们的最大公约数等于(b)和(a除以b的余数c)之间的最大公约数。
```
while b: 
    a,b=b,a%b

最后的a 就是最大公约数
```

## 最小公倍数

先用辗转相除法求出最大公约数，然后再利用（最小公倍数=两数乘积/最大公约数）求得最小公倍数。

```
def min(a, b):
    c = a*b
    while b: a,b = b, a%b
    return c//a
```
## 中位数
```
def median(data):
    data.sort()
    half = len(data) // 2
    return (data[half] + data[~half])/2
```
