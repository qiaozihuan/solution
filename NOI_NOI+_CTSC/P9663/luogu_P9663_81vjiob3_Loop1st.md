直接求是困难的，考虑把 $p$ 看成树上拓扑序，那么拓扑序相邻的两个节点的编号之差的和就是答案，我们考虑枚举 $u, v$，求出 $u, v$ 的拓扑序满足 $p_v = p_u + 1$ 的方案数，那么乘上 $|u - v|$ 就是 $u, v$ 的贡献了。

我们先考虑树上拓扑序计数的公式，有两种，分别是
$$f_u = \dbinom{sz_u - 1}{sz_{v_1}, sz_{v_2}, \dots, sz_{v_k}} \prod\limits_{i=1}^k \dfrac{f_v}{sz_{v_k}!}$$
结果为 $f_1$。
和
$$\dfrac{n!}{\prod sz_u}$$

利用这两个公式中的一个，可以得到两种思路。
利用第一个公式是 [这篇题解](https://www.luogu.com.cn/article/6wliyqd4) 中的做法，记 $\text{reduce}(u, S)$ 来快速计算子树内少 $S$ 中所有儿子的拓扑序数，然后进行一些转移，思路与下面的做法大致相同，这里不再赘述。
利用第二个公式的做法如下：
首先有一个显然的性质：对于拓扑序相邻且 $u$ 在 $v$ 之前的点对 $(u, v)$，若 $u$ 是 $v$ 的祖先，则 $u$ 一定是 $v$ 的父亲。
我们考虑，若是确定了 $u, v$ 的拓扑序相邻，那么其实可以 **把 $u, v$ 在拓扑序上当做一个点来看，那么就变成了求剩下点的拓扑序个数**。具体地，记 $p = \text{lca}(u, v)$，我们把 $u$ 到 $p$，$v$ 到 $p$ 的两条链并成一个新的链，下面挂上 $x, y$ 的子树，新树的拓扑序数就是答案。因为我们对于每一种这两条链的交错访问方式，都和一种归并后树上的拓扑序对应（$x, y$ 被当成了一个点）。

当 $u$ 是 $v$ 的父亲时，对于 $u$ 到 $r$ 这条链上的点，$sz$ 都会 $-1$，而 $v$ 的 $\dfrac{1}{sz_v}$ 会被忽略，可以简单计算得到。当 $u$ 不是 $v$ 的祖先时，链的部分我们用 DP 来计算，$dp_{x, y}$ 表示把 $x, y$ 分别到 $\text{lca}(x, y)$ 的链按拓扑序排列的方案数，那么有 $dp_{fa_x, y} \times \dfrac{sz_{fa_x}}{sz_{fa_x} + sz_y - 1} \rightarrow dp_{x, y}, dp_{x, fa_y} \times \dfrac{sz_{fa_y}}{sz_{fa_y} + sz_x - 1} \rightarrow dp_{x, y}$，分别表示把 $fa_x$ 和 $fa_y$ 挂到链底。
最后乘上 $x, y$ 合并的贡献 $\dfrac{sz_xsz_y}{sz_x + sz_y - 1}$ 即可。
```cpp
namespace Loop1st {
int n, rt, sz[N], st[13][N], idx, dfn[N], fa[N], dep[N];
int val[N], dp[N][N], inv[N], res = 1;
vector<int>e[N];
vector<pii>turn[N << 1];
int get(int u, int v) { return dfn[u] < dfn[v] ? u : v; }
int lca(int u, int v) {
    if (u == v) return u;
    u = dfn[u]; v = dfn[v];
    if (u > v) swap(u, v);
    int d = __lg(v - u++);
    return get(st[d][u], st[d][v - (1 << d) + 1]);
}
void dfs1(int u) {
    sz[u] = 1;
    dfn[u] = ++idx; st[0][idx] = fa[u];
    for (int v : e[u]) if (v != fa[u]) {
        dep[v] = dep[u] + 1;
        fa[v] = u;
        dfs1(v);
        sz[u] += sz[v];
    }
}
void dfs2(int u) {
    if (u == rt) val[u] = (ll)sz[u] * inv[sz[u] - 1] % mod;
    else val[u] = (ll)val[fa[u]] * sz[u] % mod * inv[sz[u] - 1] % mod;
    for (int v : e[u]) if (v != fa[u]) dfs2(v); 
}
template<typename T1, typename T2>
void add(T1 &x, T2 y) { x += y; if (x >= mod) x -= mod; }
void Main(int tc) {
    cin >> n >> rt;
    inv[1] = 1;
    for (int i = 2; i <= n; i++) inv[i] = (ll)inv[mod % i] * (mod - mod / i) % mod;
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    dfs1(rt);
    dfs2(rt);
    for (int d = 1; d < 13; d++) for (int u = 1; u <= n - (1 << d) + 1; u++) st[d][u] = get(st[d - 1][u], st[d - 1][u + (1 << d - 1)]);
    for (int i = 2; i <= n - 1; i++) res = (ll)res * i % mod;
    for (int i = 1; i <= n; i++) res = (ll)res * inv[sz[i]] % mod; // 这里多乘一个 sz[rt] 是为了方便计算
    ull ans = 0;
    for (int u = 1; u <= n; u++) {
        for (int v : e[u]) if (v != fa[u]) {
            add(ans, (ll)res * val[u] % mod * sz[v] % mod * abs(u - v) % mod);
        }
    }
    for (int i = 1; i <= n; i++) for (int j = 1; j <= n; j++) dp[i][j] = (fa[i] == fa[j]);
    for (int u = 1; u <= n; u++) {
        for (int v = 1; v <= n; v++) if (u != v) {
            if ((dfn[u] <= dfn[v] && dfn[v] < dfn[u] + sz[u]) || (dfn[v] <= dfn[u] && dfn[u] < dfn[v] + sz[v])) continue;
            if (dp[u][v] && u < v) {
                ull fac = (ll)res * val[fa[u]] % mod * sz[u] % mod * sz[v] % mod * inv[sz[u] + sz[v] - 1] % mod;
                add(ans, (ll)fac * (v - u) * 2 % mod);
            } else if (!dp[u][v]) turn[dep[u] + dep[v]].push_back({u, v});
        }
    }
    for (int d = 1; d <= (n << 1); d++) {
        for (auto [u, v] : turn[d]) {
            int x = fa[u], y = fa[v];
            add(dp[u][v], (ll)dp[x][v] * sz[x] % mod * inv[sz[x] + sz[v] - 1] % mod);
            add(dp[u][v], (ll)dp[u][y] * sz[y] % mod * inv[sz[u] + sz[y] - 1] % mod);
            if (u > v) continue;
            ull fac = (ll)res * val[lca(u, v)] % mod * sz[u] % mod * sz[v] % mod * inv[sz[u] + sz[v] - 1] % mod * dp[u][v] % mod;
            add(ans, (ll)fac * (v - u) * 2 % mod);
        }
    }
    cout << ans << '\n';
}

}
```
