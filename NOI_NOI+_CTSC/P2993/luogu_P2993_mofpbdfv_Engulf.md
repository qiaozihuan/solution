这是一道差劲的题目，强行拼接了最短路树与点分治，且两者无任何联系，没有用到任何最短路树的性质。

先在原图上跑一遍 spfa 求出 $1$ 到其他点的最短路径，为了让建出来的最短路树顶点字典序最小，对每个点 $u$ 相邻的节点 $v$ 从小到大排序，然后从 $1$ 开始 dfs 一遍就完成了建树。

然后就是点分治。钦定当前分治重心为 $u$，现在要处理所有经过 $u$ 的路径。依次遍历 $u$ 的儿子 $v$，遍历 $v$ 的子树，维护数组：
- $\textrm{dep}_j$ 为 $j$ 到 $u$ 的深度；
- $\textrm{dis}_j$ 为 $j$ 到 $u$ 的距离；
- $\textrm{mxlen}_d$ 为目前已遍历的子树（不包括 $v$）中深度为 $d$ 的点到 $u$ 的最长路径；
- $\textrm{mxcnt}_d$ 为目前已遍历的子树（不包括 $v$）中深度为 $d$ 的点到 $u$ 的路径最长的点的个数；

然后遍历 $v$ 中的每个节点 $j$，那能拼的最长的路径长度为 $\textrm{dis}_j + \textrm{mxlen}_{k-1-\textrm{dep}_j}$，若能更新答案则更新，如果和当前答案相同就增加个数。

时间复杂度 $O(n \log n)$，没管最短路。

实现上的细节：由于路径可以只到根，所以 $\textrm{mxcnt}_0$ 的初值请设为 $1$，否则会 WA on #6。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;

#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif

const int N = 3e4 + 5, M = 6e4 + 5;

int n, m, k;

vector<pii> G[N];

vector<pii> g[N];

int dis[N];

bool vis[N];

void spfa() {
    queue<int> q;
    q.push(1);
    bitset<N> vis;
    vis[1] = 1;
    memset(dis, 0x3f, sizeof dis);
    dis[1] = 0;
    while (!q.empty()) {
        int u = q.front(); q.pop(); vis[u] = 0;
        for (auto [v, w]: G[u]) {
            if (dis[v] > dis[u] + w) {
                dis[v] = dis[u] + w;
                if (!vis[v])
                    q.push(v), vis[v] = 1;
            }
        }
    }
}
void build(int u) {
    vis[u] = 1;
    for (auto [v, w]: G[u]) {
        if (vis[v] || dis[v] != dis[u] + w) continue;
        g[u].emplace_back(v, w);
        g[v].emplace_back(u, w);
        build(v);
    }
}

int siz[N], mx[N];
int centroid;

void getCentroid(int u, int fa, int tot) {
    mx[u] = 0, siz[u] = 1;
    for (auto [v, w]: g[u]) {
        if (vis[v] || v == fa) continue;
        getCentroid(v, u, tot);
        siz[u] += siz[v];
        mx[u] = max(mx[u], siz[v]);
    }
    mx[u] = max(mx[u], tot - siz[u]);
    if (mx[u] < mx[centroid]) centroid = u;
}

int ans, cnt;

void calc(int u) {
    vector<int> mxlen(n), mxcnt(n);
    mxcnt[0] = 1;
    vector<int> dep(n + 1);
    for (auto [v, w]: g[u]) {
        if (vis[v]) continue;

        vector<int> d;
        dis[v] = w;
        dep[v] = 1;
        auto getdis = [&](auto &&self, int u, int fa) -> void {
            d.emplace_back(u);
            for (auto [v, w]: g[u]) {
                if (vis[v] || v == fa) continue;
                dep[v] = dep[u] + 1;
                dis[v] = dis[u] + w;
                self(self, v, u);
            }
        };
        getdis(getdis, v, u);

        for (auto j: d) {
            if (dep[j] > k - 1) continue;
            int res = dis[j] + mxlen[k - 1 - dep[j]];
            if (res > ans) {
                ans = res, cnt = mxcnt[k - 1 - dep[j]];
            } else if (res == ans)
                cnt += mxcnt[k - 1 - dep[j]];
        }
        for (auto j: d) {
            if (dis[j] > mxlen[dep[j]]) {
                mxlen[dep[j]] = dis[j];
                mxcnt[dep[j]] = 1;
            } else if (dis[j] == mxlen[dep[j]])
                mxcnt[dep[j]]++;
        }
    }
}

void dfs(int u) {
    vis[u] = 1;
    calc(u);
    for (auto [v, w]: g[u]) {
        if (vis[v]) continue;
        mx[centroid = 0] = n;
        auto getsiz = [](auto &&self, int u, int fa) -> int {
            int res = 1;
            for (auto [v, w]: g[u])
                if (!vis[v] && v != fa)
                    res += self(self, v, u);
            return res;
        };
        getCentroid(v, u, getsiz(getsiz, v, u));
        dfs(centroid);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> m >> k;
    for (int i = 1, u, v, w; i <= m; i++) {
        cin >> u >> v >> w;
        G[u].emplace_back(v, w);
        G[v].emplace_back(u, w);
    }

    for (int i = 1; i <= n; i++)
        sort(G[i].begin(), G[i].end());

    spfa(); build(1);

    memset(vis, 0, sizeof vis);

    mx[centroid = 0] = n;
    getCentroid(1, 0, n);
    dfs(centroid);

    cout << ans << " " << cnt << "\n";

    return 0;
}
```
