可以发现每一层的决策是独立的，可以用乘法原理。

对于第 $i$ 层来说，设所有点的 LCA 为 $l$，那么 $k$ 至少要为 $2(i - d_l)$，否则第 $i$ 层内部的点都跨不过去。当 $k \ge 2(i - d_l)$ 时第 $i$ 层的点可以互相到达。

当 $k \ge 2(i - d_l + 1)$ 时，第 $i$ 层任意节点都可以到达第 $i + 1$ 层的任意节点，因此此时第 $i$ 层的方案数是节点个数的阶乘。

当 $k = 2(i - d_l) + 1$ 时，只有部分点能到达下一层节点。注意此时因为 $k \lt 2((i + 1) - d_l)$，所以第 $i + 1$ 层的节点的 LCA 必定是 $l$ 的一个真后代 $l'$。设 $l$ 到 $l'$ 路径上第一个点为 $u$，那么只有在 $u$ 子树内的第 $i$ 层节点能到达 $i + 1$ 层的点。这相当于固定了这一层的最后一个点。

使用前缀商优化即可。

```cpp
#include <iostream>
#include <vector>
using namespace std;

#define MAXN 500005
#define MAXL 21
#define MOD 1000000007ll

using ll = long long;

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

ll fac[MAXN], inf[MAXN];

int n, q, md = 0;

vector<int> qs;

vector<int> e[MAXN];

ll res[MAXN];

int dep[MAXN], dfn[MAXN], las[MAXN], idx = 0;
vector<int> buc[MAXN];
bool lef[MAXN];

int fa[MAXL][MAXN];

int lc[MAXN];

void dfs(int p, int f)
{
    dep[p] = dep[f] + 1;
    buc[dep[p]].push_back(p);
    md = max(md, dep[p]);
    fa[0][p] = f;
    dfn[p] = ++idx;
    lef[p] = true;
    for (int i = 1; i < MAXL; i++)
    {
        fa[i][p] = fa[i - 1][fa[i - 1][p]];
    }
    for (int u : e[p])
    {
        if (u == f)
        {
            continue;
        }
        lef[p] = false;
        dfs(u, p);
    }
    las[p] = idx;
}

int lca(int u, int v)
{
    if (!u || !v)
    {
        return u | v;
    }
    if (dep[u] < dep[v])
    {
        swap(u, v);
    }
    for (int i = MAXL - 1; ~i; i--)
    {
        if (dep[fa[i][u]] >= dep[v])
        {
            u = fa[i][u];
        }
    }
    if (u == v)
    {
        return u;
    }
    for (int i = MAXL - 1; ~i; i--)
    {
        if (fa[i][u] != fa[i][v])
        {
            u = fa[i][u];
            v = fa[i][v];
        }
    }
    return fa[0][u];
}

void solve()
{
    cin >> n >> q;
    for (int i = 0; i <= n; i++)
    {
        e[i].clear();
        res[i] = 1;
        buc[i].clear();
    }
    for (int i = 1; i < n; i++)
    {
        int u, v;
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    qs.resize(q);
    for (int &k : qs)
    {
        cin >> k;
    }

    dep[1] = -1;
    idx = md = 0;
    dfs(1, 1);

    for (int i = md; ~i; i--)
    {
        res[n] = res[n] * fac[buc[i].size()] % MOD;
        lc[i] = 0;
        for (int v : buc[i])
        {
            lc[i] = lca(lc[i], v);
        }
        // k >= (i - l) * 2
        res[(i - dep[lc[i]]) * 2 - 1] = 0;
        if (i == md)
        {
            continue;
        }
        int cnt = 0;
        int u = lc[i + 1];
        for (int j = MAXL - 1; ~j; j--)
        {
            if (dep[fa[j][u]] > dep[lc[i]])
            {
                u = fa[j][u];
            }
        }
        for (int v : buc[i])
        {
            if (dfn[u] <= dfn[v] && las[v] <= las[u])
            {
                cnt++;
            }
        }
        res[(i - dep[lc[i]]) * 2] = res[(i - dep[lc[i]]) * 2] * inf[buc[i].size()] % MOD * fac[buc[i].size() - 1] % MOD * cnt % MOD;
    }

    for (int i = n - 1; ~i; i--)
    {
        res[i] = res[i] * res[i + 1] % MOD;
    }

    for (int k : qs)
    {
        cout << res[k] << ' ';
    }
    cout << '\n';
}

int main()
{
    fac[0] = 1;
    for (int i = 1; i < MAXN; i++)
    {
        fac[i] = fac[i - 1] * i % MOD;
    }
    inf[MAXN - 1] = qpow(fac[MAXN - 1], MOD - 2);
    for (int i = MAXN - 1; i; i--)
    {
        inf[i - 1] = inf[i] * i % MOD;
    }
    int t;
    cin >> t;
    while (t--)
    {
        solve();
    }
    return 0;
}
```
