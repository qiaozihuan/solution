> 构造 $n$ 个点的完全图，其中 $m$ 条特殊边的边权给定，剩余边 $(i,j)$ 的权值为 $|i-j|$。求最小生成树边权和。
>
> 多测，$n \le 10^9$，$m \le 10^5$，$\sum m \le 5 \times 10^5$，8 秒，1024 MB。

将特殊边的端点记为特殊点。在数轴上考虑问题，对于两个相邻的特殊点 $x,y$，容易发现 $(x,y)$ 内的点一定连成一条链。

我们将 $(x,y)$ 缩成一个点，并将答案加上链的权值和。这样图就只有 $2m$ 个顶点了。

考虑 Boruvka。对于点 $u$，从 $u$ 向外的最小边必然为以下三者之一：

- 从 $u$ 出发的特殊边。
- 在 $u$ 左侧最近的异块点 $v$ 连边 $(u,v)$，满足 $u\to v$ 无特殊边。
- 在 $u$ 右侧最近的异块点 $v$ 连边 $(u,v)$，满足 $u \to v$ 无特殊边。

特殊边容易处理。后两种情形是对称的，这里只说明左侧点如何处理。

我们在 Boruvka 的每轮中，维护 $f_u$ 表示 $u$ 左侧最近的异块点 $v$。查询时从 $v \gets f_v$ 开始，若 $u \to v$ 有特殊边则令 $v \gets v-1$，若 $u,v$ 同块则令 $v \gets f_v$，直到 $v$ 合法。

考虑特殊边只有 $m$ 条边，故 $v \gets v-1$ 操作总共 $m$ 次，均摊下来每轮复杂度线性。总复杂度 $O(m \log m)$。

:::::info[代码]

```cpp line-numbers
const int N = 4e5 + 5, inf = 2e9;
int n, m, k, a[N], fa[N], lo[N], hi[N], f[N], g[N], pos[N];
int find(int x) {return x == fa[x] ? x : fa[x] = find(fa[x]);}
vector<pair<int, int>> e[N];
set<pair<int, int>> S;
vector<tuple<int, int, int>> vec;
umap<int, int> mp;
using info = pair<int, int>;  // (w, id)
info out[N];

void _main() {
    S.clear(), vec.clear(), mp.clear();
    for (int i = 1; i <= k; i++) e[i].clear();
    cin >> n >> m; 
    a[1] = 1, a[2] = n, n = 2, k = 0;
    for (int i = 1, u, v, w; i <= m; i++) {
        cin >> u >> v >> w;
        vec.emplace_back(u, v, w);
        a[++n] = u, a[++n] = v;
    }
    i64 res = 0; 
    sort(a + 1, a + n + 1), n = unique(a + 1, a + n + 1) - a - 1;
    mp[a[1]] = ++k, lo[k] = hi[k] = a[1];
    for (int i = 2; i <= n; i++) {
        int x = a[i - 1], y = a[i];
        if (y - x > 1) res += y - x - 2, k++, lo[k] = x + 1, hi[k] = y - 1;
        mp[a[i]] = ++k, lo[k] = hi[k] = a[i];
    }
    for (auto [u, v, w] : vec) {
        u = mp[u], v = mp[v];
        e[u].emplace_back(v, w), e[v].emplace_back(u, w);
        S.emplace(u, v), S.emplace(v, u);
    }
    iota(fa + 1, fa + k + 1, 1);
    for (int cnt = 0; cnt < k-1; ) {
        fill(f + 1, f + k + 1, 0), fill(g + 1, g + k + 1, k+1), fill(out + 1, out + k + 1, info{inf, -1});
        for (int i = 2; i <= k; i++) {
            if (find(i) == find(i - 1)) f[i] = f[i - 1];
            else f[i] = i - 1;
        }
        for (int i = k - 1; i >= 1; i--) {
            if (find(i) == find(i + 1)) g[i] = g[i + 1];
            else g[i] = i + 1;
        }
        for (int u = 1; u <= k; u++) 
            for (auto [v, w] : e[u]) 
                if (find(u) != find(v)) chkmin(out[find(u)], info{w, v});
        for (int u = 1; u <= k; u++) {
            int v = f[u];
            while (v >= 1) {
                if (!S.count(make_pair(u, v))) break;
                if (--v >= 1 && find(u) == find(v)) v = f[v];
            } 
            if (v >= 1) chkmin(out[find(u)], info{lo[u] - hi[v], v});
        }
        for (int u = 1; u <= k; u++) {
            int v = g[u];
            while (v <= k) {
                if (!S.count(make_pair(u, v))) break;
                if (++v <= k && find(u) == find(v)) v = g[v];
            } 
            if (v <= k) chkmin(out[find(u)], info{lo[v] - hi[u], v});
        }
        for (int u = 1; u <= k; u++) {
            if (u != find(u) || out[u].se == -1) continue;
            int fu = u, fv = find(out[u].se);
            if (fu != fv) fa[fv] = fu, cnt++, res += out[u].fi;
        }
    }
    cout << res << '\n';
}
```

:::::
