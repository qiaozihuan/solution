考虑枚举一个阈值 $x$，将边权 $\le x$ 的边权改为 $0$，那么可以用经过了 $k$ 条非 $0$ 边的路径更新答案，做到 $\mathcal{O}(m^2k \log m)$。然后考虑优化，我们假设经过了 $k'$ 条边，若 $k' > k$ 则在 $x$ 更大时统计更优，若 $k' < k$ 会导致答案偏小。我们考虑强制要求有 $k$ 条边的边权为 $x$，即最后的答案加上 $kx$，并让边权变为 $\max(0, w - x)$，这样的话有 $< k$ 条边的情况就是不优的，且枚举出来的答案一定不小于实际答案，实际答案也一定可以取到。时间复杂度 $\mathcal{O}(m^2 \log m)$。
```cpp
namespace Loop1st {
int n, m, k, s, t, w[N], tmp[N];
ll dis[N], ans = 1ll << 60;
vector<pii>e[N];
ll dijkstra() {
    for (int i = 1; i <= n; i++) dis[i] = 1ll << 60;
    priority_queue<pli, vector<pli>, greater<pli>>q;
    q.push({0ll, s}); dis[s] = 0;
    while (!q.empty()) {
        auto [len, u] = q.top(); q.pop();
        if (dis[u] != len) continue;
        for (auto [v, id] : e[u]) if (dis[u] + w[id] < dis[v]) {
            dis[v] = dis[u] + w[id];
            q.push({dis[v], v});
        }
    }
    return dis[t];
}
void Main(int tc) {
    cin >> n >> m >> k;
    s = 1; t = n;
    for (int i = 1, u, v; i <= m; i++) {
        cin >> u >> v >> w[i];
        e[u].push_back({v, i});
        e[v].push_back({u, i});
    }
    for (int x = 0; x <= m; x++) {
        int d = w[x];
        for (int i = 1; i <= m; i++) tmp[i] = w[i], w[i] = max(0, w[i] - d);
        // dbg(x, w[x], dijkstra());
        ans = min(ans, dijkstra() + (ll)k * d);
        for (int i = 1; i <= m; i++) w[i] = tmp[i];
    }
    cout << ans << '\n';
}

}
```
