## 解题思路

注意到答案跟路径和以及最大点权两类值有关，考虑按点权从小到大排序（即固定最大值），依次加点。这样处理到一个点时与它连通的点即是它的点权作为最大值能到达的点。

现在问题转化为求一个连通块内的最长路径（即直径）。

我们考虑两个并查集合并时的情况，发现合并后直径的两端点一定是原四个端点之二，于是这个题就做完了。

时间复杂度：$O(N \log N)$。

~我是不会告诉你我把直径求成最小值还获得了 17 分这件事的。~

## 代码实现
::::success[Code] 
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 3e5 + 5;
const int inf = 1e18;
int n;
int l[N], c[N];
int dsu[N], d1[N], d2[N];
int fa[N][20], dep[N], dis[N];
bool vis[N];
struct edge {
    int to, w;
};
vector<edge> g[N];
struct node {
    int v, id;
}a[N];
void dfs() {
    static int q[N];
    int l = 1, r = 1;
    q[1] = 1;
    while (l <= r) {
        int u = q[l++];
        for (int i = 1; i < 20; i++) {
            fa[u][i] = fa[fa[u][i - 1]][i - 1];
        }
        for (auto [v, w] : g[u]) {
            if (v == fa[u][0]) continue;
            fa[v][0] = u;
            dep[v] = dep[u] + 1;
            dis[v] = dis[u] + w;
            q[++r] = v;
        }
    }
    return ;
}
int lca(int x, int y) {
    if (dep[x] < dep[y]) swap(x, y);
    int d = dep[x] - dep[y];
    for (int i = 0; d; i++, d >>= 1) {
        if (d & 1) x = fa[x][i];
    }
    if (x == y) return x;
    for (int i = 19; i >= 0; i--) {
        if (fa[x][i] != fa[y][i]) {
            x = fa[x][i];
            y = fa[y][i];
        }
    }
    return fa[x][0];
}
int getdis(int x, int y) {
    return dis[x] + dis[y] - 2 * dis[lca(x, y)];
}
int find(int x) {
    while (dsu[x] != x) {
        dsu[x] = dsu[dsu[x]];
        x = dsu[x];
    }
    return x;
}
void unite(int x, int y) {
    x = find(x), y = find(y);
    if (x == y) return ;
    int p[4] = {d1[x], d2[x], d1[y], d2[y]};
    int mx = -1, u = 0, v = 0;
    for (int i = 0; i < 4; i++) {
        for (int j = i + 1; j < 4; j++) {
            int d = getdis(p[i], p[j]);
            if (d > mx) {
                mx = d;
                u = p[i];
                v = p[j];
            }
        }
    }
    dsu[x] = y;
    d1[y] = u;
    d2[y] = v;
    return ;
}
bool cmp(node x, node y) {
    return x.v < y.v;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    for (int i = 1; i <= n; i++) {
        dsu[i] = i;
        d1[i] = d2[i] = i;
    }
    for (int i = 1; i <= n; i++) {
        cin >> a[i].v;
        a[i].id = i;
    }
    for (int i = 1; i < n; i++) cin >> c[i];
    for (int i = 1; i < n; i++) {
        cin >> l[i];
        g[i].push_back({c[i], l[i]});
        g[c[i]].push_back({i, l[i]});
    }
    dfs();
    sort(a + 1, a + n + 1, cmp);
    int ans = -inf, p11 = 0, p21 = 0;
    for (int i = 1; i <= n; i++) {
        int u = a[i].id;
        int max1 = 0, max2 = 0;
        int p1 = u, p2 = u;
        vis[u] = 1;
        for (auto [v, w] : g[u]) {
            if (!vis[v]) continue;
            int f = find(v);
            int d1x = getdis(d1[f], u);
            int d2x = getdis(d2[f], u);
            if (d1x < d2x) {
                swap(d1x, d2x);
                swap(d1[f], d2[f]);
            }
            if (d1x >= max1) {
                max2 = max1;
                p2 = p1;
                max1 = d1x;
                p1 = d1[f];
            } else if (d1x > max2) {
                max2 = d1x;
                p2 = d1[f];
            }
        }
        if (max1 && max1 + max2 - a[i].v >= ans) {
            ans = max1 + max2 - a[i].v;
            p11 = p1;
            p21 = p2;
        }
        for (auto [v, w] : g[u]) {
            if (vis[v]) unite(u, v);
        }
    }
    cout << p11 << " " << p21;
    return 0;
}
```
::::
