下文默认 $n,m,k,q$ 同阶。

对于每条边 $(u_i,v_i,l_i)$ 设其最早被破坏掉的时刻为 $t_i$，将每条边重新赋权为 $t_i$，询问即查询 $u$ 到 $v$ 路径上，边权最小值的最大值。这容易使用倍增或者 Kruskal 重构树求解。所以我们只需要对每条边求出 $t_i$。

考虑弱化问题，原图如果是一颗树，该怎么做？若我们要修改点 $u$ 的坐标，那么其影响的边要么是和儿子，要么是和父亲，对于连向父亲的边直接暴力 check 边是否还在，而对于连向儿子的边，若我们能维护在这一轮会删掉的边，那么暴力删除并给 $t_i$ 赋值，均摊下来就是对的。

这是不难维护的，我们对每个结点求一个 $[l_u,r_u]$，表示其父亲结点的 $z$ 轴坐标在这个范围内这条边不会断，求出来以后，全都挂到父节点的 set 上。由于父亲到儿子的边会断当且仅当 $z_{fa} <l_u$ 或者 $z_{fa}>r_u$，于是我们就能二分，以快速找到要删的边了。

故我们以 $O(n\log n)$ 的复杂度解决了弱化问题。然后回到原问题，我们发现能做弱化问题的关键是，每个结点的父亲只有一个，故考虑给这个无向图定向，每个点指向其若干个父亲，修改时暴力 check 父亲。复杂度与每个点出度有关，类似无向图求三元环，我们让度小的连向度大的，这样每个点出度均为 $O(\sqrt m)$ 级别，直接套用上述做法可以做到 $O(n\sqrt m\log n)$。已经可以通过了，但是题目保证图为平面图，所以我们还有更简单的做法。

