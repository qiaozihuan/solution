给出一个 $O((n + T) \log{n})$ 的做法。

### Solution

首先考虑对于询问的限制离线之后扫描线。

考虑询问没有 $K_i$ 的限制时答案就是每个连通块的 $siz \times (siz - 1)$。

而 $K_i$ 限制影响的是一个连通块的贡献，且设断该边后连通块分成的两个连通块大小分别为 $siz1, siz2$，则贡献的减少量为 $2 \times siz1 \times siz2$。

那么问题转化成了加边，以及查询在某个连通块上断一条边后分裂出的两个连通块的大小（显然此处的连通块都是树）。

考虑对连上所有边的树钦定一个根，那么问题可以转化成查询一个点所在连通块大小以及该点子树内与该点连通的点的个数。

一个朴素的想法是在加边的时候维护，具体地，设加的边的两端点分别为 $x, y$，此处钦定 $dep_x < dep_y$，那么操作就是将 $x$ 所在连通块中 $y$ 的祖先的子树大小加上 $y$ 的子树大小。

先将操作差分一下，变成从根到某个点的修改，由于查询是单点查询，所以可以转化成单点修改，子树查询。

那么接下来就很好做了，扫描线加边的时候维护单点修改，查询的时候查询子树和，并查集 + 树状数组维护即可。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pb push_back
#define pr pair<int, int>
#define mid (l + r) / 2
#define ls num << 1
#define rs num << 1 | 1
#define lowbit(x) (x & (-x))

const int N = 1e4 + 5;

vector<pr> upd[N], que[N];
vector<int> v[N];

int dfn[N], siz[N], sz[N], f[N], X[N], Y[N], W[N], dep[N], F[N], ans[N], tr[N];

int n, num = 0, now = 0;

inline int read() {
    int x = 0, mm = 1;
    char ch = getchar();

    while (!isdigit(ch)) {
        if (ch == '-') mm = -1;
        ch = getchar();
    }

    while (isdigit(ch)) {
        x = x * 10 + ch - 48;
        ch = getchar();
    }

    return x * mm;
}

inline void write(int x) {
    if (x < 0) {
        putchar('-');
        write(-x);
        return;
    }

    if (x >= 10) write(x / 10);
    putchar(x % 10 + '0');
}

void add(int x, int k) {
    if (!x) return;
    for (int i = x; i <= n; i += lowbit(i)) {
        tr[i] += k;
    }
}

int query(int x) {
    int y = 0;
    for (int i = x; i; i -= lowbit(i)) {
        y += tr[i];
    }
    return y;
}

int query(int l, int r) {
    return query(r) - query(l - 1);
}

void dfs(int ro, int fa) {
    F[ro] = fa;
    dfn[ro] = ++num;
    siz[ro] = 1;
    dep[ro] = dep[fa] + 1;

    add(dfn[ro], 1);
    add(dfn[F[ro]], -1);

    for (auto u : v[ro]) {
        if (u == fa) continue;
        dfs(u, ro);
        siz[ro] += siz[u];
    }
}

int gf(int x) {
    return (x == f[x]) ? x : (f[x] = gf(f[x]));
}

void merge(int x, int y) {
    x = gf(x), y = gf(y);
    if (dep[x] > dep[y]) swap(x, y);
    add(dfn[F[x]], -sz[y]);
    add(dfn[F[y]], sz[y]);
    now -= sz[x] * (sz[x] - 1) + sz[y] * (sz[y] - 1);
    f[y] = x;
    sz[x] += sz[y];
    now += sz[x] * (sz[x] - 1);
}

int ask(int x) {
    return query(dfn[x], dfn[x] + siz[x] - 1);
}

signed main() {
    int q = read();
    n = read();

    for (int i = 1; i < n; i++) {
        int x = read(), y = read(), w = read();
        v[x].pb(y);
        v[y].pb(x);
        X[i] = x;
        Y[i] = y;
        W[i] = w;
    }

    for (int i = 1; i <= n; i++) f[i] = i, sz[i] = 1;

    dfs(1, 0);

    for (int i = 1; i < n; i++) {
        if (dep[X[i]] > dep[Y[i]]) swap(X[i], Y[i]);
        upd[W[i]].pb({X[i], Y[i]});
    }

    for (int i = 1; i <= q; i++) {
        int x = read(), y = read();
        que[x].pb({y, i});
    }

    for (int i = 1; i <= 1000; i++) {
        for (auto u : que[i]) {
            int x = u.first, id = u.second;
            ans[id] = now;
            if (W[x] < i) {
                int Siz = sz[gf(X[x])], Sz = ask(Y[x]);
                ans[id] -= 2 * Sz * (Siz - Sz);
            }
        }

        for (auto u : upd[i]) {
            int x = u.first, y = u.second;
            merge(x, y);
        }
    }

    for (int i = 1; i <= q; i++) {
        write(ans[i]);
        putchar('\n');
    }
}
```
