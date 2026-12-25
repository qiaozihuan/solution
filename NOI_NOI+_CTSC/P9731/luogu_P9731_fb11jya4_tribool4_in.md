首先考虑 $S=2$ 的部分分。考虑将此时给定的点对直接作为无向边建图。此时发现原问题相当于给无向边定向，使得每个点的入度与出度至多相差 $1$。发现这和欧拉路径相似，但是奇度点的个数可能大于 $2$。不过这些奇度点的最后一个所在位置并不重要，可以让奇度点之间两两连边或创造一个虚电与之连边。这样跑一遍欧拉回路即可。

对于 $S=2^k$，考虑对 $S$ 大力分治。将当前的 $S=2^k$ 划成两部分，每部分有 $2^{k-1}$ 个。这个划分过程需要使得每种数字在两部分的出现次数相差至多 $1$。此时沿用 $S=2$ 的做法，考虑如何建图。考虑对于每行建立一个点，将每个数字向其所在行连边，对于奇度点一样处理。此时同样相当于需要使每个数字点的入度与出度相等（因为处理了奇度点）。直接跑欧拉回路，每个数与行点的边方向即决定其分在哪边。划分完后分治下去继续做即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 10;
int n, s, t;
vector<int> v[N];
vector<pair<int, int>> G[N];
pair<int, int> ans[N];
bool vis[N << 1];
void dfs(int u) {
    while (!G[u].empty()) {
        auto [v, e] = G[u].back();
        G[u].pop_back();
        if (vis[e]) continue;
        vis[e] = 1;
        ans[e] = {u, v};
        dfs(v);
    }
}
void add_edge(int u, int v, int id) { G[u].emplace_back(v, id), G[v].emplace_back(u, id); }
int deg[N], id[N], ls[N], lp[N], rp[N];
void solve(int l, int r) {
    if (l == r) return;
    int mid = (l + r) >> 1, cnt = 0, eid = 0;
    for (int i = 1; i <= n; i++) {
        for (int j = l; j <= r; j++) {
            if (!id[v[i][j]]) ls[id[v[i][j]] = ++cnt] = v[i][j];
            deg[v[i][j]] += 1;
        }
    }
    for (int i = 1; i <= n; i++)
        for (int j = l; j <= r; j++) add_edge(id[v[i][j]], i + cnt, ++eid);
    int tmp = eid;
    for (int i = 1; i <= cnt; i++)
        if (deg[ls[i]] & 1) add_edge(i, n + cnt + 1, ++eid);
    for (int i = 1; i <= n + cnt + 1; i++) dfs(i);
    for (int i = 1; i <= n; i++) lp[i] = l, rp[i] = r;
    for (int i = 1; i <= tmp; i++) {
        auto [iu, iv] = ans[i];
        if (iu <= cnt) v[iv - cnt][lp[iv - cnt]++] = ls[iu];
        if (iv <= cnt) v[iu - cnt][rp[iu - cnt]--] = ls[iv];
    }
    memset(vis, 0, sizeof(bool) * (eid + 1));
    for (int i = 1; i <= n + cnt + 1; i++) G[i].clear(), deg[ls[i]] = id[ls[i]] = 0;
    solve(l, mid), solve(mid + 1, r);
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n >> s >> t;
    for (int i = 1; i <= n; i++) {
        for (int j = 1, x; j <= s; j++) {
            cin >> x;
            v[i].push_back(x);
        }
    }
    solve(0, s - 1);
    for (int i = 1; i <= n; i++) {
        for (auto u : v[i]) cout << u << ' ';
        cout << '\n';
    }
    return 0;
}
```
