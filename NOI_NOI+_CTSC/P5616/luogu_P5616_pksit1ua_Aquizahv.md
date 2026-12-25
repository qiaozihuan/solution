是时候来一发小清新 dp 题解了。

链接：[P5616 [MtOI2019] 恶魔之树](https://www.luogu.com.cn/problem/P5616)

## 思路

显然题意可以转化为「求所有子序列的 $\operatorname{lcm}$ 之和」。

首先，结合 $1\le s_{i}\le300$ 的限制，可以去个重，设值的个数为 $m$ 个，并记录每种值的出现次数 $cnt$。然后容易想到把质数分为 $p<\sqrt{300}$ 和 $\sqrt{300}<p'\le 300$ 的套路。

此时，对于小质数，对答案的统计不太方便，直接以 $\operatorname{lcm}$ 为状态即可。而在所有 $s_{i}$ 中只会出现至多一个大质数 $p'_{i}$，所以可以以每个 $s_{i}$ 的 $p'_{i}$ 为关键字排序（没有就是 $1$），令新数组为 $t_{i}$。然后 $t$ 就被分成了若干段，每段都有同一个 $p'$。然后就能 dp 了。

设 $dp_{i,j,0/1}$ 为遍历到 $t_{i}$，小质数的 $\operatorname{lcm}$ 为 $j$，$p'_{i}$ 没选/选时，所有大质数对答案的贡献。以下令 $j'=\operatorname{lcm}(j,\frac{t_{i}}{p'_{i}})$。

初始，$dp_{0,1,0}=1$。

若 $p'_{i} = p'_{i-1}$，则
$$
\begin{cases}
dp_{i,j,0}\gets dp_{i,j,0}+dp_{i-1,j,0}\\
dp_{i,j,1}\gets dp_{i,j,1}+dp_{i-1,j,1}\\
dp_{i,j',1}\gets dp_{i,j',1}+(dp_{i-1,j,0}\times p'_{i} +dp_{i-1,j,1})\times( 2^{cnt_{t_{i}}}-1)
\end{cases}
$$
否则
$$
\begin{cases}
dp_{i,j,0}\gets dp_{i,j,0}+dp_{i-1,j,0}+dp_{i-1,j,1}\\
dp_{i,j',1}\gets dp_{i,j',1}+(dp_{i-1,j,0}+dp_{i-1,j,1})\times p'_{i} \times( 2^{cnt_{t_{i}}}-1)
\end{cases}
$$

最后答案就是 $\sum (dp_{m,j,0}+dp_{m,j,1})\times j$。

### 细节

上式中的 $j$ 显然不能直接作为下标，我用的方法是预处理每个 $\operatorname{lcm}$ 的编号。比 $\sqrt{300}$ 小的质数集合 $P$ 为 $\lbrace 2,3,5,7,11,13,17\rbrace$，所以状态总数为 $\prod_{p\in P}(k_{p} +1)=17496\ (p^{k_{p}}\le 300,p^{k_{p}+1}>300)$。

分析时间复杂度，瓶颈是 dp 部分，数量级大概是 $300\times 17496\times 7\log 300 < 3e7$。可以接受，但是要稍微注意常数优化（其实我把存 $\operatorname{lcm}$ 对应编号的 `map` 换成 `unordered_map` 就基本没问题了，[最慢的点](https://www.luogu.com.cn/record/180264978)都不超过 $500ms$）。

# 代码

可以看到核心代码很短。`madd`、`mmul` 分别是模意义下的加法、乘法。

```cpp
// 2:8, 3:5, 5:3, 7:2, 11:2, 13:2, 17:2
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 3e5 + 5, M = 305, TOT = 2e4 + 5;
ll val[TOT];
int spr[] = {0, 2, 3, 5, 7, 11, 13, 17}, stot = 7, pow_2[N];
int n, MOD, a[N], tot, cnt[M], m, dp[M][TOT][2], ans;
unordered_map<ll, int> id;
pair<int, int> b[N], t[M];  // first存的是大质数，second存的是所有小质数的积
inline int madd(int x, int y) { return x + y >= MOD ? x + y - MOD : x + y; }
inline int msub(int x, int y) { return madd(x, MOD - y); }
inline int mmul(int x, int y) { return 1ll * x * y % MOD; }
inline ll gcd(ll x, ll y) { return y == 0 ? x : gcd(y, x % y); }
inline ll lcm(ll x, ll y) { return x / gcd(x, y) * y; }

void init()
{
    for (int i2 = 1; i2 <= 300; i2 *= 2)
    for (int i3 = 1; i3 <= 300; i3 *= 3)
    for (int i5 = 1; i5 <= 300; i5 *= 5)
    for (int i7 = 1; i7 <= 300; i7 *= 7)
    for (int i11 = 1; i11 <= 300; i11 *= 11)
    for (int i13 = 1; i13 <= 300; i13 *= 13)
    for (int i17 = 1; i17 <= 300; i17 *= 17)
    {
        ll x = 1ll * i2 * i3 * i5 * i7 * i11 * i13 * i17;
        val[++tot] = x;
        id[x] = tot;
    }
    pow_2[0] = 1; // 预处理2的幂次
    for (int i = 1; i <= n; i++)
        pow_2[i] = madd(pow_2[i - 1], pow_2[i - 1]);
}

int main()
{
#ifdef aquazhao
    freopen("data.in", "r", stdin);
    freopen("data.out", "w", stdout);
#endif
    cin >> n >> MOD;
    init();
    // cout << tot << endl;
    for (int i = 1; i <= n; i++)
        scanf("%d", a + i);
    for (int i = 1; i <= n; i++)
    {
        b[i] = {1, 1};
        for (int j = 1; j <= stot; j++)
            while (a[i] % spr[j] == 0)
            {
                a[i] /= spr[j];
                b[i].second *= spr[j];
            }
        b[i].first = a[i];
    }
    sort(b + 1, b + n + 1); // 按大质数排序
    for (int i = 1; i <= n; i++) // 去重
    {
        if (b[i] != b[i - 1])
            t[++m] = b[i];
        cnt[m]++;
    }
    dp[0][id[1]][0] = 1;
    for (int i = 1; i <= m; i++)
    {
        if (t[i].first == t[i - 1].first)
            for (int j = 1; j <= tot; j++)
            {
                ll x = lcm(val[j], t[i].second);
                dp[i][j][0] = madd(dp[i][j][0], dp[i - 1][j][0]);
                dp[i][j][1] = madd(dp[i][j][1], dp[i - 1][j][1]);
                dp[i][id[x]][1] = madd(dp[i][id[x]][1], mmul(madd(mmul(dp[i - 1][j][0], t[i].first), dp[i - 1][j][1]), pow_2[cnt[i]] - 1));
            }
        else
            for (int j = 1; j <= tot; j++)
            {
                ll x = lcm(val[j], t[i].second);
                dp[i][j][0] = madd(dp[i][j][0], madd(dp[i - 1][j][0], dp[i - 1][j][1]));
                dp[i][id[x]][1] = madd(dp[i][id[x]][1], mmul(mmul(madd(dp[i - 1][j][0], dp[i - 1][j][1]), t[i].first), pow_2[cnt[i]] - 1));
            }
    }
    for (int i = 1; i <= tot; i++)
        ans = madd(ans, mmul(madd(dp[m][i][0], dp[m][i][1]), val[i] % MOD));
    cout << ans << endl;
    return 0;
}
```

If you can，~~点个赞呗。~~
