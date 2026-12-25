只有我没去青岛……

（ps：此做法可能比较猎奇但是呢过了……）

---

简单的的图论转换与计数 DP 题。

题意是让我们从给定的区间中选出 $1\sim k$ 个区间，使得它们的相交情况形成一棵树。

首先挖一下区间图的性质。区间图本质上是弦图，而一个连通的弦图如果不存在三元环，那它就一定不可能存在更长的环，换句话说，连通且无三元环的区间图就是一棵树。

为了方便处理，我们把选出的区间按左端点从小到大排序。

考虑当我们按顺序依次加入一个新区间 $[x, r]$ 时会发生什么：

1. 它和前面某个区间相交的充要条件是：前面那个区间的右端点 $\ge x$；
2. 如果它和前面所有区间都不交，那么整个图就不连通了；
3. 如果它和前面 $\ge 2$ 个区间相交，这就意味着有三个区间共同覆盖了点 $x$，必然产生三元环，图就不是树了。

所以，一个区间的选择方案是“优美”的，当且仅当：除了第一个区间可以随便选之外，之后加入的每一个区间，都必须恰好与前面选出的某一个区间相交。

根据上面的分析，我们在依次加入区间时，只关心前面所有区间中，右端点最大的两个即可。

不妨设当前选好的集合中，最大的两个右端点为 $a \le b$。

下一个要加入的区间左端点是 $x$，为了让它恰好只和 1 个区间相交，必须满足：

$$a < x \le b$$

如果 $x \le a$，那它就会和 $a$、$b$ 都相交（产生三元环）；如果 $x > b$，那就不连通。

加入这一个右端点为 $r$ 的新区间后，集合中最大的两个右端点就变成了 $\min(b,r)$ 和 $\max(b,r)$。

因此，我们设 $D_{a,b,s}$ 表示目前已经选了 $s$ 个区间，且当前最大的两个右端点为 $a \le b$ 的方案数。

考虑按左端点 $x$ 从小到大进行扫描线。在处理左端点为 $x$ 的所有区间前，先维护一个前缀和：

$$H_{b,s} = \sum_{a<x} D_{a,b,s}$$

那么对于一个具体的区间 $[x, r]$，我们枚举当前较大的右端点 $b$（显然 $b \ge x$），它就能直接从 $H_{b,s}$ 转移到新状态 $D_{\min(b,r), \max(b,r), s+1}$。

需要注意的是，对于同一个左端点 $x$ 的多个区间，必须先统一做完所有的转移计算，然后再把新增的 $D_{x,b,s}$ 累加进 $H$ 数组中。这样能严格保证转移条件 $a < x$，防止错误地把相同左端点的区间连续选进去（会形成环）。如果相同的区间 $[x,r]$ 出现了多次，我们可以先缩在一起，转移时直接乘上频数即可。

大小为 $1$ 的答案显然就是总数 $n$。从 $s=2$ 开始 DP，两个区间只要相交就是一棵合法的树。
我们设这两个区间的右端点为 $a \le b$：

- 如果 $a=b$：所有右端点为 $a$ 的区间必然覆盖点 $a$，两两必交。设右端点为 $a$ 的区间有 $e_a$ 个，方案数就是 $\binom{e_a}{2}$。
- 如果 $a<b$：右端点为 $a$ 的区间必包含点 $a$；而右端点为 $b$ 的区间只要左端点 $\le a$ 就能和它相交。预处理一下二维前缀和，这部分方案数就是 $e_a \times \sum_{l\le a} \text{cnt}_{l,b}$。

这部分暴力初始化即可，复杂度 $\mathcal O(m^2)$。

### 空间优化

如果你直接这么写了会发现一个问题：最大数据 $m=1000, k=200$，如果直接开三维数组 $1000 \times 1000 \times 200 \times 4$ 字节，大概需要 800MB 空间然后 MLE。

观察一下 DP 的性质：从 $s=2$ 起步，每次加入一个新区间，较小的右端点 $a$ 至少会增加 $1$（因为 $x>a$，且更新后较小的右端点必定 $\ge x$）。

稍微归纳一下就能发现，状态中永远满足 $s \le a+1$。

