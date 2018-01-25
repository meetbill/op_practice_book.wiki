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
## 输入一个整数，输出该数二进制表示中1的个数。其中负数用补码表示。
```
def getOneCount(num):
    if num > 0:
        b_num=bin(b_num)
        count = b_num.count('1')
        print(b_num)
        return count
    elif num < 0:
        b_num = bin(~num)
        count = 8 - b_num.count('1')
        return count
    else:
        return 0
```