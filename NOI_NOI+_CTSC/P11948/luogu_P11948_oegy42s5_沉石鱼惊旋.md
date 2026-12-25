# 题意

给定 $n$ 个点 $m$ 条边的无向图，对每个点标号 $a_i$，使得对于任意路径（不经过重边，可以经过重点）上点的标号单调不降或者单调不增。

最大化 $u\lt v$ 且 $a_u\neq a_v$ 的 $(u,v)$ 个数。

$2\leq n\leq 10^6$，$1\leq m\leq 2\times 10^6$。

保证没有自环，可以有重边，图联通。

# 做法

考虑一个边双，里面的 $a_i$ 必须相等。

先缩边双，把图变成树。考虑树上的做法。

最大化不同可以看成最小化相同。先不要求 $u\lt v$，设有 $k$ 对 $a_u=a_v$，则 $ans=\frac{n^2-k}{2}$。

显然图里一定是有恰好一条严格递增的路线。证明考虑如果有两条，那么一定会有不符合单调不降或者单调不增的路径，或者都符合条件但是可以调整法调整成恰好一条。稍微画两个图就容易看出来了。

那么我们不妨枚举这条路径。要求路径上的点标号颜色递增，按颜色区分出若干个连通块。不在路径上的点找到一个可达的在路径上的点，要求这两个点颜色一样。那么分成连通块之后答案就是 $k=\sum\limits_{u=1}^c (sz_u)^2$ 其中 $c$ 表示连通块个数，$sz_u$ 表示第 $u$ 个的连通块的大小。

这样直接算是 $\mathcal O(n^3)$ 的。

考虑这条路径端点一定要取到叶子节点。原因显然，多扩展一点可以分出更多连通块，而我们有 $x^2+y^2\leq (x+y)^2$，分出更多连通块肯定是不劣的。

取到叶子节点我们可以考虑 DP。在两个叶子的 LCA 处统计答案。设 $f_u$ 表示 $u$ 子树内有一个叶子到 $u$ 的路径分割出连通块总贡献为 $f_u$。$\operatorname{son}(u)$ 表示 $u$ 的儿子集合。$f$ 的转移有 $f_u\gets \min\{sz_u^2,\min\limits_{v\in \operatorname{son}(u)}\{f_v+(sz_u-sz_v)^2\}\}$。

在 LCA 点 $u$ 处统计答案有 $ans\gets \min\{ans,\min\limits_{v_1,v_2\in \operatorname{son}(u),v_1\neq v_2}\{f_{v_1}+f_{v_2}+(n-sz_{v_1}-sz_{v_2})^2\}\}$。

直接转移是 $\mathcal O(n^2)$ 的。

瓶颈在统计答案。我们展开 $f_{v_1}+f_{v_2}+(n-sz_{v_1}-sz_{v_2})^2$ 得到 $f_{v_1}+f_{v_2}+n^2-2n\times sz_{v_1} - 2n \times sz_{v2}+sz_{v1}^2+sz_{v_2}^2+2sz_{v_1}sz_{v_2}$。设 $F(v)=f_v+2n\times sz_v+sz_v^2$，即抽离出只含有 $v$ 的式子则有 $F(v_1)+F(v_2)+2sz_{v_1}sz_{v_2}+n^2$。

发现这个 $n^2$ 是固定贡献，$2sz_{v_1}sz_{v_2}$ 的贡献不是很好搞。

我们发挥人类智慧。先对 $F(v)$ 从小到大排序，取前 $w$ 个 $v$ 出来 $\mathcal O(w^2)$ 统计答案。取 $w=30$ 足以通过此题。实际上取 $w=2$ 都过了蚌埠住了。但是 $w=2$ 随便拍一下就挂了。$w=3$ 我就已经拍不出来了，$w=30$ 对完了！！1

故复杂度为 $\mathcal O(n\log n+nw^2)$。

# 代码

<https://qoj.ac/submission/950412>

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
ll max_diversity(int N, int M, vector<int> U, vector<int> V);

