# 题解

写了一发 $ \Omicron(2^n n) $，发现过了，但是跟题解都不一样，来写题解。

## 正文

### 题意

给你一张 $n$ 个点，$m$ 条边的图，让你数有多少个排列（或者直接数概率），满足按照排列的顺序能贪心地生成出一个最大独立集。

### step 1

先考虑找最大独立集。

注意到一般图最大独立集是 NP 完全问题，但 $ n \le 20 $，可以直接 $ \Omicron(2^n) $ 的时间暴力找每个独立集。

因此有这样一个可行思路：先找出所有最大独立集，再分别算每个独立集的方案数。

### step 2

发现这样一个事实：我们只关心最大独立集里面点的标号，而对于不在最大独立集里的点，我们只关心他们的出现位置。

举个例子：

![](https://cdn.luogu.com.cn/upload/image_hosting/nscsgk82.png)

对于上面这张图，圆点表示在最大独立集里的点。

对于 $l1$、$l2$、$l3$，这几段里的点一定在 $1$、$2$、$3$ 点的领域里，否则，该点会被加入最大独立集，矛盾。

那么我们只关心 $l1$、$l2$、$l3$ 这 $3$ 段中每个位置可选的点的个数。

### step 3

有了上面的思考，可以定义如下 dp 式子：

$ f_{i, S} $ 表示已经考虑了排列的前 $i$ 个位置，当前独立集为 $S$。

令 $ \mathrm{Ng}(u) $ 表示 $u$ 点的邻域（即与它相邻的点），$ N(S) $ 表示 $ \lor_{x \in S}\mathrm{Ng}(x) $。

那么发现，上面提到的 “可以选择的点的个数” 已经被包含在状态里了。

具体的：还有 $ |N(S)| - i + |S| $ 个点可以选进排列，但是不能被加进最大独立集。

有转移式：

![](https://cdn.luogu.com.cn/upload/image_hosting/gayhhm79.png)

## code


```cpp
#include <bits/stdc++.h>

using namespace std;

#ifdef local_ctz
#define info(...) fprintf(stderr, __VA_ARGS__)
#else
#define info(...) (__VA_ARGS__)
#endif

using ll_t = long long;

#define popcount(s) __builtin_popcount(s)

const int N = 21, S = 1048587;
const int mod = 998244353;

int n, m;
int ng[N];
ll_t dp[N][S];

ll_t Pow(ll_t a, int n = mod - 2)
{
    ll_t r = 1;
    for (; n; (a *= a) %= mod, n >>= 1)
        if (n & 1)
            (r *= a) %= mod;
    return r;
}

int main()
{
    ios::sync_with_stdio(false), cin.tie(NULL);
    cin >> n >> m;
    for (int i = 1; i <= m; ++i)
    {
        int u, v;
        cin >> u >> v;
        ng[u] |= (1 << (v - 1));
        ng[v] |= (1 << (u - 1));
    }
    int U = (1 << n);
    dp[0][0] = 1;
    for (int i = 0; i < n; ++i)
        for (int s = 0; s < U; ++s)
        {
            if (!dp[i][s])
                continue;
            int ns = 0;
            for (int u = 1; u <= n; ++u)
                if (s & (1 << (u - 1)))
                    ns |= ng[u];
            (dp[i + 1][s] += dp[i][s] * (popcount(ns) - (i - popcount(s))) % mod) %= mod;
            for (int u = 1; u <= n; ++u)
                if (!(ns & (1 << (u - 1))) && !(s & (1 << (u - 1))))
                    (dp[i + 1][s | (1 << (u - 1))] += dp[i][s]) %= mod;
        }
    int maxc = 0;
    for (int s = 0; s < U; ++s)
        if (dp[n][s])
            maxc = max(maxc, popcount(s));
    ll_t ans = 0;
    for (int s = 0; s < U; ++s)
        if (popcount(s) == maxc)
            (ans += dp[n][s]) %= mod;
    ll_t t = 1;
    for (int i = 1; i <= n; ++i)
        (t *= i) %= mod;
    printf("%lld\n", ans * Pow(t) % mod);
    return 0;
}
```


###### ~~希望能过审！！！~~
