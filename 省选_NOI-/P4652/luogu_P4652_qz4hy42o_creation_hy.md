水题，显然一个环内任意两点都有至少两条路径，所有边方向都不定，于是可以缩点，然后就变成树上问题了。

发现方向是给定的，于是 $x\to lca$ 的边只能向上，$lca\to y$ 的边只能向下。变成维护路径修改，甚至不用树剖，直接树上差分就行了，开两个数组分别记向上和向下的修改的差分值。

注意是无向图，要用割边。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5 + 5;
int n, m, q, head[N], to[N], nxt[N], val[N], etot;
int dfn[N], low[N], cnt, cut[N], id[N], sz[N], tot;
char ans[N];
inline void link(int u, int v, int w)
{
    to[etot] = v;
    val[etot] = w;
    nxt[etot] = head[u];
    head[u] = etot++;
}
inline void tarjan(int x, int fa)
{
    dfn[x] = low[x] = ++cnt;
    for (int i = head[x]; ~i; i = nxt[i])
        if (!dfn[to[i]])
        {
            tarjan(to[i], x);
            low[x] = min(low[x], low[to[i]]);
            if (low[to[i]] > dfn[x])
                cut[i] = cut[i ^ 1] = 1;
        }
        else if (to[i] != fa)
            low[x] = min(low[x], dfn[to[i]]);
}
inline void dye(int x, int k)
{
    id[x] = k;
    for (int i = head[x]; ~i; i = nxt[i])
        if (!cut[i] && !id[to[i]])
            dye(to[i], k);
}
struct Tree
{
    int head[N], to[N], nxt[N], val[N], etot;
    int g[N][20], dep[N], s1[N], s2[N];
    inline Tree() { memset(head, -1, sizeof(head)); }
    inline void link(int u, int v, int w)
    {
        to[etot] = v;
        val[etot] = w;
        nxt[etot] = head[u];
        head[u] = etot++;
    }
    inline void dfs(int x, int fa)
    {
        dep[x] = dep[g[x][0] = fa] + 1;
        for (int i = 1; i <= 18; i++)
            g[x][i] = g[g[x][i - 1]][i - 1];
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa)
                dfs(to[i], x);
    }
    inline int LCA(int x, int y)
    {
        if (dep[x] < dep[y])
            swap(x, y);
        for (int i = 18; ~i; i--)
            if (dep[g[x][i]] >= dep[y])
                x = g[x][i];
        if (x == y)
            return x;
        for (int i = 18; ~i; i--)
            if (g[x][i] != g[y][i])
                x = g[x][i], y = g[y][i];
        return g[x][0];
    }
    inline void solve(int x, int fa)
    {
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] != fa)
                solve(to[i], x), s1[x] += s1[to[i]], s2[x] += s2[to[i]];
        for (int i = head[x]; ~i; i = nxt[i])
            if (to[i] == fa)
                ans[(val[i] - 1) % m + 1] = s1[x] && val[i] <= m || s2[x] && val[i] > m ? 'R' : (!s1[x] && !s2[x] ? 'B' : 'L');
    }
} G;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    memset(head, -1, sizeof(head));
    cin >> n >> m;
    for (int i = 1, u, v; i <= m; i++)
        cin >> u >> v, link(u, v, i), link(v, u, i + m);
    for (int i = 1; i <= n; i++)
        if (!dfn[i])
            tarjan(i, 0);
    for (int i = 1; i <= n; i++)
        if (!id[i])
            dye(i, ++tot);
    for (int x = 1; x <= n; x++)
        for (int i = head[x]; ~i; i = nxt[i])
            if (id[x] != id[to[i]])
                G.link(id[x], id[to[i]], val[i]);
            else
                ans[(val[i] - 1) % m + 1] = 'B';
    for (int i = 1; i <= tot; i++)
        if (!G.g[i][0])
            G.dfs(i, 0);
    cin >> q;
    while (q--)
    {
        int x, y;
        cin >> x >> y, x = id[x], y = id[y];
        int lca = G.LCA(x, y);
        G.s1[x]++, G.s2[y]++, G.s1[lca]--, G.s2[lca]--;
    }
    for (int i = 1; i <= tot; i++)
        if (!G.g[i][0])
            G.solve(i, 0);
    for (int i = 1; i <= m; i++)
        cout << ans[i];
    cout << '\n';
    return 0;
}
```
