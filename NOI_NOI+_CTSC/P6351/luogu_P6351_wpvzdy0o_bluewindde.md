首先想到常见套路，将操作离线，并将删边操作转换为加边操作。

现在考虑动态加边，维护边双连通分量。

考虑 Tarjan 算法，按边的被删除时间，搜出一棵最大生成树，非树边的两个端点之间的树上路径所包含的点处在同一边双连通分量。由边双连通分量的传递性，可以使用并查集维护这个过程，均摊 $O(n \alpha(n))$，但我写挂了。

考虑并查集查询两点是否属于同一边双连通分量，本质上是链覆盖、查询链颜色是否相同，树剖容易维护，时间复杂度 $O(n \log^2 n)$。

```cpp
#include <algorithm>
#include <iostream>
#include <map>
#include <string.h>
#include <vector>

using namespace std;

int n, m, q;
vector<int> vec[100005];
map<pair<int, int>, int> mp;
map<pair<int, int>, bool> intr;
struct edge {
    int u, v, tm;
} e[100005], e2[100005];
struct node {
    char op;
    int x, y;
} qs[100005];

int bel[100005];
int sz[100005];
static inline int find(int x) { return bel[x] == x ? x : bel[x] = find(bel[x]); }
static inline void merge(int u, int v) {
    int uu = find(u), vv = find(v);
    if (uu == vv)
        return;
    if (sz[uu] < sz[vv])
        swap(uu, vv);
    bel[vv] = uu;
    sz[uu] += sz[vv];
}

int f[100005];
int dfn[100005], dfn_clock;
int dep[100005];
int top[100005];
int son[100005];
int siz[100005];
static inline void dfs(int u, int fa) {
    f[u] = fa;
    dep[u] = dep[fa] + 1;
    siz[u] = 1;
    for (auto v : vec[u]) {
        if (v == fa)
            continue;
        dfs(v, u);
        siz[u] += siz[v];
        if (siz[v] > siz[son[u]])
            son[u] = v;
    }
}
static inline void dfs2(int u) {
    dfn[u] = ++dfn_clock;
    if (!son[u])
        return;
    top[son[u]] = top[u];
    dfs2(son[u]);
    for (auto v : vec[u]) {
        if (v == f[u] || v == son[u])
            continue;
        top[v] = v;
        dfs2(v);
    }
}

int d[400005];
int tag[400005];
static inline void pushdown(int p) {
    if (!tag[p])
        return;
    d[p << 1] = d[p << 1 | 1] = tag[p << 1] = tag[p << 1 | 1] = 1;
    tag[p] = 0;
}
static inline void update(int l, int r, int s, int t, int p) {
    if (l <= s && r >= t) {
        tag[p] = 1;
        d[p] = 1;
        return;
    }
    int mid = (s + t) >> 1;
    pushdown(p);
    if (l <= mid)
        update(l, r, s, mid, p << 1);
    if (r > mid)
        update(l, r, mid + 1, t, p << 1 | 1);
    d[p] = min(d[p << 1], d[p << 1 | 1]);
}
static inline int query(int l, int r, int s, int t, int p) {
    if (l <= s && r >= t)
        return d[p];
    int mid = (s + t) >> 1;
    pushdown(p);
    int ret = 1;
    if (l <= mid)
        ret = min(ret, query(l, r, s, mid, p << 1));
    if (r > mid)
        ret = min(ret, query(l, r, mid + 1, t, p << 1 | 1));
    return ret;
}

static inline void cover(int u, int v) {
    while (top[u] != top[v]) {
        if (dep[top[u]] < dep[top[v]])
            swap(u, v);
        update(dfn[top[u]], dfn[u], 1, dfn_clock, 1);
        u = f[top[u]];
    }
    if (dep[u] > dep[v])
        swap(u, v);
    if (u != v)
        update(dfn[u] + 1, dfn[v], 1, dfn_clock, 1);
}
static inline bool query(int u, int v) {
    int ret = 1;
    while (top[u] != top[v]) {
        if (dep[top[u]] < dep[top[v]])
            swap(u, v);
        ret = min(ret, query(dfn[top[u]], dfn[u], 1, dfn_clock, 1));
        u = f[top[u]];
    }
    if (dep[u] > dep[v])
        swap(u, v);
    if (u != v)
        ret = min(ret, query(dfn[u] + 1, dfn[v], 1, dfn_clock, 1));
    return ret;
}

int ans[100005], tail;

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m >> q;
    for (int i = 1; i <= m; ++i) {
        int u, v;
        cin >> u >> v;
        e[i] = {u, v, q + 1};
        mp[{u, v}] = mp[{v, u}] = i;
    }
    for (int i = 1; i <= q; ++i) {
        char op;
        int x, y;
        cin >> op >> x >> y;
        if (op == 'Z')
            e[mp[{x, y}]].tm = i;
        qs[i] = {op, x, y};
    }
    for (int i = 1; i <= m; ++i)
        e2[i] = e[i];
    sort(e2 + 1, e2 + m + 1, [](const edge &x, const edge &y) { return x.tm > y.tm; });
    for (int i = 1; i <= n; ++i) {
        bel[i] = i;
        sz[i] = 1;
    }
    for (int i = 1; i <= m; ++i) {
        auto [u, v, tm] = e2[i];
        if (find(u) == find(v))
            continue;
        intr[{u, v}] = intr[{v, u}] = true;
        vec[u].push_back(v);
        vec[v].push_back(u);
        merge(u, v);
    }
    for (int i = 1; i <= n; ++i)
        if (!dfn[i]) {
            dfs(i, 0);
            top[i] = i;
            dfs2(i);
        }
    for (int i = 1; i <= m; ++i) {
        auto [u, v, tm] = e[i];
        if (intr[{u, v}] || tm <= q)
            continue;
        cover(u, v);
    }
    for (int i = q; i; --i) {
        auto [op, x, y] = qs[i];
        if (op == 'Z') {
            if (!intr[{x, y}])
                cover(x, y);
        } else {
            ans[++tail] = query(x, y);
        }
    }
    for (int i = tail; i; --i)
        if (ans[i])
            cout << "TAK" << endl;
        else
            cout << "NIE" << endl;
    return 0;
}
```
