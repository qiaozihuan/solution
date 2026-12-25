# 题解：[P1261 [CERC2002] 服务器储存信息问题](https://www.luogu.com.cn/problem/P1261)

首先看题，$n$ 个点的无向连通图，每个点 $i$ 有一个排名值 $r_i$。

题目定义 $v$ 对 $w$ 感兴趣：不存在点 $u$ 满足 $r_u > r_w$ 且 $d(v,u) \le d(v,w)$，其中 $d(x,y)$ 表示 $x$ 到 $y$ 的最短距离。

求所有点的感兴趣集合大小之和。

1. $r_i$ 最多只有 $10$ 种取值。
2. 对每个 $w$，设 $k = r_w$，令 $f_k(v)$ 表示 $v$ 到所有满足 $r_u > k$ 的点 $u$ 的最短距离。
3. 结论：$w$ 在 $v$ 的感兴趣集中，等价于 $d(v,w) < f_k(v)$。

## 算法思路

1. 预处理多源最短路：
对每个 $k \in \{1, 2, \dots, 10\}$，把所有满足 $r_i > k$ 的点作为起点，跑多源 Dijkstra，得到 $f_k(v)$。

2. 统计答案：
对每个点 $w$，以 $w$ 为起点跑 Dijkstra，遍历过程中只要当前距离 $d < f_{r_w}(v)$，就将该点计入答案，否则剪枝不再扩展。

题目保证总统计次数不超过 $30n$，效率极高。

::::info[代码]
## Code

```cpp line-numbers
using namespace std;
typedef long long ll;
const ll INF = 1e18;
vector<vector<pair<int, int>>> adj;
vector<ll> dij(int n, vector<bool>& src) {
    vector<ll> d(n + 1, INF);
    priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<int>> q;
    for (int i = 1; i <= n; i++)
        if (src[i]) d[i] = 0, q.emplace(0, i);
    while (!q.empty()) {
        auto [dis, u] = q.top(); q.pop();
        if (dis > d[u]) continue;
        for (auto [v, w] : adj[u])
            if (d[v] > dis + w)
                d[v] = dis + w, q.emplace(d[v], v);
    }
    return d;
}
ll calc(int w, vector<ll>& lim, int n) {
    ll res = 0;
    vector<ll> d(n + 1, INF);
    priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<>> q;
    d[w] = 0, q.emplace(0, w);
    while (!q.empty()) {
        auto [dis, u] = q.top(); q.pop();
        if (dis > d[u]) continue;
        if (dis >= lim[u]) continue;
        res++;
        for (auto [v, w] : adj[u])
            if (d[v] > dis + w)
                d[v] = dis + w, q.emplace(d[v], v);
    }
    return res;
}
int main() {
    ios::sync_with_stdio(0); cin.tie(0);
    int n, m; cin >> n >> m;
    vector<int> r(n + 1);
    int mr = 0;
    for (int i = 1; i <= n; i++) {
        cin >> r[i];
        if (r[i] > mr) mr = r[i];
    }
    adj.resize(n + 1);
    for (int i = 0; i < m; i++) {
        int a, b, t; cin >> a >> b >> t;
        adj[a].emplace_back(b, t);
        adj[b].emplace_back(a, t);
    }
    vector<vector<ll>> f(mr + 2);
    for (int k = 1; k <= mr; ++k) {
        vector<bool> src(n + 1);
        for (int i = 1; i <= n; ++i)
            if (r[i] > k) src[i] = 1;
        f[k] = dij(n, src);
    }
    ll ans = 0;
    for (int w = 1; w <= n; ++w)
        ans += calc(w, f[r[w]], n);
    cout << ans << endl;
    return 0;
}
::::


## 复杂度分析

Dijkstra：最多 10 次，总复杂度 $O\bigl(10 \cdot (m + n) \log n\bigr)$。

统计：总访问节点数 $\le 30n$，复杂度 $O(n \log n)$。

::::warning[温馨提示]
**~~请自己写头文件~~**。
::::
