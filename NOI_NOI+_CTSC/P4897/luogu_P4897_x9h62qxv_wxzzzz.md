该文截自[最小割树](https://www.cnblogs.com/wangxuzhou-blog/p/17995020/high-order-graph-theory#%E6%9C%80%E5%B0%8F%E5%89%B2%E6%A0%91)。

最小割树可以以 $O(n^3m)$ 的时间预处理，以 $O(\log n)$ 的复杂度查询任意两点之间的最小割。

### 思路

令 $\operatorname{mincut}(u,v)$ 表示 $u\to v$ 的最小割。

考虑分治建最小割树。

1. 对于分治区间 $l,r$，其点集为 $p_l\sim p_r$。

1. 求出 $p_l\to p_r$ 的最小割，在最小割树上连边 $(p_l,p_r,\operatorname{mincut}(p_l,p_r))$。

1. 此时 $p_l\sim p_r$ 会被割成两个集合，对这两个集合继续分治建树。

对于 $x,y$，$\operatorname{mincut}(x,y)$ 为原图最小割树上 $x\to y$ 简单路径上的边权最小值，可以建出最小割树的 kruskal 重构树求解。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, s, t, cnt, idx, f[6005], w[6005], d[6005], p[6005], h[6005], v[6005], e[6005], ne[6005], st[6005],
    p1[6005], p2[6005], sz[6005], ft[6005], son[6005], top[6005];
struct edge {
    int x, y, z;
} g[6005], te[6005];
bool cmp(edge x, edge y) {
    return x.z > y.z;
}
void add1(int x, int y, int z) {
    v[++idx] = y, e[idx] = z, ne[idx] = h[x], h[x] = idx;
    v[++idx] = x, ne[idx] = h[y], h[y] = idx;
}
void add2(int x, int y) {
    v[++idx] = y, ne[idx] = h[x], h[x] = idx;
}
bool bfs() {
    for (int i = 0; i <= n; i++)
        d[i] = 0, st[i] = h[i];

    queue<int> q;
    d[s] = 1, q.push(s);

    while (!q.empty()) {
        int x = q.front();
        q.pop();

        for (int i = h[x]; ~i; i = ne[i]) {
            int y = v[i];

            if (!d[y] && e[i]) {
                d[y] = d[x] + 1;
                q.push(y);
            }
        }
    }

    return d[t];
}
int dfs(int x, int flow) {
    if (x == t || !flow)
        return flow;

    int ret = 0, tmp;

    for (int i = st[x]; ~i; i = ne[i]) {
        int y = v[i];
        st[x] = i;

        if (d[y] == d[x] + 1) {
            tmp = dfs(y, min(flow - ret, e[i]));
            ret += tmp;
            e[i] -= tmp;
            e[((i - 1) ^ 1) + 1] += tmp;
        }
    }

    return ret;
}
int dinic() {
    int ret = 0;

    while (bfs())
        ret += dfs(s, 1e9);

    return ret;
}
void clear() {
    for (int i = 0; i <= n; i++)
        h[i] = -1;

    for (int i = 1; i <= idx; i++)
        v[i] = e[i] = ne[i] = 0;

    idx = 0;
}
void build(int l, int r) {
    if (l >= r)
        return;

    clear();

    for (int i = 0; i <= m; i++) {
        add1(g[i].x, g[i].y, g[i].z);
        add1(g[i].y, g[i].x, g[i].z);
    }

    s = p[l], t = p[r];
    te[++cnt] = {p[l], p[r], dinic()};
    int cnt1 = 0, cnt2 = 0;

    for (int i = l; i <= r; i++) {
        if (d[p[i]])
            p1[++cnt1] = p[i];
        else
            p2[++cnt2] = p[i];
    }

    for (int i = l; i <= l + cnt1 - 1; i++)
        p[i] = p1[i - l + 1];

    for (int i = l + cnt1; i <= r; i++)
        p[i] = p2[i - l - cnt1 + 1];

    build(l, l + cnt1 - 1);
    build(l + cnt1, r);
}
int find(int x) {
    if (x == f[x])
        return x;

    return f[x] = find(f[x]);
}
void dfs1(int x) {
    sz[x] = 1;

    for (int i = h[x]; ~i; i = ne[i]) {
        int y = v[i];

        if (y == ft[x])
            continue;

        ft[y] = x, d[y] = d[x] + 1;
        dfs1(y), sz[x] += sz[y];

        if (!son[x] || sz[y] > sz[son[x]])
            son[x] = y;
    }
}
void dfs2(int x, int tp) {
    top[x] = tp;

    if (son[x])
        dfs2(son[x], tp);

    for (int i = h[x]; ~i; i = ne[i]) {
        int y = v[i];

        if (y != ft[x] && y != son[x])
            dfs2(y, y);
    }
}
int LCA(int x, int y) {
    while (top[x] != top[y]) {
        if (d[top[x]] >= d[top[y]])
            x = ft[top[x]];
        else
            y = ft[top[y]];
    }

    if (d[x] > d[y])
        swap(x, y);

    return x;
}
int main() {
    memset(h, -1, sizeof h);
    cin >> n >> m;

    for (int i = 1; i <= m; i++)
        cin >> g[i].x >> g[i].y >> g[i].z;

    for (int i = 1; i <= n; i++)
        p[i] = i;

    build(0, n);
    sort(te + 1, te + cnt + 1, cmp);
    clear();

    for (int i = 1; i <= n + cnt; i++)
        f[i] = i;

    for (int i = 1, x, y; i <= cnt; i++) {
        x = find(te[i].x), y = find(te[i].y);
        w[++n] = te[i].z;
        add2(n, x), add2(x, n);
        add2(n, y), add2(y, n);
        f[x] = f[y] = n;
    }

    dfs1(n), dfs2(n, n);
    int q;
    cin >> q;

    while (q--) {
        int x, y;
        cin >> x >> y;
        cout << w[LCA(x, y)] << '\n';
    }

    return 0;
}
```