由于图是平面图，所以至少有一个点度数不超过 $5$。不难想到，做类似拓扑排序的状物，每次找到度数最小的点，连向其邻接点，再删除这个点及其出边。平面图删除一个点及其出边后，显然还是平面图，故每个点的出度不超过 $5$。那么，我们再套用上述做法就能做到 $O(n\log n)$ 的优秀复杂度！轻松通过。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
#define int ll
const int N = 5e5 + 7;
const int inf = 1e18;
int n, m, k, du[N], f[N], sz[N], fa[N][20], dep[N], g[N][20];
struct node
{
    int x, y, z;
} a[N];
struct edge
{
    int u, v, l, w;
} e[N * 3];
vector<pair<int, int>> E[N];
struct qwq
{
    int val, u;
    inline bool operator<(const qwq &X) const
    {
        if (X.val != val)
            return X.val > val;
        return X.u < u;
    }
};
set<qwq> L[N], R[N], F[N], Q;
inline pair<int, int> calc(int u, int v, int l, int h)
{
    int p = l * l - (a[u].x - a[v].x) * (a[u].x - a[v].x) - (a[u].y - a[v].y) * (a[u].y - a[v].y);
    p = floor(sqrtl(p));
    return {a[v].z + h - p, a[v].z + h + p};
}
inline int Dis(int u, int v, int h)
{
    return (a[u].x - a[v].x) * (a[u].x - a[v].x) + (a[u].y - a[v].y) * (a[u].y - a[v].y) + (a[u].z - a[v].z - h) * (a[u].z - a[v].z - h);
}
inline bool cmp(edge a, edge b)
{
    return a.w > b.w;
}
inline int find(int x)
{
    return (f[x] == x ? x : f[x] = find(f[x]));
}
inline bool merge(int u, int v)
{
    u = find(u), v = find(v);
    if (u == v)
        return 0;
    if (sz[u] > sz[v])
        swap(u, v);
    f[u] = v;
    sz[v] += sz[u];
    sz[u] = 0;
    return 1;
}
inline void dfs(int u, int f)
{
    fa[u][0] = f;
    dep[u] = dep[f] + 1;
    for (int i = 1; i < 20; i++)
    {
        fa[u][i] = fa[fa[u][i - 1]][i - 1];
        g[u][i] = min(g[u][i - 1], g[fa[u][i - 1]][i - 1]);
    }
    for (auto [v, w] : E[u])
        if (v != f)
            g[v][0] = w, dfs(v, u);
}
inline int query(int u, int v)
{
    if (dep[u] < dep[v])
        swap(u, v);
    int res = inf;
    for (int i = 19; i >= 0; i--)
        if (dep[fa[u][i]] >= dep[v])
            res = min(res, g[u][i]), u = fa[u][i];
    if (u == v)
        return res;
    for (int i = 19; i >= 0; i--)
        if (fa[u][i] != fa[v][i])
            res = min({res, g[u][i], g[v][i]}), u = fa[u][i], v = fa[v][i];
    return min({res, g[u][0], g[v][0]});
}
inline void solve()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> a[i].x >> a[i].y, a[i].z = 0;
    for (int i = 1; i <= n; i++)
        f[i] = i, sz[i] = 1, E[i] = {}, L[i] = {}, R[i] = {}, du[i] = 0, F[i] = {};
    Q = {};
    cin >> m;
    for (int i = 1; i <= m; i++)
    {
        int u, v, l;
        cin >> u >> v >> l;
        e[i] = {u, v, l, inf};
        du[u]++, du[v]++;
        L[u].insert({v, i});
        L[v].insert({u, i});
    }
    for (int i = 1; i <= n; i++)
        Q.insert({du[i], i});
    while (!Q.empty())
    {
        int u = (*Q.begin()).u;
        Q.erase(Q.begin());
        auto it = L[u].begin();
        while (it != L[u].end())
        {
            int v = (*it).val, id = (*it).u;
            Q.erase({du[v], v});
            Q.insert({--du[v], v});
            L[v].erase({u, id});
            it = L[u].erase(it);
            F[u].insert({v, id});
        }
    }
    for (int i = 1; i <= n; i++)
        L[i] = {};
    for (int i = 1; i <= n; i++)
        for (auto [v, id] : F[i])
        {
            auto [l, r] = calc(v, i, e[id].l, 0);
            L[v].insert({l, id});
            R[v].insert({r, id});
        }
    cin >> k;
    for (int i = 1; i <= k; i++)
    {
        int u, h;
        cin >> u >> h;
        auto it = F[u].begin();
        while (it != F[u].end())
        {
            auto [v, id] = *it;
            auto [l, r] = calc(v, u, e[id].l, 0);
            L[v].erase({l, id});
            R[v].erase({r, id});
            if (Dis(v, u, h) <= e[id].l * e[id].l)
            {
                auto [l, r] = calc(v, u, e[id].l, h);
                L[v].insert({l, id});
                R[v].insert({r, id});
                it++;
            }
            else
            {
                e[id].w = i;
                it = F[u].erase(it);
            }
        }
        it = L[u].upper_bound({a[u].z + h, 0});
        while (it != L[u].end())
        {
            auto [x, id] = *it;
            int v;
            if (e[id].u == u)
                v = e[id].v;
            else
                v = e[id].u;
            e[id].w = i;
            auto [l, r] = calc(u, v, e[id].l, 0);
            R[u].erase({r, id});
            F[v].erase({u, id});
            it = L[u].erase(it);
        }
        auto itm = R[u].lower_bound({a[u].z + h, inf});
        it = R[u].begin();
        while (it != itm)
        {
            auto [x, id] = *it;
            int v;
            if (e[id].u == u)
                v = e[id].v;
            else
                v = e[id].u;
            e[id].w = i;
            auto [l, r] = calc(u, v, e[id].l, 0);
            L[u].erase({l, id});
            F[v].erase({u, id});
            it = R[u].erase(it);
        }
        a[u].z += h;
    }
    sort(e + 1, e + 1 + m, cmp);
    for (int i = 1; i <= m; i++)
        if (merge(e[i].u, e[i].v))
        {
            E[e[i].u].push_back({e[i].v, e[i].w});
            E[e[i].v].push_back({e[i].u, e[i].w});
        }
    for (int j = 0; j < 20; j++)
        g[1][j] = g[0][j] = inf;
    dfs(1, 0);
    cin >> k;
    while (k--)
    {
        int u, v;
        cin >> u >> v;
        int res = query(u, v);
        cout << (res >= inf ? -1 : res) << "\n";
    }
}
signed main()
{

    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int ToT;
    cin >> ToT;
    while (ToT--)
        solve();
}

```
:::
