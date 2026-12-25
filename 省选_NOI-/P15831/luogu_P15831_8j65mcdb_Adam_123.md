> ## 题意
> 给定一棵 $n$ 个点的树以及 $m$ 条路径，每条路径对应了一个权值，要求选出若干条路径使得：
> - 每个点至多被一条选中的路径包含
> 
> 求出选出的路径的权值和的最大值。

一种不需要树链剖分的做法。

考虑设 $dp_u$ 表示以 $u$ 为根的子树中选出若干路径权值和的最大值，并且要求所有选中的路径都完全包含于该子树中。

### 情况一：不存在一个选中的路径包含点 $u$

此时子树之间互不影响，有转移 $dp_u\leftarrow \sum\limits_{v\in\text{son}_u}dp_v$。

### 情况二：存在一个选中的路径包含点 $u$

不妨设其为 $x$ 到 $y$ 的路径。

此时我们将 $x$ 到 $y$ 路径上的所有点和与之相连的边删除，子树内剩下的点构成若干个连通块。我们可以发现，此处的每一个连通块都是树上的一个子树。

记这些子树的根节点构成的集合为 $S$，该路径权值为 $w$，则有转移 $dp_u\leftarrow w+\sum\limits_{v\in S}dp_v$。因此我们要考虑的就是如何快速计算 $S$ 中所有点的 dp 值之和。

方便起见，我们设 $sum_i=\sum\limits_{j\in \text{son}_i}dp_j$，$\text{path}(i,j)$ 表示 $i$ 到 $j$ 路径上所有点构成的集合。

简单画一下，根据 $x$ 和 $y$ 是否是祖先和后代的关系分类后可以发现以下规律：
$$
    \sum_{v\in S}dp_v=\sum_{v\in \text{path}(x,y)}sum_v-\sum_{v\in \text{path}(x,y)\backslash\{x\}}dp_v
$$
因此显然可以树剖做，但也可以用维护单点加区间和的树状数组实现。
:::info[如何用树状数组维护]
我们其实就是需要维护树上每个点的一个权值 $w_x$，要求单点修改以及查询一个点到根的链的权值和。

考虑不再维护一个点的点权，而是直接维护答案，即直接维护 $s_x=\sum\limits_{i\in\text{path}(1,x)}w_i$。那么查询就可以直接查单点，而修改就变为了子树内的每个点的 $s$ 值增加一个固定值。

因此求出 dfs 序，并将 $s_x$ 记在下标为 $dfn_x$ 的位置上，由于子树内 dfs 序构成连续区间，问题就可以转化为维护区间加单点查询。差分一下就变成了普通的单点加区间和的树状数组。
:::

由于从 $x$ 到 $y$ 的路径一定完全包含于以 $u$ 为根的字树内，一定满足 $u=\text{lca}(x,y)$。而对于一条路径，其两端点的 lca 唯一，因此我们可以直接枚举此时包含点 $u$ 的路径，每一条路径只会被枚举一次。

时间复杂度 $O((n+m)\log n)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 1e5 + 5, logN = 20;
int n, m, idx, dfn[N], sz[N], dep[N], fa[N][logN], t[N], dp[N];
vector <int> e[N];
struct path { int u, v, w; };
vector <path> q[N];
void modify(int x, int add) {
    for (; x <= n; x += x & (-x)) t[x] += add;
}
int query(int x) {
    int res = 0;
    for (; x; x -= x & (-x)) res += t[x];
    return res;
}
void modify2(int x, int add) {
    modify(dfn[x], add), modify(dfn[x] + sz[x], -add);
}
void dfs(int x, int nfa) {
    dep[x] = dep[nfa] + 1, fa[x][0] = nfa,
    dfn[x] = ++idx, sz[x] = 1;
    for (int i = 1; i < logN; i++)
        fa[x][i] = fa[fa[x][i - 1]][i - 1];
    for (int i = 0; i < e[x].size(); i++) if (e[
    x][i] != nfa) dfs(e[x][i], x), sz[x] += sz[e[x][i]];
}
int lca(int x, int y) {
    if (dep[x] < dep[y]) swap(x, y);
    for (int i = logN - 1; i >= 0; i--)
        if (dep[fa[x][i]] >= dep[y]) x = fa[x][i];
    if (x == y) return x;
    for (int i = logN - 1; i >= 0; i--)
        if (fa[x][i] != fa[y][i]) x = fa[x][i], y = fa[y][i];
    return fa[x][0];
}
void solve(int x, int nfa) {
    int sum = 0;
    for (int i = 0; i < e[x].size(); i++)
        if (e[x][i] != nfa)
            solve(e[x][i], x), sum += dp[e[x][i]];
    modify2(x, sum), dp[x] = sum;
    for (int i = 0; i < q[x].size(); i++) {
        int cur = query(dfn[q[x][i].u]) +
        query(dfn[q[x][i].v]) - query(dfn[x]);
        dp[x] = max(dp[x], cur + q[x][i].w);
    }
    modify2(x, -dp[x]);
}
signed main() {
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for (int i = 1; i < n; i++) {
        int u, v; cin >> u >> v;
        e[u].push_back(v), e[v].push_back(u);
    }
    cin >> m, dfs(1, 0);
    for (int i = 1; i <= m; i++) {
        int u, v, w; cin >> u >> v >> w;
        q[lca(u, v)].push_back({u, v, w});
    }
    solve(1, 0), cout << dp[1];
    return 0;
}
```
:::
