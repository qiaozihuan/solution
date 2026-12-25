贡献是由点产生的，于是很显然的考虑把边作为点建图，两个边点之间的边权为两者较大值。但是直接这样边数容易被卡成 $O(m^2)$。

考虑一个原图中的结点 $u$，会由一条“入边”进入（权值为 $w_{in}$），然后由一条“出边”离开（权值为 $w_{out}$）。如果 $w_{in}>w_{out}$，那么经过该点的代价为 $w_{in}$，否则 $w_{in}\le w_{out}$，代价为 $w_{out}=w_{in}+(w_{out}-w_{in})$。

不妨初始让入边等于出边，考虑出边“切换”到一条最终的出边。设原出边权值为 $w_0$，考虑切换到 $w_1$，若 $w_0>w_1$ 则代价差为 $0$，否则为 $w_1-w_0$。

于是考虑如何建图。枚举贡献结点 $u$，对于每条边，先将其入边点连向出边点，表示若以此边为“入边”的初始代价。然后对于两条权值相邻的“出边” $w_{i-1}<w_i$，可以连出“切换”的边：$(i-1)\to i$ 权值为 $w_i-w_{i-1}$；$i\to (i-1)$ 权值为 $0$。然后源点汇点连边是显然的。

于是跑最短路就做完了。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 1e5 + 10, M = 2e5 + 10;
int n, m;
struct edge {
    int u, v, w;
} E[M << 1];
int etot;
vector<int> H[N];
vector<pair<int, int>> G[M << 1];
void add_edge(int u, int v, int w) {
    E[etot] = (edge){u, v, w}, H[u].push_back(etot++);
    E[etot] = (edge){v, u, w}, H[v].push_back(etot++);
}
ll dij(int s, int t) {
    static bool vis[M << 1];
    static ll dis[M << 1];
    priority_queue<pair<ll, int>> q;
    memset(dis, 0x3f, sizeof(dis));
    dis[s] = 0, q.emplace(-dis[s], s);
    while (!q.empty()) {
        int u = q.top().second;
        q.pop();
        if (vis[u]) continue;
        vis[u] = 1;
        for (auto [v, w] : G[u])
            if (dis[v] > dis[u] + w) dis[v] = dis[u] + w, q.emplace(-dis[v], v);
    }
    return dis[t];
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for (int i = 1, u, v, w; i <= m; i++) {
        cin >> u >> v >> w;
        add_edge(u, v, w);
    }
    for (int i = 1; i <= n; i++) {
        sort(H[i].begin(), H[i].end(), [&](int x, int y) { return E[x].w < E[y].w; });
        for (int j = 0; j < H[i].size(); j++) {
            G[H[i][j] ^ 1].emplace_back(H[i][j], E[H[i][j]].w);
            if (j > 0) G[H[i][j]].emplace_back(H[i][j - 1], 0);
            if (j < H[i].size() - 1) G[H[i][j]].emplace_back(H[i][j + 1], E[H[i][j + 1]].w - E[H[i][j]].w);
        }
    }
    int s = etot, t = etot + 1;
    for (auto p : H[1]) G[s].emplace_back(p, E[p].w);
    for (auto p : H[n]) G[p ^ 1].emplace_back(t, E[p].w);
    cout << dij(s, t) << '\n';
    return 0;
}
```
