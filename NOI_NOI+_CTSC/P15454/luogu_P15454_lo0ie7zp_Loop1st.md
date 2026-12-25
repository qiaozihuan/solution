首先由于 $fa_u$ 的亮度一定 $\ge u$，所以 $u$ 只需要考虑照亮 $u$ 子树外的点即可。那么考虑 $dp_{u, i, j}$ 表示考虑 $u$ 的子树，$u$ 的亮度为 $i$，子树内最小的没有被照亮的点到 $u$ 的距离为 $j$ 的答案，$j = 0$ 表示全部覆盖，那么转移考虑合并，$dp_{u, i + j, k} \gets dp_{u, i, a} + dp_{v, j, b}, a, b \le k$。$a, b$ 考虑记前缀 $\min$ 即可，然后整体令 $dp_{u, i, j} \gets dp_{u, i, j - 1}$，最后考虑转移 $dp_{u, i, 0}$，这个只要考虑最后剩下的最小距离为 $i$，亮度为 $j$ 的的情况，把需要的亮度补上即可，时间复杂度 $\mathcal{O}(n^3)$。
```cpp
namespace Loop1st {
int n, sz[N], a[N];
ll tmp[N][N];
vector<int>e[N];
vector<vector<ll>> dfs(int u) {
    vector<vector<ll>>dp(sz[u] + 1, vector<ll>(sz[u] + 1, inf));
    sz[u] = 1;
    dp[0][0] = 0;
    for (int v : e[u]) {
        const vector<vector<ll>> &g = dfs(v);
        for (int i = 0; i <= sz[u]; i++) {
            for (int j = 0; j <= sz[v]; j++) {
                ll mn1 = inf, mn2 = inf;
                for (int k = 0; k <= sz[u] + sz[v]; k++) {
                    if (k <= sz[u]) mn1 = min(mn1, dp[i][k]);
                    if (k <= sz[v]) mn2 = min(mn2, g[j][k]);
                    tmp[i + j][k] = min(tmp[i + j][k], mn1 + mn2);
                }
            }
        }
        sz[u] += sz[v];
        for (int i = 0; i <= sz[u]; i++) for (int j = 0; j <= sz[u]; j++) dp[i][j] = tmp[i][j], tmp[i][j] = inf;
    }
    for (int i = 0; i <= sz[u]; i++) { 
        for (int j = sz[u]; j; j--) dp[i][j] = dp[i][j - 1];
        dp[i][0] = inf;
    }
    for (int i = 0; i <= sz[u]; i++) for (int j = 0; j <= sz[u]; j++) dp[i][0] = min(dp[i][0], dp[j][i] + (ll)max(0, i - j) * a[u]);
    return dp;
}
void Main(int tc) {
    memset(tmp, 0x3f, sizeof tmp);
    cin >> n;
    for (int i = 2, fa; i <= n; i++) {
        cin >> fa;
        e[fa].push_back(i);
    }
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int u = n; u; u--) {
        sz[u] = 1;
        for (int v : e[u]) sz[u] += sz[v], a[u] = min(a[u], a[v]);
    }
    const vector<vector<ll>>dp = dfs(1);
    ll ans = inf;
    for (int i = 0; i <= n; i++) ans = min(ans, dp[i][0]);
    cout << ans << '\n';
}

}
```
