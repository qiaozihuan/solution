显然，题目要求的“全班都能够有座位的概率”即为全班都有座的方案数与总方案数之比。

总方案数为全排列，即 $K^N$。

对于 $N>K$ 时，答案显然为 $0$；

下面考虑合法的方案数。我们用一个小技巧，把所有的座椅变成一个环，此时我们可以保证每一个人都有座位。这样对于每一个人来说，方案数有 $(k+1)^{n-1}$ 种。又因为我们需要的这个空座即第 $K+1$ 个共有 $(K-N+1)$ 种可能，所以概率为：

$$
\frac{(K+1)^{N-1}\times (K-N+1)}{K^N}
$$

但是比较恶心的点是这道题要用高精度，所以我们友情提供一份 Python 代码。

代码如下：
```python
import fractions
import math

T=int(input())

for i in range(T):
    N,K=map(int,input().split())
    if N>K:
        print(0,1)
    else:
        ans1=((K+1)**(N-1))*(K-N+1)
        ans2=K**N
        tmp=math.gcd(ans1,ans2)
        print(ans1//tmp,ans2//tmp)
```
