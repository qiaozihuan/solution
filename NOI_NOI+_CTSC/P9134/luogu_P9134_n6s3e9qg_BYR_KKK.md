考虑二分答案 $x$，此时考虑有 $x$ 个模块，每次操作：

1. 拧 $k$ 个螺丝，要求每个模块已经拧上的螺丝数量不降。
2. 删去最前面的模块。

贪心发现一定是选最小的 $k$ 个拧上。二分后可以做到 $O(n)$ check。时间复杂度 $O(n\log ans)$。

$ans$ 太大了。众所周知 THUPC 是无限制自由搏斗，oeis 发现令 $a_1=1$，$a_i=\lceil\frac{\sum\limits_{1}^{i-1}a_p}{k-1}\rceil$，则答案为 $a_n$。时间复杂度 $O(n)$。

后面写一个 python 就全对了。

ptz camp 搬了这道题，但是无解要求输出 `-1`，QOJ 上合并了两道题，所以数据中无解是 `Poor E.S.!`，无敌了。代码：

```python
import sys
sys.setrecursionlimit(10**7)
sys.set_int_max_str_digits(50000)
n, k = map(int, input().split())
if (k==1 and n>1):
    print("Poor E.S.!")
    sys.exit(0)
if k==1:
    print("1")
    sys.exit(0)
s=1
a=0
for i in range(2,n+1,1):
    a=(s+k-2)//(k-1)
    s+=a
print(a)
```
