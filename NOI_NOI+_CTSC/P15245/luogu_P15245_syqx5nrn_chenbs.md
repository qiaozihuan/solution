赛时 $96$ 分卡常卡不过，气笑了。

考虑把操作做一个转换：先将 $x$ 乘上 $2^k$，消耗 $k$ 步。然后接下来可以选择 $y \leftarrow y+1$ 或 $x \leftarrow x+2^i (0 \le i \le k)$，每次消耗一步。

本文中所有 $\log$ 底数都是 $2$。

## $\log^2$ 做法

先枚举 $k$。

此时若 $2^k x \ge y$，则还需要 $2^k x-y$ 次操作；否则，还需要：

$$\min_{z \ge y} \{ \operatorname{popcnt}(z-2^k x \bmod 2^k) + \lfloor \frac{z-2^k x}{2^k} \rfloor  + z-y\}$$

次操作。这个式子的意思是，先枚举 $y$ 加了多少，然后 $x$ 的低 $k$ 位可以任意加，用 `popcnt` 计算，高位只能慢慢加。

容易证明 $z \le y + \log V$，否则一定不优。

时间复杂度 $O(T \log^2 V)$。

## $\log$ 做法

计算出 $t = \lfloor \log{\frac{y}{x}} \rfloor$，那么 $x$ 乘 $2$ 的次数一定是 $t$ 或者 $t+1$。证明略。

## $\log\log$ 做法

想要 $y$ 加若干个 $1$ 更优，一定要使得 $y-2^k x$ 进位，因为这样才能让 $\operatorname{popcnt}$ 减少。

每次加 $\operatorname{lowbit}$ 容易做到 $O(T \log\log V)$。

我试了，卡不过。

```cpp
long long binary(long long x, long long y) {
    int t=__lg(y/x);
    long long ans=1e18;
    for(int tmp=t; tmp<=t+1; tmp++) {
        long long x2=x<<tmp;
        if(x2>=y) ans=min(ans, tmp+x2-y);
        else {
            long long val=y-x2, ya=0;
            ans=min(ans, tmp+__builtin_popcountll(val&((1ll<<tmp)-1))+(val>>tmp));
            while(ya<60) {
                long long lb=val&-val;
                val+=lb, ya+=lb;
                ans=min(ans, tmp+ya+__builtin_popcountll(val&((1ll<<tmp)-1))+(val>>tmp));
            }
        }
    }
    return ans;
}
```

## 正解

考虑优化那个 $\log\log V$ 的循环。发现只跟 $y-2^kx$ 的低 $6$ 位、以及右移 $6$ 位后末尾连续的 $1$ 数量有关。

把最后 $6$ 位拿出来预处理，记 $a_{i,j}$ 表示末 $6$ 位为 $i$、右移 $6$ 位后末尾还剩 $j$ 个连续的 $1$ 的最优解。

时间复杂度 $O(\log^3 V + T)$，可以通过。

```cpp

#include<bits/stdc++.h>
using namespace std;

int a[65][65];
void init(int c, int t) {
    for(int i=0; i<=63; i++) {
        for(int j=0; j<=63; j++) {
            long long x=((1ll<<j)-1)<<6|i;
            a[i][j]=114514;
            for(int k=0; k<=63; k++) a[i][j]=min(a[i][j], __builtin_popcountll(x+k)+k);
        }
    }
}
long long calc(long long x) {
    int cnt=__builtin_ctzll(~(x>>6));
    return __builtin_popcountll((x>>6)>>cnt)+a[x&63][cnt];
}

long long binary(long long x, long long y) {
    int t=63^__builtin_clzll(y/x);
    long long ans=(t+1)+(x<<(t+1))-y;
    long long val=y-(x<<t);
    ans=min(ans, t+calc(val&((1ll<<t)-1))+(val>>t));
    return ans;
}
```
