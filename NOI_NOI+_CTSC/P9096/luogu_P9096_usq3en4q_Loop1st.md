数据随机肯定是要考虑一些暴力。

首先暴力的 DP 容易做到 $\mathcal{O}(n^2V^2)$，$V$ 为值域：考虑 $f_{u, i, j}$ 表示 $u$ 子树中 $u$ 的子树中断了 $i$ 条边，$u$ 所在连通块的点权和为 $j$ 的答案。转移：
$$f_{u, i, j} + f_{v, k, l} + 2jl \rightarrow f'_{u, i + k, j + l}$$
$$f_{u, i, j} + f_{v, k, l} \rightarrow f'_{u, i + k + 1, j}$$
显然是过不了的，但是 DP 数组中有冗余的地方，比如 $j_1 < j_2$ 且 $f_{u, i, j_1} \le f_{u, i, j_2}$ 时显然 $j_2$ 不优，那么有用的其实是那些前缀最小值的 $j$，由于数据随机，前缀最小值的期望个数很小，如果 DP 数组也是均匀随机的话，就是 $\mathcal{O}(\log V)$ 的，我们找到所有前缀最小值来转移即可，时间复杂度可能是 $\mathcal{O}(n^2 \log^2 V)$，实际速度非常快。
```cpp
namespace Loop1st {
int n, sz[N];
ll a[N];
vector<int>e[N];
vector<pair<ll, ll>>dp[N][N], tmp[N];
void dfs(int u, int fa) {
    sz[u] = 1;
    for (int i = 0; i <= n; i++) dp[u][i].clear();
    dp[u][0].push_back({a[u], a[u] * a[u]});
    for (int v : e[u]) if (v != fa) {
        dfs(v, u);
        for (int i = 0; i <= sz[u]; i++) {
            for (int j = 0; j <= sz[v]; j++) {
                for (auto [x, y] : dp[u][i]) {
                    for (auto [p, q] : dp[v][j]) {
                        tmp[i + j].push_back({p + x, q + y + p * x * 2});
                        tmp[i + j + 1].push_back({x, q + y});
                    }
                }
            }
        }
        sz[u] += sz[v];
        for (int i = 0; i <= sz[u]; i++) {
            dp[u][i].clear();
            sort(tmp[i].begin(), tmp[i].end());
            ll mn = 1ll << 60;
            for (auto [x, y] : tmp[i]) if (y < mn) mn = y, dp[u][i].push_back({x, y});
            tmp[i].clear();
        }
    }
}
void Main(int tc) {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i], e[i].clear();
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    dfs(1, 0);
    for (int k = 1; k <= n; k++) {
        ll res = 1ll << 60;
        for (auto [x, y] : dp[1][k - 1]) res = min(res, y);
        cout << res << " \n"[k == n];
    }
}

}
```