所以对每个 $a$，我们第一维不需要存 $k$ 个数，只需要存 $2 \le s \le \min(k, a+1)$ 即可。直接用一个一维大数组把有效状态连续铺开，这样一压，主要的状态数组只占约 330MB。

时间复杂度为 $\mathcal O(m^2k + qmk)$（其中 $q$ 为不同的区间种类数，$q \le n$），但是跑不满，可以通过。

此代码已过 QOJ 上的数据。

```cpp line-numbers
#include "segment.h"
#include <bits/stdc++.h>
using namespace std;

#define ll long long

const int M = 1005;
const int K = 205;
const int N = 3005;
const int mod = 998244353;

int ct[M][M];
int h[M][K];
int hm[M];
int hd[M];
int nx[N];
int er[N];
int co[N];
int ec[M];
int ss[M];
ll bs[M];

void init(int c, int t)
{
    (void)c;
    (void)t;
}

vector<int> segment(int n, int m, int k, vector<int> l, vector<int> r)
{
    vector<int> an(k + 1, 0);
    an[1] = n;
    if (k == 1)
    {
        return an;
    }
    memset(ct, 0, sizeof(ct));
    memset(h, 0, sizeof(h));
    memset(hm, 0, sizeof(hm));
    memset(ec, 0, sizeof(ec));
    memset(hd, -1, sizeof(hd));
    for (int i = 0; i < n; i++)
    {
        ct[l[i]][r[i]]++;
        ec[r[i]]++;
    }
    int q = 0;
    for (int x = 1; x <= m; x++)
    {
        for (int y = x; y <= m; y++)
        {
            if (ct[x][y])
            {
                er[q] = y;
                co[q] = ct[x][y];
                nx[q] = hd[x];
                hd[x] = q++;
            }
        }
    }
    bs[1] = 0;
    for (int a = 1; a <= m; a++)
    {
        ss[a] = min(k, a + 1) - 1;
        bs[a + 1] = bs[a] + (ll)(m - a + 1) * ss[a];
    }
    ll tot = bs[m + 1];
    int *d = new int[tot]();
    for (int b = 1; b <= m; b++)
    {
        int z = 0;
        for (int a = 1; a < b; a++)
        {
            z += ct[a][b];
            int w = (ll)ec[a] * z % mod;
            d[bs[a] + (ll)(b - a) * ss[a]] = w;
        }
        int w = (ll)ec[b] * (ec[b] - 1) / 2 % mod;
        d[bs[b]] = w;
    }
    for (int x = 1; x <= m; x++)
    {
        if (hd[x] != -1 && k >= 3)
        {
            for (int v = x; v <= m; v++)
            {
                int lm = min(hm[v], k - 2);
                if (!lm)
                {
                    continue;
                }
                int *hp = h[v];
                for (int e = hd[x]; e != -1; e = nx[e])
                {
                    int a = min(v, er[e]);
                    int b = max(v, er[e]);
                    int *tp = d + bs[a] + (ll)(b - a) * ss[a];
                    if (co[e] == 1)
                    {
                        for (int j = 0; j < lm; j++)
                        {
                            int y = tp[j + 1] + hp[j];
                            if (y >= mod)
                            {
                                y -= mod;
                            }
                            tp[j + 1] = y;
                        }
                    }
                    else
                    {
                        for (int j = 0; j < lm; j++)
                        {
                            int w = (ll)hp[j] * co[e] % mod;
                            int y = tp[j + 1] + w;
                            if (y >= mod)
                            {
                                y -= mod;
                            }
                            tp[j + 1] = y;
                        }
                    }
                }
            }
        }
        for (int v = x; v <= m; v++)
        {
            int *sp = d + bs[x] + (ll)(v - x) * ss[x];
            for (int j = 0; j < ss[x]; j++)
            {
                int w = sp[j];
                int y = h[v][j] + w;
                if (y >= mod)
                {
                    y -= mod;
                }
                h[v][j] = y;
                y = an[j + 2] + w;
                if (y >= mod)
                {
                    y -= mod;
                }
                an[j + 2] = y;
                if (w && hm[v] < j + 1)
                {
                    hm[v] = j + 1;
                }
            }
        }
    }
    delete[] d;
    return an;
}
```
