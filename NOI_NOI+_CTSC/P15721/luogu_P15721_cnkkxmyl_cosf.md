什么叫做一道黑题场上过了一百多个。然后马上就降紫了。

观察到合并的策略是选择一个标号 $x$，然后依次进行 $1 \to 2, 2 \to 3, \dots, (x - 1) \to x$，以及 $n \to (n - 1), \dots, (x + 2) \to (x + 1)$，最后再将 $x, (x + 1)$ 合并。于是我们可以枚举最终 $x, x + 1$ 之间的边 $(u, v)$，那么其中一边的标号是 $1, \dots, x$，另一边是 $x + 1, \dots, n$。不妨假设 $1, \dots, x$ 是 $u$ 这边的。

那么此时 $u, v$ 两棵子树相对独立。考虑 $u$ 这一边，如果确定了标号 $1$ 的位置，容易发现标号 $1, \dots, x$ 构成了一个合法的拓扑序。拓扑序个数为 $n! \times \prod \mathit{sz}_u^{-1}$，因此可以 $O(n^3)$ 求出（当然这个复杂度应该过不了）。

直接计算可以发现会记重，这是因为一棵树可能有多种合法的 $x$，在每个 $x$ 都会被记入一次答案。我们不妨只在最大的 $x$ 记入。这就要求 $v$ 的标号不能为 $x + 1$，我们需要将 $v$ 标号为 $x + 1$ 的去掉。

回到拓扑序上面看，$v$ 标号为 $x + 1$ 等价于 $v$ 位于拓扑序末尾。因此 $v$ 在这个子树中的度数必须为 $1$。设其邻居为 $v'$，那么将 $v$ 删去后，剩下的一一对应到了 $v'$ 子树的拓扑序。因此这是一个相同形式的问题。

现在需要在 $O(n^2) \sim O(n)$ 的时间（预处理 $\sim$ 求答案）处理出 $u$ 子树内的拓扑序数量。

枚举根 $r$，我们可以预处理完整的树中以 $r$ 为根的拓扑序数量。然后，我们要剔除 $v$ 子树。回到 $n! \times \prod \mathit{sz}_u^{-1}$，其中 $n!$ 的改变量是容易处理的。后者可以分为 $v$ 子树内的 $\mathit{sz}$ 变化，和 $v$ 到 $r$ 路径上的 $\mathit{sz}$ 变化。前者可以预处理，后者可以对 $u$ 中所有的 $r$ 进行换根 dp。因此就做到了 $O(n)$。

```cpp
// 代码比较丑
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 3005
#define MOD 998244353ll

using ll = long long;
using pii = pair<int, int>;

int n;

vector<pii> e[MAXN];

ll fac[MAXN], inf[MAXN], inv[MAXN];

ll qpow(ll b, ll p)
{
    ll r = 1;
    while (p)
    {
        if (p & 1)
        {
            r = r * b % MOD;
        }
        b = b * b % MOD;
        p >>= 1;
    }
    return r;
}

template <typename T>
struct Edge
{
    int u, v;
};
Edge<int> es[MAXN], se[MAXN];
Edge<ll> te[MAXN];
ll tp[MAXN];

int sz[MAXN];

void dfs0(int p, int f)
{
    sz[p] = 1;
    for (auto [u, i] : e[p])
    {
        if (u == f)
        {
            continue;
        }
        dfs0(u, p);
        sz[p] += sz[u];
        se[i].u = sz[u];
        se[i].v = n - sz[u];
        if (p == es[i].u)
        {
            swap(se[i].u, se[i].v);
        }
    }
}

ll dfs1(int p, int f)
{
    sz[p] = 1;
    ll res = 1;
    for (auto [u, i] : e[p])
    {
        if (u == f)
        {
            continue;
        }
        res = res * dfs1(u, p) % MOD;
        sz[p] += sz[u];
    }
    return res * inv[sz[p]] % MOD;
}

ll dfs2(int p, int f, ll w, int vs)
{
    ll res = tp[p] * w % MOD * inf[n - 1] % MOD * fac[n - vs - 1] % MOD;
    for (auto [u, i] : e[p])
    {
        if (u == f)
        {
            continue;
        }
        if (u == es[i].u)
        {
            res = (res + dfs2(u, p, w * se[i].v % MOD * inv[se[i].v - vs] % MOD, vs)) % MOD;
        }
        else
        {
            res = (res + dfs2(u, p, w * se[i].u % MOD * inv[se[i].u - vs] % MOD, vs)) % MOD;
        }
    }
    return res;
}

ll calc(int u, int v, int i)
{
    if (u == es[i].u)
    {
        return dfs2(u, v, qpow(te[i].v, MOD - 2), se[i].v);
    }
    else
    {
        return dfs2(u, v, qpow(te[i].u, MOD - 2), se[i].u);
    }
}

ll calc2(int u, int v, int i)
{
    if (e[u].size() == 1)
    {
        return 1;
    }
    else if (e[u].size() != 2)
    {
        return 0;
    }
    if (i == e[u][0].second)
    {
        return calc(e[u][1].first, u, e[u][1].second);
    }
    else
    {
        return calc(e[u][0].first, u, e[u][0].second);
    }
}

int main()
{
    cin >> n;
    fac[0] = 1;
    for (int i = 1; i <= n; i++)
    {
        fac[i] = fac[i - 1] * i % MOD;
    }
    inf[n] = qpow(fac[n], MOD - 2);
    for (int i = n; i; i--)
    {
        inf[i - 1] = inf[i] * i % MOD;
        inv[i] = inf[i] * fac[i - 1] % MOD;
    }
    for (int i = 1; i < n; i++)
    {
        int u, v;
        cin >> u >> v;
        e[u].emplace_back(v, i);
        e[v].emplace_back(u, i);
        es[i] = {u, v};
    }
    dfs0(1, 0);
    ll res = 0;
    for (int i = 1; i <= n; i++)
    {
        tp[i] = dfs1(i, 0) * fac[n] % MOD;
        res = (res + tp[i]) % MOD;
    }
    for (int i = 1; i < n; i++)
    {
        te[i].u = dfs1(es[i].u, es[i].v);
        te[i].v = dfs1(es[i].v, es[i].u);
    }
    for (int i = 1; i < n; i++)
    {
        ll a = calc(es[i].u, es[i].v, i);
        ll b = calc2(es[i].u, es[i].v, i);
        ll c = calc(es[i].v, es[i].u, i);
        ll d = calc2(es[i].v, es[i].u, i);
        res = (res + a * (c + MOD - d) + c * (a + MOD - b)) % MOD;
    }
    cout << res << '\n';
    return 0;
}

```