template <typename T>
void chkmn(T &x, T y) { x = min(x, y); }
template <typename T>
void chkmx(T &x, T y) { x = max(x, y); }
int n, m;
vector<array<int, 2>> a[1000020];
int dfn[1000020];
int low[1000020];
int pre[1000020];
vector<int> scc[1000020];
int id[1000020];
vector<int> g[1000020];
ll ans;
ll f[1000020];
ll sz[1000020];
int stk[1000020], top;
int cnt;
int times;
void tarjan(int u, int fa)
{
    dfn[u] = low[u] = ++times;
    stk[++top] = u;
    for (auto [v, id] : a[u])
    {
        if (id == (fa ^ 1))
            continue;
        if (!dfn[v])
            tarjan(v, id), chkmn(low[u], low[v]);
        else
            chkmn(low[u], dfn[v]);
    }
    if (low[u] == dfn[u])
    {
        cnt++;
        while (top)
        {
            int v = stk[top--];
            scc[cnt].push_back(v);
            id[v] = cnt;
            if (u == v)
                break;
        }
    }
}
void dfs(int u, int p)
{
    sz[u] = scc[u].size();
    for (int v : g[u])
    {
        if (v == p)
            continue;
        dfs(v, u);
        sz[u] += sz[v];
    }
    f[u] = sz[u] * sz[u];
    for (int v : g[u])
    {
        if (v == p)
            continue;
        chkmn(f[u], f[v] + (sz[u] - sz[v]) * (sz[u] - sz[v]));
    }
    auto func = [&]()
    {
        for (int i = 0; i < min((int)g[u].size(), 30); i++)
        {
            int v1 = g[u][i];
            if (v1 == p)
                continue;
            for (int j = i + 1; j < min((int)g[u].size(), 30); j++)
            {
                int v2 = g[u][j];
                if (v2 == p)
                    continue;
                chkmn(ans, f[v1] + f[v2] + 1LL * n * n - 2 * sz[v1] * n - 2 * sz[v2] * n + sz[v1] * sz[v1] + sz[v2] * sz[v2] + 2 * sz[v1] * sz[v2]);
            }
        }
    };
    sort(g[u].begin(), g[u].end(), [&](int v1, int v2)
         { return f[v1] - 2 * sz[v1] * n + sz[v1] * sz[v1] < f[v2] - 2 * sz[v2] * n + sz[v2] * sz[v2]; });
    func();
}
ll clear(ll s)
{
    for (int i = 0; i <= n + 5; i++)
    {
        a[i].clear();
        dfn[i] = low[i] = pre[i] = 0;
        scc[i].clear();
        id[i] = 0;
        g[i].clear();
        f[i] = sz[i] = 0;
    }
    n = m = ans = top = cnt = times = 0;
    return s;
}
ll max_diversity(int N, int M, vector<int> U, vector<int> V)
{
    n = N, m = M;
    for (int i = 1; i <= m; i++)
    {
        auto [u, v] = tie(U[i - 1], V[i - 1]);
        u++, v++;
        a[u].push_back({v, i << 1});
        a[v].push_back({u, i << 1 | 1});
    }
    for (int i = 1; i <= n; i++)
    {
        if (!dfn[i])
            tarjan(i, 0);
    }
    for (int i = 1; i <= n; i++)
    {
        for (auto [j, _] : a[i])
        {
            if (id[i] ^ id[j])
                g[id[i]].emplace_back(id[j]);
        }
    }
    for (int i = 1; i <= cnt; i++)
    {
        sort(g[i].begin(), g[i].end());
        g[i].erase(unique(g[i].begin(), g[i].end()), g[i].end());
    }
    if (cnt == 1)
        return clear(0);
    if (cnt == 2)
        return clear(1LL * scc[1].size() * scc[2].size());
    int rt = 0;
    for (int i = 1; i <= cnt; i++)
    {
        if (g[i].size() > 1)
            rt = i;
    }
    ans = 1LL * n * n;
    dfs(rt, 0);
    return clear(1LL * n * n - ans >> 1);
}
```
