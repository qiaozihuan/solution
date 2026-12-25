远看数据结构，近看换根 DP。

令 $1$ 为根节点，记 $f_u$ 为只删除以 $u$ 为根的子树的部分，保证删 $u$ 的方案数；$g_u$ 为删除含 $u$ 的子树，保证删 $u$ 的方案数，

那么套路地写出转移方程：

$$f_u = \prod (f_v + 1)$$

$$g_v = \left(\frac{g_u}{f_v + 1} + 1\right) \times f_v$$

但麻烦的是可能出现 $f_v + 1 = 998244353$ 的情况，这时考虑先暂时让 $g_u$ 表示只删除含 $u$ 以及其祖先的子树部分，那么有：

$$g_v = g_u \times \prod_{t \neq v} (f_v + 1) + 1$$

将中间的连乘拆成前缀积和后缀积之积即可，求算完 $g_v$ 再还原 $g_u$ 为原来意义即可，即 $g_u \leftarrow g_u \times f_u$。

那么查询 $x \to y$ 的答案就是：

$$g_{\operatorname*{LCA}(x, y)} + \sum_{u \in \operatorname*{PATH}(x, y) \setminus \{\operatorname*{LCA}(x, y)\}} f_u$$

对 $f$ 数组做树上差分即可。

```cpp
namespace LCL {
    constexpr int MAXN = 1e5 + 10, MAXV = MAXN << 2;
    int n, q, dep[MAXN], fa[MAXN][21], f[MAXN], g[MAXN];
    vi e[MAXN];
    constexpr int qpow(int a, int b) {
        int res = 1;
        for (; b; b >>= 1, mul(a, a)) ((b & 1) && mul(res, a));
        return res;
    }
    constexpr int inv(int x) { return qpow(x, P - 2); }
    void dfs1(int u) {
        f[u] = 1;
        for (int v : e[u]) dfs1(v), mul(f[u], f[v] + 1);
    }
    void dfs2(int u) {
        for (int s = 1; int v : e[u]) g[v] = s, mul(s, f[v] + 1);
        for (int s = 1; int v : e[u] | views::reverse) mul(g[v], s), mul(g[v], g[u]), add(g[v], 1), mul(s, f[v] + 1);
        mul(g[u], f[u]);
        for (int v : e[u]) dfs2(v);
    }
    void dfs3(int u) {
        rep(i, 1, 20) fa[u][i] = fa[fa[u][i - 1]][i - 1];
        for (int v : e[u]) dep[v] = dep[u] + 1, add(f[v], f[u]), fa[v][0] = u, dfs3(v);
    }
    int lca(int x, int y) {
        if (dep[x] < dep[y]) swap(x, y);
        per(i, 20, 0) if (dep[fa[x][i]] >= dep[y]) x = fa[x][i];
        if (x == y) return x;
        per(i, 20, 0) if (fa[x][i] ^ fa[y][i]) x = fa[x][i], y = fa[y][i];
        return fa[x][0];
    }
    int ask(int x, int y) {
        int z = lca(x, y);
        return cmod(f[x] + f[y] - f[z] * 2 + g[z]);
    }
    void main() {
        cin >> n >> q;
        rep(i, 1, n) e[i].clear();
        rep(i, 2, n, p) cin >> p, e[p].eb(i);
        dfs1(1), g[1] = 1, dfs2(1), dep[1] = 1, dfs3(1);
        rep(i, 1, q, x, y) cin >> x >> y, cout << ask(x, y) << endl;
    }
} // namespace LCL
```
