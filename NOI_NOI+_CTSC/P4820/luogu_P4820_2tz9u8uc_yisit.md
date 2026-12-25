# 题解：P4820 [国家集训队] 书堆
[ **_link_** ](https://www.luogu.com.cn/problem/P4820)
## 题目分析

只有一本书时，这本书的重心落在桌子边缘上，伸出桌面的长度就是  $\frac{1}{2}$。

有两本书时，第一本书的重心就落在第二本书的边缘上，两本书的重心落在桌子边缘上，两本书的重心就是在最下面一本书的右端  $\frac{1}{4}$ 处。那么伸出  $\frac{1}{2} + \frac{1}{4}$。

三本书时，可以再多伸长 3 本书的重心 $\frac{1}{6}$。

继续计算可以发现规律， $i$ 本书的重心就落在最下面一本书的右端 $\frac{1}{2\times i}$ 处。
  
那么我们要求的伸出的总长度就是：  
$$
\sum(\frac{1}{2\times i}) = \sum(1 \div i) \div 2
$$ 

 $\sum(\frac{1}{2\times i})$  就是调和级数求和，如果 $n$ 比较小，我们就直接  $O(n)$  求，因为  $n$  比较小的时候用极限公式求误差会比较大。

 如果 n 很大，我们就用调和级数的极限公式  
 $$
 \sum(1 \div i) (i = 1 \sim n) = \ln(n + 1) + \gamma
 $$ 
 
  $\gamma$  是欧拉常数， $\gamma \approx 0.5772156649015328...$

然后就做完了。

## 代码

```cpp
#include <iostream>
#include <cstdlib>
#include <cstdio>
#include <cstring>
#include <cmath>
#include <algorithm>
 
using namespace std;
 
typedef double LF;
typedef long long LL;
 
#define r 0.5772156649
 
const LF Eps = 1e-10;
 
LL n, m;
 
LF Ans;
 
int main()
{
    scanf("%lld%lld", &n, &m);
    if (n <= 1000000ll)
    {  
        for (int i = 1; i <= n; ++i)
            Ans += 1.0 / (LF)i;
    }
    else Ans = log((LF)(n + 1)) + r;
    Ans /= 2.0; Ans *= (LF)m;
    printf("%d\n", (int)(Ans - Eps));
    return 0;
}
```

### 代码简析

- 如果 $n  \leqslant  1000000$，则直接计算调和级数的部分和：
  
```cpp
       for (int i = 1; i <= n; ++i)
           Ans += 1.0 / (LF)i;
```

- 否则，使用调和级数的近似公式：
```cpp
       Ans = log((LF)(n + 1)) + r;
```
- 计算结果乘以  $m$  并除以 2：

```cpp
     Ans /= 2.0; Ans *= (LF)m;
```
- 输出结果，减去一个很小的常数  $Eps$  以避免浮点数精度问题：

```cpp
     printf("%d\n", (int)(Ans - Eps));
```
[逻辑分析](https://metaso.cn/search/8602219549650096128/interactive?dataId=8602219549759148032&targetType=0)

**完结撒花**
