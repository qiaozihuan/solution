这道题别看用 c++ 做要高精度，用 py 只需几行。
## 思路
这道题使用二分算法，代码可以这样写：
```python
x=int(input())
y=int(input())
a=0
b=1
while b**x<=y: # **是乘方
    a=b;b=b*2
#二分算法
while a+1<b:
    mid=(a+b)//2
    if  mid**x<=y:
        a=mid
    else:
        b=mid
if a**x<=y:
    print(a)
else:
    print(b)

```
代码直接提交只能得 80 分， 2 个测试点是 RE ，如图。
![](https://cdn.luogu.com.cn/upload/image_hosting/orsee5ke.png)
我们只需添加这两行代码就可以过了。这两行代码可以不限制整数位数大小。
```python
import sys
sys.set_int_max_str_digits(0)
```
## AC 代码
```python
x=int(input())
y=int(input())
a=0
b=1
while b**x<=y: # **是乘方
    a=b;b=b*2
#二分算法
while a+1<b:
    mid=(a+b)//2
    if  mid**x<=y:
        a=mid
    else:
        b=mid
if a**x<=y:
    print(a)
else:
    print(b)

```
